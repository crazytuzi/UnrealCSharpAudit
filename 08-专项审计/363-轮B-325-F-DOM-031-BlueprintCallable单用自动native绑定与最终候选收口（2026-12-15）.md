# 轮 B-325 F-DOM-031：BlueprintCallable 单用自动 native 绑定与最终候选收口（2026-12-15）

> 🟢 **2026-12-24 最新提交对照（[README 的 2026-12-24 当前状态](../README.md)）**：本页的 `FCSharpBind` 动态 BlueprintCallable 绑定修复已进入最终提交；页面上的候选补丁、callable-only BP VM 0→42 与哈希属于历史验证，不是 `204c6b44` 的复验。最新提交为 `204c6b44b5f5c3a625fd98edd4fc715ba358c3b5`（`develop`＝`origin/develop`，parent `fb289da7`）；最新整体对账见 [README 的 2026-12-24 当前状态](../README.md)。

> ➕ **2026-12-15 B-326 后续（报告 [364](<364-轮B-326-F-DOM-031-最终候选本地提交、内存复测与审计收口（2026-12-15）.md>)）**：最终候选已应用到插件并本地提交（分支 `audit/dom-031-b325-final`，commit `9205d4c4351e9ff6a76a84182537c1202bfbadd9`，parent `fb289da7`，**不推送**）；提交后复测内存/ALC通过、纯候选postcommit回归2108/0×2同SHA。哈希更正：clean rebuild的纯最终候选为 Game `4D549729…FAD2018A` / UE `C8808BF1…A4B0DA8`；本报告早前记录`059E…/449F…`来自增量旧输出，以B-326为准。

> **结论**：`[UFunction, BlueprintCallable]`（无 BlueprintEvent 属性）的动态 C# 方法此前 Blueprint VM 可编译但静默返回0。B-325 在 `FCSharpBind::BindImplementation(UStruct*)` 中把**动态类自己声明的非 Native BlueprintCallable UFunction** 纳入与 BlueprintEvent 相同的绑定流程；同一 callable-only Blueprint VM 用例从 **0→42**，实现类 UFunction flags `04400000→04400400`（Native+execCallCSharp）。既有 BIE/BNE 路径保持42，纯最终候选全量 **2108/0×2同SHA**。
> **最新最终候选**：`Saved/Retest/b325/a2-beta-v4-b325-callable-dispatch-candidate.patch`，SHA256 `D29641EA8A1A9B02D702B7E515FCB7452CDB992B484BEB6A67243154D4D2E68F`，19156 bytes，10 files，182 insertions/41 deletions；clean `fb289da7` `git apply --check` exit0。

---

## 1. 修复前问题和根因
- B-323 矩阵：接口/实现均为 `[UFunction, BlueprintCallable]` 时，Blueprint 图编译成功(status3, uptodate1)，真实 BP VM 调用返回 **0**；动态 actor 解析到的 ShapeInterfaceMethod flags=`04400000`、native指针为默认 `00007FFABC035B10`，不是execCallCSharp。
- 根因：`FCSharpBind::BindImplementation(UStruct*)` 收集需 native thunk 的函数时只包含 `FUNC_BlueprintEvent` 的函数；仅 `FUNC_BlueprintCallable` 的动态 C# UFunction 不进入 `Bind(...) → RegisterCallCSharpNativeFunction`，所以 BP VM 调用没有进入 C# 实现，默认返回0。

## 2. 修改（BCSharpBind.cpp，唯一新增生产文件）
路径：`Plugins/UnrealCSharp/Source/UnrealCSharp/Private/Registry/FCSharpBind.cpp`；函数：`bool FCSharpBind::BindImplementation(UStruct* InStruct)` 的第二轮 Functions 收集循环。
```cpp
const auto bIsBlueprintEvent = Function->HasAnyFunctionFlags(FUNC_BlueprintEvent);
// B-325: dynamic C# [UFunction, BlueprintCallable] methods without an event attribute
// are real C# implementations, but were never registered with the native thunk.
const auto bIsDynamicCSharpCallable = !bIsBlueprintEvent &&
    !Function->HasAnyFunctionFlags(FUNC_Native) &&
    Function->HasAnyFunctionFlags(FUNC_BlueprintCallable) &&
    Function->GetOuter() == FoundClass;

if ((bIsBlueprintEvent || bIsDynamicCSharpCallable) &&
#if UE_DO_NATIVE_IMPL_OPTIMIZATION && !WITH_OVERRIDE_BLUEPRINT_NATIVE_EVENT
    !Function->HasAnyFunctionFlags(FUNC_Native) &&
#endif
    !Function->HasAnyFunctionFlags(FUNC_Final))
{ ... 原逻辑不变 ... }
```
- 仅新增动态 class 自身声明的非Native、非BlueprintEvent、带 `FUNC_BlueprintCallable` 的 UFunction；native C++ BlueprintCallable（带 FUNC_Native）或非 FoundClass outer/接口自身函数不纳入，避免绑定引擎函数或接口 UFunction。
- 命中后走现有 `Bind(NewClassDescriptor, FoundClass, FunctionName, Function)` → `DuplicateFunction` + `RegisterCallCSharpNativeFunction(Function)` 路径，设置 `FUNC_Native`、native=execCallCSharp、注册FunctionDescriptor。
- 与 B-322 候选相比只新增这个 FCSharpBind.cpp 改动（+14/-1行）；其余文件/Utils/冷启动修复不变。最终候选10 files，182+/41-。

