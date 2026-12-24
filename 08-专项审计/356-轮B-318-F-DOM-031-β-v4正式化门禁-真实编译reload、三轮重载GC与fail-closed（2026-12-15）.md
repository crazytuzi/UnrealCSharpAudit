# 轮 B-318 F-DOM-031：β-v4 正式化门禁——真实编译 reload、三轮重载+GC、fail-closed 与冻结候选（2026-12-15）

> 🟢 **2026-12-24 最新提交对照（[README 的 2026-12-24 当前状态](../README.md)）**：本页的 β-v4 正式化门禁、真实编译 reload、三轮重载和 fail-closed 读数属于当时历史分支；最终提交没有重跑这些门禁，页面结果不能当作 `204c6b44` 的验证。最新提交为 `204c6b44b5f5c3a625fd98edd4fc715ba358c3b5`（`develop`＝`origin/develop`，parent `fb289da7`）；最新整体对账见 [README 的 2026-12-24 当前状态](../README.md)。

> ➕ **2026-12-15 B-319 后续（报告 [357](<357-轮B-319-F-DOM-031-β-v4形状变更矩阵、真实增量去重与内存观测（2026-12-15）.md>)）**：真实映射文件增量→去重跳过 full 已通过；类签名/属性类型/删除通过；**接口新增方法/换父接口发现两项既有生成限制（未修，提交 blocker）**；3轮内存进程级稳定（WS 3419.5→3383.6→3359.4 MB，Private 4123.9→3944.1→3980.6 MB），托管堆/ALC未取。候选补丁不变。

> **输入**：`Saved/Retest/b317/a2-beta-v4-hardening.patch`（β-v4 原型）。**输出**：`Saved/Retest/b318/a2-beta-v4-candidate.patch`（8 个源码文件差异中的 7 个 C++/H 文件；`git apply --check` 对 clean `fb289da7` 成功）。
> 生产插件最终已还原 clean `fb289da7` 并重建；测试工程保留 B-317 重做的 BP fixture 与最终 `Game.dll 059E…0C7977`。所有测试均为重做 fixture 的全量 **2108** 条。

---

## 0. 结论摘要

| 门禁 | 结果 | 证据 |
|---|---|---|
| **真实编辑→真实编译→reload→新属性/新 UClass→全量** | ✅ 通过（reload 发生于编译后的下一次 PIE pre-begin 流程） | 新加 `B318CompileReloadMarker` UProperty；`UnrealCSharp.Editor.Compile` 重新构建出 `EA2E4CBF…009811`（059E→EA2E）；PIE#2 reload 后 canonical dynClass `…411C085280→…412F499380`、`hasMarker=0→1`、iface `…411BD19100→…412F503200 valid=1`；PIE#2 **2108/0** SHA `0E153…`；Mixin 14/14/14。 |
| **连续 3 次重载 + 3 次 obj gc（同一进程）** | ✅ 功能通过 | 4 份 CSV 全 **2108/0**、同 SHA `0E153…6C34`；exit0、新 crash dir0、错误日志0；每次 `inactive→active willGenerate=1→full executed ok` 各一次；每轮 canonical dynClass/interface 指针都换新；每样本 Mixin14/14/14。 |
| **失败路径 fail-closed** | ✅ 通过（临时注入 scope 不执行） | 注入 `UC_B318_FORCE_SCOPE_FAILURE` 后：Error `Full dynamic generator skipped...`；无 full success 日志；`generatedSinceReload=0`（旧类指针未变）；Mixin descriptors **0**（未广播 OnEndDynamicGenerator）；清除注入重试后成功，`generatedSinceReload=1`、Mixin14/14/14、PIE#2 2108/0。 |
| **内存 / ALC 指标** | ❌ 未采集 | 无 WorkingSet/PrivateBytes/ALC 计数；多轮通过只能说明功能稳定/无 crash，不等于无泄漏。 |
| **真实 DoWork 增量预生成→激活去重跳过分支** | ⚠️ 未端到端取得 | 本轮真实编译走新 partial 文件 → 编译置 Outdated → PIE pre-begin reload→激活 full 生成（`alreadyGenerated=0 willGenerate=1`，生成一次）。未触发真实 `Generator(FileChanges)` 非空后的跳过（B-317 只由第二次激活入口命中过跳过）。 |

**结论**：真实编译 reload、3 轮功能稳定与 fail-closed 三项均有正证，β-v4 可作为可审阅的冻结候选（不是已合入修复）。但提交前仍需补内存/ALC 指标、真实增量去重路径、以及 B-319 形状变更矩阵；不能称“全部门禁通过”。

