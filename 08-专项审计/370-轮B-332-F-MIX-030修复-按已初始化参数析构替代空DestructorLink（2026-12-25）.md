# 370-轮 B-332：F-MIX-030 根因定位与修复（2026-12-25）

> 🟢 **最终状态（2026-12-30，B-339/377）**：用户最终提交 `09a1ad451556fdaf4ee27bedf63677bf7d607248`（`develop`=`origin/develop`，parent `204c6b44`，2 files +22/−25）已落地，工作区 clean。**当前交付锚点为 `09a1ad45`**；本页旧过程哈希（如 `c3c34021`/`4fe2b5c9`/`adcc8d26`）仅作历史，最终状态见 [377](<377-轮B-339-最终提交09a1ad45与审计台账对齐（2026-12-30）.md>)。

> **性质**：修复 B-331 重新打开的 F-MIX-030（Mixin 注入帧 out FString 重复调用泄漏）。**插件提交**：`4fe2b5c9`（`develop`，parent `c3c34021`；1 file `+5/−5`，本地提交未推送）。**审计库**：更新 01/05/README/INDEX，新增 370。
> **一句话**：根因确认 —— 动态注入 UFunction 的 `DestructorLink` **实测为空（3/3 轮 `destructor_link_count=0`）**，原清理循环遍历 `FoundFunction->DestructorLink` 什么都没释放；改为**按 `InitializedParamProperties` 逆序直接 `DestroyValue_InContainer`**（仅非 POD/非 NoDestructor 属性）。修复后 3 轮 8×256 探针：2048 次 `UsedPhysical` 由修复前 **+88.30～92.33 MiB** 降为 **−3.44～+0.85 MiB**（1024→2048 斜率约 −4.0 KiB～+0.6 KiB/次，不再线性增长）；副作用仍 777，5.6/5.0 实编与两轮重载回归 **2108/0 ×2 同 SHA** 通过。

## 0. 结论摘要

| 项 | 修复前（B-331，3 轮 8×256） | 修复后（B-332，3 轮 8×256） |
|---|---|---|
| `destructor_link_count` | 未记录；据代码推断为 0 | **0 / 0 / 0**（探针在 PIE 中实测 `OutStringFunction->DestructorLink == nullptr`） |
| `UsedPhysical` @1024 次，较 before | +15.66～19.18 MiB | +0.19～0.42 MiB |
| `UsedPhysical` @2048 次，较 before | **+88.30～92.33 MiB** | **−3.44～+0.85 MiB** |
| 1024→2048 斜率 | +74,380～75,564 B/次（约 73 KiB/次） | −3,952～+644 B/次（波动，不再线性） |
| `Reset()`+`CollectGarbage` 后 | 第 3 轮 +100.85 MiB（不回落） | +4.24 / +8.20 / +35.68 MiB（仍波动，见 §4 边界；与调用次数不再相关） |
| 副作用 / 回归 | 777 / 2108/0 同 SHA | **777 / 2108/0 同 SHA、Mixin132×2、exit0 crash0 错误0** |

## 1. 根因：`DestructorLink` 对动态注入 UFunction 为空

- 修复前 3 参 `CallCSharp`（`FCSharpMixinDescriptor.cpp:378-391`）的清理只遍历 `FoundFunction->DestructorLink`，并且只有 `InitializedParamProperties.Contains(DestructorLink)` 的属性才 `DestroyValue_InContainer`。
- 引擎 `UStruct::StaticLink` 构建 `DestructorLink` 时（`Engine/Source/Runtime/CoreUObject/Private/UObject/Class.cpp:1053-1102`，关键 1072-1082）：`bOwnedByNativeClass = OwnerClass && OwnerClass->HasAnyClassFlags(CLASS_Native|CLASS_Intrinsic)`，若为 native 类拥有的属性且非 `bShouldHandleFinishDestroy`，**不加入 `DestructorLink`**（注释：这些由 native 析构负责；`Class.h:435-436` 同注）。
- Mixin 函数是 `NewObject<UFunction>` 后 `AddCppProperty` 加入动态参数（`FCSharpMixinMemberLibrary.cpp:356-414`），挂到 native 类 `ATestCSharpFunctionActor`（`[Override]`）上；其参数的 `GetOwnerClass()` 沿 Outer 找到该 native UClass ⇒ `FString Value` 参数**不在`DestructorLink`**。B-332 探针在 3/3 轮 PIE 里记录 `[B330MEM] destructor_link_count=0`，直接证实原循环 0 次执行。
- 因此原「按 DestructorLink 精确逆构」的修法在动态注入函数上失效：每次 out/ref FString 写回产生约 64KiB 的缓冲区从未销毁；1024 次 +15~19 MiB、2048 次 +88~92 MiB。历史 final 的 1024 次 9.4–10.1 MiB 也低于本轮但同一量级（当时只测 1024 次），不是无泄漏。

