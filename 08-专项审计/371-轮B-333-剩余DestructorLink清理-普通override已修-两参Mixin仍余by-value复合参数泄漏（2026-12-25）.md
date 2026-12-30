# 371-轮 B-333：剩余 DestructorLink 清理路径排查与修复（2026-12-25）

> 🟢 **最终状态（2026-12-30，B-339/377）**：用户最终提交 `09a1ad451556fdaf4ee27bedf63677bf7d607248`（`develop`=`origin/develop`，parent `204c6b44`，2 files +22/−25）已落地，工作区 clean。**当前交付锚点为 `09a1ad45`**；本页旧过程哈希（如 `c3c34021`/`4fe2b5c9`/`adcc8d26`）仅作历史，最终状态见 [377](<377-轮B-339-最终提交09a1ad45与审计台账对齐（2026-12-30）.md>)。

> 🔴 **B-334 撤回提示（2026-12-25，报告 372）**：本页 §3 把 by-value FString 的 `CopyValue` 增长判为泄漏 / F-MIX-035 **作废并撤回**。跨 GC 二轮/五轮实验证明那是 `.NET GC.Collect()` 后在同一 game-thread 命令内立即测 `UsedPhysical` 的误判：`FString` finalizer 经 `AsyncTask(GameThread)` 的 `RemoveStringReference` 尚未执行，且 CoreCLR/分配器保留高水位；等待 tick 后第 2～5 轮仅瞬时 +4.3～8.5MB 并回到本轮基线，平台不累积。**本页 §1/§2/§4 的 DestructorLink 清理修复（adcc8d26）、实编与回归结论仍有效；F-MIX-035 已撤回为非缺陷。** 详见 372。

> **性质**：跟进 B-332 边界，对仍依赖 `DestructorLink` 的两条路径做定向探针与清理修复。**插件提交**：`adcc8d26`（`develop`，parent `4fe2b5c9`；2 files +19/−19，本地未推送）。**审计库**：更新 01/370/README/INDEX，新增 371，并新登记 **F-MIX-035（P2 / 活跃）**。
> **一句话**：**普通 override `FCSharpFunctionDescriptor` 路径完全修复**（2048 次 `UsedPhysical` 从 +164.29MB 降到 GC 后 −0.82MB）；**两参 `FCSharpMixinDescriptor::CallCSharp` 的 `DestructorLink` 清理也已修**（从 +261.96MB 降到 +108.50MB），但暴露出**另一个独立残留**：by-value 复合参数经 `FManagedFunctionDescriptor::Invoke` 的 `CopyValue` 临时托管包装仍有 **约 72 KB/次** 增长（2048 次 +105～108MB；.NET GC 后仍 +105.46MB），**不能宣称两参路径已完全修复**，已新开 **F-MIX-035 P2/活跃** 待定位。

## 0. 结论摘要

| 路径 | 修复前（2048 次，较 before） | 修复后（2048 次，较 before） | 状态 |
|---|---:|---:|---|
| 普通 override：`SetStringValueFunction(FString)` → `FCSharpFunctionDescriptor::CallCSharp` | **+164,294,656 B（156.68 MiB）**；@1024 +12,427,264 B（11.85 MiB）；1024→2048 斜率 148,308 B/次 | 无 .NET GC 的两次：+17.87 / +21.74 MB；**在 `.NET GC.Collect()` + `WaitForPendingFinalizers` 后：call_delta = −819,200 B（−0.78 MiB）**（run3：before 3,609,071,616 → after 3,658,285,056；@2048 前 7,192,576 B） | **✅ 已修复**（同一根因 DestructorLink=0；清理改为逆序析构已初始化参数） |
| 两参 Mixin：`Descriptor->CallCSharp(Actor, Stack)` 调用 `MixinStringValueProbe(FString Value)` | **+261,959,680 B（249.82 MiB）**；@1024 +110,235,648 B（105.13 MiB）；1024→2048 斜率 148,168 B/次 | +101.95 / +107.99 / +108.50 MB（run1/2/3）；run3 .NET GC 后仍 **call_delta +105,455,616 B（100.57 MiB）**；斜率仍约 71–74 KB/次 | **🟡 部分修**：DestructorLink 清理已修；**F-MIX-035 残留未修** |