---

## 1. 候选补丁内容

### 1.1 沿用 β-v4 原型（B-317）
- `FCoreCLRDomain::UnloadAssembly` 不再 `FDynamicGenerator::Reset()`；卸载开头 `FDynamicGenerator::NotifyDomainReloaded()` 清成功记账。
- `FDynamicInterfaceGenerator` 动态接口旧路径：`PurgeClass/ReInstance` 改为旧接口移出 maps、改 `DYNAMIC_REINSTANCE_*` 让名、`RemoveFromRoot` 不强制 MarkAsGarbage，从新反射 `GeneratorInterface(Outer,...)` 新建 UInterface。
- `UnrealCSharp::OnUnrealCSharpCoreModuleActive` editor 非首次激活在广播前生成（现在带 dedupe）。
- `FDynamicGeneratorCore::Reset` `PendingAccessors.Empty()`。
- `FDynamicGenerator` 成功生成记账 + `OnUnrealCSharpCoreModuleActive` 条件 `bIsReactivation && !HasGeneratedSinceLastReload()`。

### 1.2 B-318 新增 fail-closed
`FScriptDomainScope.h`：增加 `bool bExecuted{}`，只有 `ScriptDomain->IsInitialized()` 且 `InFunction()` 执行后才置 true；提供 `bool IsValid() const`。

`FDynamicGenerator.cpp`（完整 `Generator()`）：
```cpp
FScriptDomainScope DomainScope([&bDidGenerate]() { ...; bDidGenerate = true; });
if (!DomainScope.IsValid())
{
    UE_LOG(LogUnrealCSharp, Error, TEXT("[B-318] Full dynamic generator skipped: script domain unavailable or failed to initialize; success not recorded, generation not broadcast."));
    return;  // ON_SCOPE_EXIT 仍执行 Core::Reset；不置成功标志、不广播 OnEndDynamicGenerator
}
FUnrealCSharpCoreModuleDelegates::OnEndDynamicGenerator.Broadcast();
```
`FDynamicGenerator::Generator(const TArray<FFileChangeData>&)`（增量）：
```cpp
FScriptDomainScope DomainScope([&ChangedFiles, &bDidGenerate]() { ...; bDidGenerate = true; });
if (!DomainScope.IsValid()) { UE_LOG(LogUnrealCSharp, Error, TEXT("[B-318] Incremental dynamic generator skipped (%d changed file(s)): ..."), ChangedFiles.Num()); }
#if WITH_EDITOR
if (DomainScope.IsValid() && bDidGenerate) { bHasGeneratedSinceLastReload = true; }
#endif
FDynamicGeneratorCore::EndCodeAnalysisGenerator();
```
→ 失败时不记成功账、不广播成功；下一次激活因 `HasGeneratedSinceLastReload()==false` 仍会尝试 Generator（可重试）；有 Error 级别诊断。其它调用点不使用 `IsValid()`，兼容。

**候选补丁不含**：任意外部观测日志（`[B318ACT]`/`[B318GEN]`）、探针（`B317MixinProbe.cpp`/`B318Probe.cpp`）、`UC_B318_FORCE_SCOPE_FAILURE` 注入块。均只存在验证构建，已归档/移除。

---

## 2. 真实编译 reload 端到端（`b318-compile-reload`）

**做法**：`b318_compile_reload_driver.py` 在 PIE#1 2108/0 后向 `Script/Game/UnrealCSharpTest/UnitTest/Dynamic/RawDynamicFunction/` 写新 partial C# 文件 `B318CompileReloadMarker.cs`（236B，`[UProperty, BlueprintReadWrite] public int B318CompileReloadMarker { get; set; } = 318;`，不改变其它成员），随后发 `UnrealCSharp.Editor.Compile`。