## 2. 修复（提交 `4fe2b5c9`，1 文件 +5/−5）

```diff
-			for (auto DestructorLink = FoundFunction->DestructorLink;
-			     DestructorLink != nullptr;
-			     DestructorLink = DestructorLink->DestructorLinkNext)
+			for (auto Index = InitializedParamProperties.Num() - 1; Index >= 0; --Index)
			{
-				if (InitializedParamProperties.Contains(DestructorLink))
+				const auto Property = InitializedParamProperties[Index];
+
+				if (!Property->HasAnyPropertyFlags(CPF_IsPlainOldData | CPF_NoDestructor))
				{
-					DestructorLink->DestroyValue_InContainer(Params);
+					Property->DestroyValue_InContainer(Params);
				}
			}
```

- 改动位置：`Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:378-391`（3 参 `CallCSharp(UObject*, FFrame&, RESULT_DECL)` 的清理块）。
- 语义：`InitializedParamProperties` 只记录本帧循环中实际 `InitializeValue_InContainer` 的参数（ReturnProperty 是 `ChildProperties` 末尾、未消费参数/未初始化不入列）⇒ 与初始化严格配对、逆序析构；用 `CPF_IsPlainOldData | CPF_NoDestructor` 跳过无析构负担类型（与引擎 `DestructorLink` 的非 native 条件一致，但**不再依赖可能为空的 DestructorLink**）。
- **未改**：`CallCSharp(UObject*, FFrame&)` 2 参重载（`UCSharpMixinFunctionLibrary` 路径，不在本探针/本项范围；原 F-MIX-030 边界已声明仅注入帧路径）；普通 `FCSharpFunctionDescriptor` override 路径；其它容器/结构体未穷举压力。
- 17:44 候选修复先与探针一起编译验证，17:52 清理探针/夹具，17:52:33–17:53:13 纯构建；插件提交只包含 1 个源文件；终态工作树仅既有 `M Source/SourceCodeGenerator`。

## 3. 验证证据

### 3.1 探针（修复后 3 轮，`run-b312-generic.ps1 … -MaxSec 300 -Driver b328_mixin_driver.py`）

| 轮次（tag） | before UsedPhysical (B) | @1024 Δ (MiB) | @2048 Δ (MiB) | 1024→2048 Δ (B) | 斜率 (B/次) | Reset+GC 后较 before (MiB) |
|---|---:|---:|---:|---:|---:|---:|
| `b331-fmix030-fixprobe-1` | 3,550,748,672 | +0.223 | +0.852 | +659,456 | +644 | +4.24 |
| `b331-fmix030-fixprobe-2` | 3,581,542,400 | +0.418 | −3.441 | −4,046,848 | −3,952 | +8.20 |
| `b331-fmix030-fixprobe-3` | 3,568,451,584 | +0.191 | +0.582 | +409,600 | +400 | +35.68 |

- 3/3 轮 `destructor_link_count=0`；3/3 `out_string_side_effect=777`；3/3 exit0、new crash0、error_hits0；每轮 CSV **2108/0 同 SHA `0E153AEA…6C34`**。
- 对比 B-331 修复前：@1024 +15.66～19.18 MiB → 现在 +0.19～0.42 MiB；@2048 +88.30～92.33 MiB → 现在 −3.44～+0.85 MiB；1024→2048 斜率由 +73 KiB/次 降为 −3.9 KiB～+0.6 KiB/次（测量噪声级）。主泄漏已消除。
- 日志：`Saved/Retest/out/b331-fmix030-fixprobe-{1,2,3}/editor.log`；探针源码归档 `Saved/Retest/b330/fmix030/B330MixinMemProbe.cpp.artifact`（含 `destructor_link_count` 与 GC 后测点）。

### 3.2 静态 / 实编 / 回归