- 两根路径在探针中均记录 `destructor_link_count=0`（B-332 已证 3 参同函数；本轮又证 override `SetStringValueFunction` × `FCSharpFunctionDescriptor` 与两参 descriptor 同样为 0）。
- 修复前两条路径均约 **148 KB/次**（≈ 2×64KiB 的 by-value FString 副本）；应用同样的「跟踪实际 Initialize 参数并逆序析构」后，override 路径的 2 份均被释放（.NET GC 回收临时托管垃圾后回基线）；两参 Mixin 路径释放了 `Params` 中的一份，**另一份仍在 `CopyValue`/托管包装路径**（新发现）。

## 1. 本轮探针与证据

### 1.1 夹具与方法（全部临时，已删除）

- 归档探针：`Saved/Retest/b333/archived-probes/B333CleanupProbe.cpp.artifact`；驱动：`Saved/Retest/b333/b333_cleanup_probe_driver.py`；夹具：`Saved/Retest/b333/TempFMixAuditMixin.cs`（复制到 `Script/Game/UnrealCSharpTest/UnitTest/Mixin/TempFMixAuditMixin.cs`，仅用于本轮）。
- 夹具在原 Mixin 审计基础上增加：`MixinStringValueProbe(FString Value)`（`Int32Value = Value.ToString().Length`，by-value FString），`MixinResetRetainedStringProbe()`（重置 `TestCSharpFunctionActor` 的静态 `RetainedStringParameter/Value`，避免测试断言在探针中抛异常），`MixinDotNetGcProbe()`（`System.GC.Collect(); WaitForPendingFinalizers(); Collect();`）。
- 探针命令（均 `8×256＝2048` 次，每批记录 `UsedPhysical`）：① `UnrealCSharp.B333Mixin2ArgStringValue`：从 `FCSharpMixinFunctionRegistry::Get().FindDescriptor(MixinStringValueProbe)` 取 descriptor，构造 `FFrame` + 32768 个 `'Y'` 的 `EX_StringConst` 字节码，直接 `Descriptor->CallCSharp(Actor, Stack)`（即两参 `UCSharpMixinFunctionLibrary::CallCSharpFunction` 的内层入口）；② `UnrealCSharp.B333OverrideStringValue`：取 native UFunction `SetStringValueFunction`（`FT=FCSharpFunctionDescriptor` 的 override 路径），在已带非空 `TestCoreSubsystem` 的既有 actor 上 `Function->Invoke(Actor, Stack, nullptr)`，32KiB `'Z'` 字面量；③ `UnrealCSharp.B333Reset`：UE `CollectGarbage` 观测。
- **一个作废的早期探针 run**：`b333-pre-fix-probe-1` 在 fresh actor 上调用 override，`TestCoreSubsystem` 为空触发 4098 条 `Unhandled Exception`、`side_effect_len=8`，其内存数据不可作泄漏归因（仅保留作调试记录）；已改用带 `TestCoreSubsystem` 的测试 actor 并重置 retained 静态值，`b333-pre-fix-probe-2` 起 `side_effect_len=32768`、`error_hits=0`。

### 1.2 修复前基线（`b333-pre-fix-probe-2`，当前 parent 4fe2b5c9 代码）

| 路径 | 1024 次 Δ (B) | 2048 次 Δ (B) | 1024→2048 斜率 (B/次) | 副作用 / 错误 |
|---|---:|---:|---:|---|
| mixin2arg `MixinStringValueProbe(FString)` | 110,235,648 | **261,959,680** | 148,168 | side_effect=32768；exit0；error_hits=0 |
| override `SetStringValueFunction(FString)` | 12,427,264 | **164,294,656** | 148,308 | side_effect_len=32768；exit0；error_hits=0 |

- 两者 `destructor_link_count=0`；`MixinStringValueProbe` descriptor 非空（function/descriptor 日志）；证明旧 DestructorLink 循环不释放参数。

### 1.3 修复后复测（提交前工作树＝最终 `adcc8d26` 源码）

| run（tag） | mixin2arg @1024 | mixin2arg @2048 | override @1024 | override @2048 | 备注 |
|---|---:|---:|---:|---:|---|
| fix-probe-1 | 28,856,320 | 101,949,440 | 286,720 | 17,874,944 | 未执行 .NET GC |
| fix-probe-2 | 32,432,128 | 107,986,944 | 1,232,896 | 21,741,568 | `B333Reset` 的 UE `CollectGarbage` 后仍不降（见日志） |
| fix-probe-3 | 32,436,224 | 108,503,040 | 4,718,592 | **7,192,576** | 跑完执行 `MixinDotNetGcProbe` |