**日志/哈希**（`out/b318-compile-reload/editor.log`、`run-compile-reload.txt`）：
- 编译前 probe：`dynClass=000000411C085280 marker=0 hasMarker=0 iface=000000411BD19100 ifaceValid=1 generatedSinceReload=1`。
- `10:09:45.262 [b318compile] console: UnrealCSharp.Editor.Compile`；Game.dll `059E13F0…0C7977 → EA2E4CBF8A21DA04D9D87CAF03549A31020FF9CD8127FF1F30083D697F009811`（Content 与 Script/Game/bin 均该 SHA，证明真实编译产新程序集）。
- 编译后在 PIE#2 前的 probe（11:11:11 与 11:29:29）仍 `hasMarker=0`、旧 dynClass；说明此 console 编译路径把模块置 Outdated，**reload 发生在下一次 PIE 的 pre-begin**（不是编译完成时立即 Activate）。
- `02.11.29.836 [B318ACT] inactive` → `02.11.29.847 [B318ACT] active first=0 alreadyGenerated=0 willGenerate=1` → `02.11.30.107 [B318GEN] full executed ok`。
- PIE#2 CSV `UnrealCSharp-…10-11-32-632.csv` **2108/0** SHA `0E153AEA…6C34`。
- reload 后 probe：`dynClass=000000412F499380 marker=00000001B5447C60 hasMarker=1 iface=000000412F503200 ifaceValid=1 generatedSinceReload=1`；Mixin `14/14/14`。
- `obj gc` 在 PIE#2 前执行；exit0、新 crash dir0；错误模式匹配数0。

**判读**：从真实 C# 源改动开始，经插件真实编译（dotnet build 输出新 DLL）到真实 PIE pre-begin reload，重载后的新 UClass 带来了新 `FProperty`，PIE 全量通过，Mixin descriptor 恢复 → **真实编译 reload 链路已端到端验证**。
**边界**：本轮编译的是新 partial 文件，未走 `FCSharpCompilerRunnable::DoWork` 的 `FDynamicGenerator::Generator(FileChanges)` 增量预生成（新文件不在 CodeAnalysis dynamic 文件映射内，ChangedFiles 为空）。因此本轮激活生成是唯一一次，不是“已有增量生成→跳过 full”的去重跳过路径。后者的真实映射触发仍未验证；B-317 只由第二个激活入口（alreadyGenerated=1）命中过跳过分支。

---

## 3. 同进程 3 轮重载 + GC（`b318-multiround`）

**做法**：恢复原 `Game.dll 059E…`、删除 marker 源；`b318_multiround_driver.py`：初始 PIE#1 → `SetActive0/1`（reload1）→45s→`obj gc`→12s→PIE#2，重复到 PIE#4。

**结果**（`run-multiround.txt`、`out/b318-multiround/`）：

| PIE | CSV | rows | failed | SHA |
|---|---|---:|---:|---|
| 初始 PIE#1 | `…10-14-15-169.csv` | 2108 | 0 | `0E153…6C34` |
| reload1 后 PIE#2 | `…10-15-30-484.csv` | 2108 | 0 | `0E153…6C34` |
| reload2 后 PIE#3 | `…10-16-45-785.csv` | 2108 | 0 | `0E153…6C34` |
| reload3 后 PIE#4 | `…10-18-0-988.csv` | 2108 | 0 | `0E153…6C34` |

- exit0、新 crash dir0、错误模式匹配0。
- 三个 cycle 日志各为：`[B318ACT] inactive` → `active first=0 alreadyGenerated=0 willGenerate=1` → `[B318GEN] full executed ok` **各一次**（02:14:29/30、02:15:44/45、02:17:00/00）。
- canonical 指针逐轮换新（GC 前后同次采样一致）：
  - reload1：dynClass `…413850CF80` / iface `…413A5ED980`
  - reload2：dynClass `…4173324380` / iface `…41738DC080`
  - reload3：dynClass `…4135A64100` / iface `…41522EDC00`
  均 `ifaceValid=1 generatedSinceReload=1 hasMarker=0`。
- Mixin 每次采样均 `mixinFunctions=14 descriptors=14 execBound=14`。
- **未采集内存/ALC**：没有 WorkingSet/PrivateBytes/ALC 计数；不据此声称内存无泄漏。建议下一轮在同一 driver 加外部进程采样与 .NET 分配/ALC 计数。

---

## 4. 失败路径 fail-closed（`b318-failclosed`）

**注入**：仅验证构建在 `FScriptDomainScope` 构造开头检查 `UC_B318_FORCE_SCOPE_FAILURE` 环境变量非空即返回（不执行回调，`IsValid()==false`）。驱动在 `SetActive0` 后设此 Python 进程环境变量（`os.environ[...] = "1"`），再发 `SetActive1`；失败后清变量重试。