| 门禁 | 结果 | 证据 |
|---|---|---|
| 风格对 parent/基线 | `b30-style-lint -Base c3c34021 -Target 4fe2b5c9` **PASS**；`-Base fb289da7 -Target 4fe2b5c9` **PASS**；`-Base 7bd5a67a` 工作树（同最终源码）**PASS**（OverWidth=0/Trailing=0/SpaceFail=0） | `b331/logs/style-*.txt` |
| C++17 语法 / whitespace | `b29-xversion-lint -Mode Syntax -DiffBase fb289da7` **CLEAN**；`git diff --check` 0 | `b331/logs/xversion-syntax-current.txt` |
| 5.6 Editor（修复+探针） | Succeeded，4 actions，49.71 s | `b331/logs/build-56-editor-probe.log` |
| 5.6 Editor（纯修复） | **Succeeded**，4 actions，51.21 s；复跑（Game build 前）通过 | `b331/logs/build-56-editor-pure.log` |
| 5.6 Game target | **Succeeded**，3 actions，102.84 s（仅重新编译/链接 Runtime 模块与 exe） | `b331/logs/build-56-game.log` |
| UE5.0 Editor（修复） | UE50CheckEditor **exit 0**，4 actions，114.68 s，0 warning/0 error；复跑 `Target is up to date` 4.47 s | `b331/logs/build-ue50check-editor.log`（最终 up-to-date；首趟读数见终端/本记录） |
| 回归（修复+夹具，清探针前） | `b331-fix-with-fixture-regression`：2×2108/0 同 SHA，Mixin132×2，exit0 crash0 错误0 | `out/b331-fix-with-fixture-regression/` |
| 回归（清理后终态纯构建） | `b331-final-regression`：**2×2108/0 同 SHA `0E153AEA…6C34`**，Mixin132×2，exit0 crash0 错误0，editor.log 1612 行、error_pattern_hits 0 | `out/b331-final-regression/`、`b331/logs/run-b331-final-regression.txt` |

- 清理：移除临时 `B330MixinMemProbe.cpp` 与 `TempFMixAuditMixin.cs`；`dotnet build Script\Game\Game.csproj -t:Rebuild` 0 warning/0 error（35.69 s）；`b331-regen-codeanalysis-final` exit0，Dynamic.json 1351 B / DynamicFile.json 4426 B，探针引用 0；子模块 5.0→5.5 ee7d22f 已恢复。
- 终态哈希 `b331/final-56-hashes.txt`：Game.dll `E26C1663…499010E`；UE.dll `72E9E765…F7C4882F2`；Interop `2BAE18EF…7E7B28798`；UnrealEditor-UnrealCSharp.dll `DB0FF53E…B3410206E`；Core `B2D59A72…DB370B66`；Editor `97C12F77…C4DB4`；UnrealCSharpTest.exe `8625D2E1…1137DA0`（Game target 重编后）。

## 4. 残余边界（如实登记）

1. **Reset+GC 后读数仍波动**：修复后 3 轮 after_reset_gc 较 before 为 +4.24 / +8.20 / +35.68 MiB，未回到零且第 3 轮偏高；但 2048 次调用阶段已完全平稳（−3.44～+0.85 MiB），after_reset_gc 的增幅不再与调用次数相关，含 PIE 结束、`Reset`、全量 GC 与其它引擎分配的噪声。是否还有与 out FString 无关的残留未定位，作为后续观测边界，不阻断本次主泄漏修复。
2. **仅修 3 参注入帧重载的清理**；2 参 `CallCSharp(UObject*, FFrame&)`（`UCSharpMixinFunctionLibrary` 路径）仍按旧 `DestructorLink` 循环，理论上同样受 native-class DestructorLink 为空影响；本轮未挂探针验证、未修改，建议后续单独评估。普通 `FCSharpFunctionDescriptor` override 路径不在范围。
3. 仅测 `MixinOutStringProbe(ref FString)`，未穷举 out/ref 的 `TArray`/`FText`/结构体/委托等；修复用统一 `InitializedParamProperties` + 析构，回归 132 Mixin 用例通过，但未做全类型压力。`GMalloc->GetAllocatorStats` 仍返回 0（不可用），观测为进程级 `UsedPhysical`。

## 5. 台账与建议

- `01` F-MIX-030 由 P2/活跃 → **✅ 已修复（B-332，提交 `4fe2b5c9`）/ 已关闭（残余边界见 370 §4）**；`05` 追加 §202；README/INDEX 追补 370；369 加 B-332 追补。
- 插件 `develop` 本地 ahead 2（`c3c34021` → `4fe2b5c9`，未推送）；工作树仅既有 `M Source/SourceCodeGenerator`；审计库 main 本轮再本地提交（未推送）。
- 下一步：F-CV-014 的 5.8 实编与逐 API 依据（或决定 README 上限口径）；随后可评估 2 参 `CallCSharp` 同类清理与更多非 POD 类型的定向压力。

> 🟠 **2026-12-25 B-333 追补（报告 371）**：本页 §4 第 2 条的“2 参 `CallCSharp` 旧清理未改”已由 B-333 提交 `adcc8d26` 修复，其 by-value 复合参数另有 `CopyValue` 临时托管包装残留，**新开 F-MIX-035 P2/活跃**；普通 override 的 DestructorLink 清理亦已修。详见 [371](<371-轮B-333-剩余DestructorLink清理-普通override已修-两参Mixin仍余by-value复合参数泄漏（2026-12-25）.md>)。