- **run3 .NET GC 后**：mixin2arg `before_gc=3,664,908,288` → `after_gc=3,661,856,768`（仅 −3,051,520 B）；较调用前 `before=3,556,401,152` 仍净增 **+105,455,616 B**。override `before_gc=3,666,296,832` → `after_gc=3,658,285,056`（−8,011,776 B）；较 `before=3,609,071,616` **−819,200 B**，基本回到基线 ⇒ override 主泄漏已消。
- 3 轮（run1/2/3）均为 exit0、`error_hits=0`、每轮 CSV 2108/0 同 SHA（b333 每轮 CSV 与 0E153AEA…6C34 一致；均通过）。
- 结论：`FCSharpFunctionDescriptor` 的 by-value FString 泄漏由本轮 DestructorLink 清理修复；两参 Mixin 路径的 **DestructorLink 部分已修**（261.96→108.50MB），但 **by-value 参数还有其他来源的约 64KiB/次残留**，不是本轮修复不生效的 DestructorLink 部分。

## 2. 代码修改（提交 `adcc8d26`，2 文件 +19/−19）

### 2.1 `FCSharpFunctionDescriptor.cpp`（普通 override 路径）
- 新增 `TArray<FProperty*> InitializedParamProperties;`；在参数循环 `Property->InitializeValue_InContainer(Params)` 后立即 `Add(Property)`（所有参数，含 OutParm）。
- 清理块（`Params != nullptr && Params != InStack.Locals`）不再遍历 `FoundFunction->DestructorLink`（原实现还跳过所有 OutParm），改为按 `InitializedParamProperties` 逆序对非 `CPF_IsPlainOldData|CPF_NoDestructor` 属性 `DestroyValue_InContainer(Params)`；`BufferAllocator->Free` 不变。
- 与 B-332 三参修复相同策略，配对初始化；实测 override FString 泄漏消除。

### 2.2 `FCSharpMixinDescriptor.cpp` 两参 `CallCSharp(UObject*, FFrame&)`
- `InitializedOutProperties` → `InitializedParamProperties`，并 `Reserve(PropertyDescriptors.Num())`。
- 在非 out 参数的 `Property->InitializeValue(ParamAddress)` 后 `Add(Property)`；在 out 参数 `MostRecentPropertyAddress == nullptr` 的 `InitializeValue(ParamAddress)` 后也 `Add(Property)`（原仅此处记 InitializedOutProperties）。
- 清理块删除 `DestructorLink` 循环，改为按 `InitializedParamProperties` 逆序对非 POD/NoDestructor 属性 `DestroyValue_InContainer(Params)`（ReturnParm 从未被 Initialize，不在数组内）。
- **作用**：`UCSharpMixinFunctionLibrary::CallCSharpFunction/GetCSharpProperty/SetCSharpProperty` 的 CustomThunk 调用 `Descriptor->CallCSharp(InTarget, Stack)` 的清理不再依赖空的 DestructorLink；显式 out/ref 且提供了调用方地址的参数仍不初始化临时 Params（不在数组），与原语义一致。
- **仍然泄漏的部分见 §3**（不在两参清理块内）。

## 3. 新发现 F-MIX-035（P2 / 活跃）：by-value 复合参数经 `CopyValue` 的临时包装未释放

- 触发：两参 Mixin `MixinStringValueProbe(FString Value)`（非 ref、非 const& 的 by-value FString）；本轮修复后仍约 64KiB/次增长，且 `.NET GC.Collect()+WaitForPendingFinalizers()` 后不回收（105.46MB 仍在 `UsedPhysical`）。
- 高度指向代码：`FManagedFunctionDescriptor.cpp:46-54`，对非 `ReferencePropertyIndexes` 的非原始类型走 `PropertyDescriptor->Get<FPropertyArgument::FReturn>(PropertyDescriptor->CopyValue(PropertyAddress), &ManagedHandle)`；`TCompoundPropertyDescriptor.inl:33-48` 的 `CopyValue` 用 `FMemory::Malloc(ElementSize)` + `InitializeValue` + `CopySingleValue` 生成一份临时拷贝；`FStrPropertyDescriptor.cpp:22-35` 的 `Get<FReturn>` 用 `AddStringReference<FString, true, false>` 将其登记为 **IsNeedFree=true** 的托管包装（`FStringRegistry.inl:48-63` 放进 `ManagedHandle2Value`）。`Invoke` 结束只处理 `OutPropertyIndexes`，没有显式释放该临时输入包装。
- 推论（待下一轮验证）：该残留对所有 by-value 复合实参（FString/TArray/FStruct/FText/Map/Set 等 `IsCopyValueProperty`）都可能存在，是比 DestructorLink 更广的 `Invoke` 参数封送生命周期问题；本轮只实测 FString，不能下全量结论。
- **新开 `F-MIX-035`：P2，活跃；下一轮定位 `FManagedFunctionDescriptor::Invoke` 临时 CopyValue 包装/托管句柄的释放；修复前不要宣称两参 Mixin 路径无泄漏。**
- 顺带：本轮的 .NET GC 实验显示 `CollectGarbage`（UE GC）不会释放这类托管包装，后续比较需用 `MixinDotNetGcProbe` 这类显式 CoreCLR GC 或分配计数。