**日志证据**（`out/b318-failclosed/editor.log`）：
1. 强制失败激活：`02.19.06.703 [B318ACT] active first=0 alreadyGenerated=0 willGenerate=1` → `02.19.06.714 LogUnrealCSharp: Error: [B-318] Full dynamic generator skipped: script domain unavailable or failed to initialize; success not recorded, generation not broadcast.`。无 `full executed ok`。
2. 失败后 probe：`dynClass=0000004120226B80 marker=0 hasMarker=0 iface=…1B4E0B180 valid=1 generatedSinceReload=0`（与失败前同旧类指针，成功记账仍0）；`[B317MIXIN] mixinFunctions=14 descriptors=0 execBound=14`（OnEndDynamicGenerator 未广播，descriptors 未重建）。
3. 清环境变量 → `SetActive0` → `SetActive1` 重试：`02.19.27.478 active first=0 alreadyGenerated=0 willGenerate=1` → `02.19.27.996 full executed ok`；随后 probe 新 `dynClass=0000004165817A80`、`iface=0000004165CA5000 ifaceValid=1`、`generatedSinceReload=1`；Mixin **14/14/14**。
4. `obj gc` 存活；PIE#2 CSV `…10-19-59-258.csv` **2108/0** SHA `0E153…`；exit0、新 crash dir0。全 run 仅注入时 1 条预期 `LogUnrealCSharp: Error`，无其它 Error/Fatal。

**范围**：注入的是 scope 不执行（等价脚本域不可用/初始化失败）；未实际制造 hostfxr/CoreCLR 自身加载失败。incremental 路径的 fail-closed 已编码但本轮未注入（本轮无 ChangedFiles 增量）。

---

## 5. 补丁/证据/还原

- 冻结候选：`Saved/Retest/b318/a2-beta-v4-candidate.patch`（9722B，`git apply --check` exit0 on clean `fb289da7`）；diff 7 文件 108 insertions /27 deletions（`git diff --stat` 中 `Source/SourceCodeGenerator` 0 为子模块构建临时切 net8，未入补丁，csproj已还原 net10）。
- 验证构建：`build-b318-observable.log` Succeeded（57.64s）、`build-b318-observable2.log` Succeeded（54.47s）。
- 证据：`Saved/Retest/b318/RESULTS.md`、`b318_compile_reload_driver.py`、`b318_multiround_driver.py`、`b318_failclosed_driver.py`、`B318Probe.cpp.artifact`、`B317MixinProbe.cpp.artifact`、`run-compile-reload.txt`、`run-multiround.txt`、`run-failclosed.txt`、`Game.before-compile-test.dll`；`Saved/Retest/out/{b318-compile-reload,b318-multiround,b318-failclosed}/`。
- 清理：临时日志/注入/探针全部移除；插件 tracked 文件回退 `fb289da7` 并 clean 重建（`build-restore.log` Succeeded，52.98s）；插件 `git status` clean、无本项目 UnrealEditor 进程；marker C# 文件已删除；Content/bin/publish Game.dll 都恢复 `059E13F024B81BC4A0372409190581ED3049C634B369905CAE3513EE5E0C7977`。
- 测试工程保留 B-317 的 BP/资产/runner 改动（报告354/355），不随本次插件还原。

---

## 6. 未完成 / 下一步（B-319 建议）

1. **内存/ALC 指标**：同进程多轮同时采集 WorkingSet/PrivateBytes、ALC 数量/托管堆；本轮未采集，属提交前门禁缺口。
2. **真实增量去重跳过路径**：需修改一个已映射的既有动态源文件触发 `DoWork → Generator(FileChanges)` 非空，再确认激活不会重复全量且结果一致。本轮真实编译是由新 partial 文件触发、经 Outdated→PIE pre-begin 全量一次，不等价于增量预生成去重。
3. **形状变更矩阵（B-319）**：改已有成员签名/属性类型、删除成员/接口、动态接口新增方法/换父接口；确认新 UClass/UInterface 按新反射生成，明确旧 BP fixture 的预期失效与重建策略。本轮只新增了一个 UProperty 的 marker（并证明其进入新 UClass）。
4. **其它后端/打包/真实 CoreCLR 初始化失败** 未验证。

**冻结候选的定位**：可审阅、可重放的 β-v4 正式候选补丁；**不建议直接提交为主干修复**直到内存指标、真实增量去重、形状矩阵补齐及代码审阅通过。

---

## 7. 版本记录

| 日期 | 变更 |
|---|---|
| 2026-12-15 | 新建：B-318；β-v4 fail-closed 与临时观测；真实编译 reload 新 UProperty 验证；3 轮重载+GC 4×2108/0；failclosed 注入/重试通过；冻结候选补丁；记录内存缺口。 |