---

## 3. 修复后真实 Blueprint VM 验证
沿用 B-323 真实 Blueprint 方法：transient Blueprint 函数 `B323CallShapeInterface(Target)`，调用接口 UFunction `ShapeInterfaceMethod(41)` 并返回；PIE 内对绑定的 C# 动态 actor 调用。

### 3.1 callable-only（修复后）`out/b325-callableonly-fixed/editor.log`
- fixture `b323/fixture-callableonly/`；managed Game.dll `279DBBCC810CB5D9DA1AA8FF00274B4DE02A13AD12DC2AF62E1266A98088E5E9`；UE.dll fixed449F。
- BP编译 `connect1..4=1`、`compiled status=3 uptodate=1`、generatedFn flags0c420000 parmsSize12 returnOffset8。
- `target Bind valid=1`; `before BP ProcessEvent … initial=-777`。
- **`AFTER BP ProcessEvent result=42 expected=42`**；`ActorResolvedShapeInterfaceMethod=… outer=/Script/CoreUObject.TestB319ShapeActor flags=04400400 native=00007FFA6E583970`。无Unhandled exception。
- 对照修复前 B-323 `b323-bpcall-callableonly`: result0、flags04400000、默认native。→ **0→42 证明修复生效**。

### 3.2 既有 BIE回归 `out/b325-bie-recheck/editor.log`
- fixture eventvariant，managed Game.dll A952…；BP status3；-777→**42**；解析函数 flags=0c400c00 native=…6DED3970。既有 BlueprintImplementableEvent 路径保持。

### 3.3 回归CSV
- callable-only修复 run CSV `UnrealCSharp-CoreCLR-Windows-Development-2026-12-15-20-4-24-773.csv` rows2109 false0（2108/0）。
- BIE recheck CSV `…20-5-34-61.csv` rows2109 false0。

---

## 4. 最终候选纯回归与收口
- 去除 B323Probe、B320Matrix fixture、B324MemoryProbe/B324Probe 后 `build-final-noprobe.log` Succeeded30.88s；原 Game.dll `059E13F0…0C7977`、UE.dll fixed `449F34D3…B2CA5`；重新生成 clean Dynamic.json(1351B)/DynamicFile.json(4426B)，B319条目0。
- `b325/run-regression.txt`（20:07:53→20:09:55 exit0，new crash0）：
  - PIE#1 `UnrealCSharp-CoreCLR-…20-8-28-188.csv` **2108/0** SHA `0E153AEA8CE9DD7CC2EFAD0FB729C62EAB237026916B23027CA1237F158A6C34`
  - PIE#2 `…20-9-44-265.csv` **2108/0** 同 SHA
  - `out/b325-regression/editor.log` 1614行错误模式0。
- **最终候选全量回归通过**；B-324内存/ALC门禁（报告362，B-322候选）与B-323功能矩阵共同构成提交依据。

---

## 5. 提交判断
- F-DOM-031 功能缺口与内存门禁均已收口：冷启动、真实增量/lazy路径、动态接口方法与继承、CodeAnalysis异步覆盖、原生ProcessEvent、Blueprint VM接口调用、仅BlueprintCallable的自动native绑定。
- **建议提交最终候选** `b325/a2-beta-v4-b325-callable-dispatch-candidate.patch`（SHA `D29641EA…D2E68F`）；相对上一版 b322 仅 FCSharpBind.cpp 的B-325改动。
- 仍需在提交说明/文档写清：
  1. `[UFunction]` 只是C#元数据；BluePrint调用请标 `[UFunction, BlueprintCallable, BlueprintImplementableEvent]` 或 `BlueprintNativeEvent`（现在仅BlueprintCallable也可通过自动绑定工作，但显式事件写法仍是B323验证过的既有路径）。
  2. 直接对接口UClass拥有的UFunction调用ProcessEvent仍不派发（B322边界）；接口调用通过实现类UFunction正向路径验证。
  3. 内存门禁数据来自B-322候选的4轮/约4.5分钟窗口；B-325只增加动态callable的绑定，最终候选未重跑5分钟多轮内存（全量回归已通过）。如需绝对最终压力证据，可对最终候选复跑一次b324_memory_driver（预计4.5分钟）。

## 6. 归档/清理
- 候选与日志：`Saved/Retest/b325/a2-beta-v4-b325-callable-dispatch-candidate.patch`、`b325/RESULTS.md`、`build-b325-probe.log`、`build-final-noprobe.log`、`build-restore.log`、`build-restore-managed.log`、`run-callableonly-fixed.txt`、`run-bie-recheck.txt`、`run-regression.txt`、`run-regen-codeanalysis.txt`；`out/b325-*/editor.log`。
- B-324证据在`Saved/Retest/b324/RESULTS.md`及其中列出的CSV/artifact/驱动。临时probe/fixture已移除；插件clean fb289da7、csproj net10、Content UE.dll4C13/Game.dll059E、build-restore.log Succeeded58.18s、无本项目UnrealEditor进程。