## 4. 实编 / 回归 / 清理（终态）

| 门禁 | 结果 | 证据 |
|---|---|---|
| 5.6 Editor（修复+探针；非终态） | Succeeded（49.87s / 46.57s / 50.54s 三次含探针重编） | `b333/logs/build-56-editor-probe.log` |
| 5.6 Editor 纯修复 | **Succeeded**，4 actions，45.73 s | `b333/logs/build-56-editor-pure.log` |
| 5.6 Game target | **Succeeded**，3 actions，52.36 s | `b333/logs/build-56-game.log` |
| UE5.0 Editor（修复） | exit0，83.44 s，0 warning/0 error；复跑 up-to-date 4.16 s；5.0 临时子模块 b851f88 → 已恢复 5.5 ee7d22f | `b333/logs/build-ue50check-editor.log`、`...-r2.log` |
| 回归（修复+临时夹具，清理前） | `b333-fix-with-fixture-regression`：2×2108/0 同 SHA，Mixin132×2，exit0 crash0 错误0，editor.log 1617 行 error hits0 | `out/b333-fix-with-fixture-regression` |
| 回归（清理后终态纯构建） | `b333-final-regression`：**2×2108/0 同 SHA `0E153AEA…6C34`**，Mixin132×2，exit0 crash0 错误0，editor.log 1614 行 error hits0 | `out/b333-final-regression`、`logs/run-b333-final-regression.txt` |
| 静态（工作树/提交树） | b30 `-Base fb289da7` PASS、`-Base 7bd5a67a` 工作树 PASS；提交后 `-Base 4fe2b5c9 -Target adcc8d26` PASS、`-Base fb289da7 -Target adcc8d26` PASS；b29 Syntax CLEAN；git diff --check 0 | `b333/logs/style-*.txt`、`xversion-syntax-current.txt` |

- 清理：删除 `B333CleanupProbe.cpp` 与 `TempFMixAuditMixin.cs`；`dotnet build Game.csproj -t:Rebuild` 0/0（31.17s）；`b333-regen-codeanalysis-final` exit0，Dynamic.json 1351 B / DynamicFile.json 4426 B，探针引用 0；子模块恢复 `ee7d22f`（5.5）。
- 终态哈希 `b333/final-56-hashes.txt`：UnrealEditor-UnrealCSharp.dll `F9598CC8…E96C36982`；Game.dll `BD68E186…967C1F66`；UE.dll `7D36EC73…0B49B2`；Interop `2BAE18EF…7E7B28798`；Core/Editor 同 B-332；UnrealCSharpTest.exe `B4A32A3D…25D5FA8D`。
- 仓库：插件 `develop` ahead 3（`c3c34021`→`4fe2b5c9`→`adcc8d26`，未推送），工作树仅既有 `M Source/SourceCodeGenerator`；审计库本轮再本地提交（未推送）。

## 5. 下一步

优先 **F-MIX-035**：定位 `FManagedFunctionDescriptor::Invoke` 对 by-value 复合参数的 `CopyValue` 临时包装/句柄生命周期（focused probe 已可复现：`MixinStringValueProbe(FString)` 2048 次 +108.5MB，.NET GC 后 +105.5MB）。修复验收：该探针 2048 次不再线性增长、.NET GC 后回到基线、副作用 32768、回归 2108/0 ×2、5.6/5.0 构编；同时补测 by-ref/显式 out 等不受影响。之后再回到 F-CV-014 的 5.8/逐 API 证据。
