# 轮 B-322 F-DOM-031：冷启动 CodeAnalysis 覆盖根因修复与接口 UFunction 真实派发（2026-12-15）

> 🟢 **2026-12-24 最新提交对照（[README 的 2026-12-24 当前状态](../README.md)）**：本页的 CodeAnalysis I→U 名称规范化与接口 UFunction 修复已进入最终提交；页面上的冷启动探针、Blueprint VM 读数与候选补丁哈希均属当时历史验证，不是 `204c6b44` 的复验。最新提交为 `204c6b44b5f5c3a625fd98edd4fc715ba358c3b5`（`develop`＝`origin/develop`，parent `fb289da7`）；最新整体对账见 [README 的 2026-12-24 当前状态](../README.md)。

> ➕ **2026-12-15 B-323 后续（报告 [361](<361-轮B-323-F-DOM-031-真实BlueprintVM接口调用与注解语义矩阵（2026-12-15）.md>)）**：已程序化构造并编译真实 Blueprint 函数图，在 PIE 内经 **真实 Blueprint VM** 调用动态接口并返回42。注解矩阵：`[UFunction]` 蓝图编译拒绝；仅 `BlueprintCallable` 编译过但返回0；`BlueprintCallable + BlueprintImplementableEvent/BlueprintNativeEvent` 均返回42。B-323无需新生产修复，候选仍本报告 `7F328FA7…DDBF39`。

> **结论先行**：B-321 的“冷启动清链不可复现/撤回”**错误，现撤回该撤回**。B-322 定位到真实根因：编辑器异步 `CodeAnalysisGenerator` 用 C# `I...` 名称查找以 `U...` wrapper 名建立的 `DynamicInterfaceMap`，miss 后以空生成器重建同名接口 UClass，清掉接口 UFunction 并把父接口重置。已在 `FDynamicInterfaceGenerator::CodeAnalysisGenerator` 做名称规范化修复。
> **新候选**：`Saved/Retest/b322/a2-beta-v4-shapefix-codeanalysis-candidate.patch`（SHA256 `7F328FA7…DDBF39`，9 files，169+/40-，含 B320+B322；对 clean `fb289da7` apply-check=0）。
> **真实派发正证**：接口/实现均标 `[UFunction, BlueprintCallable, BlueprintImplementableEvent]` 后，实现类 `ShapeInterfaceMethod` UFunction flags `0x0c400c00`、native=execCallCSharp；PIE 内稀疏新建 actor 上 `ProcessEvent(InValue=41)` 返回 **42**（实现 `InValue+1`）。直接对接口 UClass 的 UFunction 调 ProcessEvent 仍返回 -777（接口 UFunction 自身未 Native），列为边界。

---

## 0. 结果摘要

| 项 | 结果 |
|---|---|
| B-321 冷启动边界 | ❌ B-321 撤回不成立；真实缺陷，已根因定位并修复 |
| 冷启动 I1（fixture源 + Dynamic.json含B319） | ✅ 修复后 `ifaceFuncsDirect=1`，ShapeInterfaceMethod 持久 |
| 冷启动 I2 | ✅ 修复后 `ifaceSuper=/Script/CoreUObject.TestB319BaseInterface` |
| 原生 ProcessEvent（实现类 UFunction） | ✅ 41→42，flags `0c400c00`，native=execCallCSharp |
| 直接 ProcessEvent（接口 UClass 的 UFunction） | ❌ flags `0c400800` 无 Native，仍返 -777；边界 |
| 普通 `[UFunction]` 接口/实现无事件修饰 | flags `00400000`，ProcessEvent 不派发（符合只作元数据的现状） |
| 纯候选全量回归（clean Dynamic.json） | ✅ 两次全绿：PIE#1/PIE#2 2108/0 同 SHA；首次带残留 fixture 清单的run有1非接口断言失败，见§4 |

---

## 1. 对 B-321 报告的更正（重要）

- B-320 报告/清单记录的冷启动现象是真的：接口 UFunction 在 post-engine-init Generator 后 funcs=1，到首个 Tick 时 Children=nullptr，GetClassFlags/CDO仍保持，非GC/非PurgeClass、FCSharpBind Remove日志0。
- B-321 为什么误判不可复现：B-321 清理时**删除了 B320Matrix fixture 源目录并重建原始 Game.dll**，随后 `Intermediate/CodeAnalysis/Dynamic.json` 被回收成仅含原有 `ITestDynamicInterface`，不含 B319 接口条目；仅把旧 mutant Game.dll 换入 Content 不会刷新该清单，因此异步 CodeAnalysis 不再扫到 B319 接口，清空不发生。B-321 报告359及 RESULTS 的撤回结论错误，已加更正指向本报告。
- B-322 重建 fixture 源并重新 `dotnet build` 后，Dynamic.json 再次含 `ITestB319ShapeInterface/ITestB319BaseInterface`，现象稳定复现：`b322-idle-clearingdiag`、`b322-idle-state`等均见 `after GeneratorInterface funcs=1` → `Tick n=1 funcs=0 children=0 same class`。

---

## 2. 根因与证据

### 2.1 调用链
1. `FEditorListener::OnPostEngineInit()`（`UnrealSharpEditor/Private/Listener/FEditorListener.cpp:201-207`）异步 `FCSharpCompiler::EnqueueTask(FCodeAnalysis::MakeCodeAnalysisTask({}, []{ FDynamicGenerator::CodeAnalysisGenerator(); }))`。
2. `FDynamicGenerator::CodeAnalysisGenerator()` → `FDynamicEnumGenerator/Struct/Interface/Class::CodeAnalysisGenerator()`。
3. 原 `FDynamicInterfaceGenerator::CodeAnalysisGenerator()`（File `UnrealCSharpCore/Private/Dynamic/FDynamicInterfaceGenerator.cpp`）：
```cpp
FDynamicGeneratorCore::CodeAnalysisGenerator(DYNAMIC_INTERFACE,
  [](const FString& InNameSpace, const FString& InName)
  {
    if (!DynamicInterfaceMap.Contains(InName))
      GeneratorInterface(FDynamicGeneratorCore::GetOuter(), InNameSpace, InName, UInterface::StaticClass());
  });
```
4. `Intermediate/CodeAnalysis/Dynamic.json` 的 `DynamicInterface` 是 C# 名称 `Script.CoreUObject.ITestB319ShapeInterface`；full generator `Generator(FClassReflection*)` 由 U wrapper 反射得到 `ClassName=UTestB319ShapeInterface`，`GeneratorInterface` 用此 U 名作为 `DynamicInterfaceMap.Add(InName, InClass)` 的 key。
5. 异步 CodeAnalysis 以 I 名查 map miss → `GeneratorInterface(Outer,...,ITestB319ShapeInterface,UInterface::StaticClass())` 对同名 canonical UClass 再走空 ProcessGenerator。`NewObject<UClass>(...,*InName.RightChop(1))` 复用/重置已存在 UClass；`BeginGenerator` 设定 default UInterface parent；无方法生成 → 先前接口 UFunction 的 Children 被清空、I2 的父接口也会被重置为 Interface。

### 2.2 运行证据
- `b322-idle-clearingdiag`（修前，fixture源+Dynamic.json含B319）：`[B322IF] create UFunction ShapeInterfaceMethod on TestB319ShapeInterface class=…`、`after GeneratorInterface funcs=1`；`[B322TICK] n=1 funcs=0 children=0000000000000000 class=same`；`[B322PROBE] hiddenFn=<原指针> rooted=0 flags=00400000 scriptNum=0`；`[B322WHO]`0条。
- `b322-idle-state`：before `flags=00404081 cdo=…`；after `flags=00404081 ctor=… cdo=same interfaces=0 within=Object super=Interface`；证明非 PurgeClass/GC（AddToRoot实验 rooted=1仍被清）。
- 同一二进制对照：`b322-idle-postdiag`（源目录无）通过 funcs1；`b322-idle-postdiag-src`（恢复源目录）Tick1 funcs0。结合动态清单实际触发条件成立。
- **修复后** `b322-final-idle`（clean production candidate+B322Probe，源目录与Dynamic.json含B319）：`ifaceFuncsDirect=1`、`hiddenFn=… children nonzero flags=0c400800`；`b322-final-idle-I2`：`ifaceSuper=/Script/CoreUObject.TestB319BaseInterface` 持久。

---

## 3. 修复（B-322 相对 B-320 candidate 的唯一生产改动）

`FDynamicInterfaceGenerator::CodeAnalysisGenerator` 在查 map/创建前规范化名称：
```cpp
const auto InterfaceName = InName.StartsWith(TEXT("I"))
    ? FString::Printf(TEXT("U%s"), *InName.RightChop(1)) : InName;
if (!DynamicInterfaceMap.Contains(InterfaceName))
    GeneratorInterface(FDynamicGeneratorCore::GetOuter(), InNameSpace, InterfaceName, UInterface::StaticClass());
```
- I-名清单 `ITest...` → U wrapper key `UTest...`，找到 full generator 已建接口即跳过；若 CodeAnalysis 先运行，它创建的占位也以同一 U key 记录，full Generator 后续会按已有 old class 正常替换为带方法/父接口的新类，避免名称不一致导致覆盖。
- 候选：`b322/a2-beta-v4-shapefix-codeanalysis-candidate.patch`，SHA256 `7F328FA7B0AD2C74FCFF70D76E203A3EB7021993FC9EA4303F46AED43BDDBF39`，9 files，169 insertions/40 deletions（FDynamicInterfaceGenerator.cpp相对B320再增加约11行）；clean基线apply-check=0。

---

## 4. 动态接口 UFunction 真实派发

### 4.1 实验设置
- fixture `b322/fixture-eventvariant/`（基于 I1）：`ITestB319ShapeInterface.ShapeInterfaceMethod(int)` 与 `ATestB319ShapeActor.ShapeInterfaceMethod(int)` 均改标 `[UFunction, BlueprintCallable, BlueprintImplementableEvent]`，实现返回 `InValue + 1`。
- `b322_dispatch_driver.py` 启动PIE、等测试CSV后调 `UnrealCSharp.B322Probe`；探针从 GEngine PIE world 取 world，`World->SpawnActor<AActor>(/Script/CoreUObject.TestB319ShapeActor)` 稀疏新建动态actor；按 `ParmsSize` 分配参数buffer、按属性offset填 `InValue=41`、return初始-777，`Actor->ProcessEvent(Fn,Buffer)` 后读取返回。
- 对照组：InterfaceFn（接口UClass自己的UFunction）、ClassFn（实现类 UFunction）、Control ShapeFunction（仅 `[UFunction,BlueprintCallable]`，无事件修饰）。

### 4.2 最终 clean production fix build（`b322-final-dispatch`，`out/b322-final-dispatch/editor.log`）
| 调用对象 | flags | native指针 | ProcessEvent return |
|---|---|---|---|
| **实现类 ShapeInterfaceMethod**（事件修饰） | **`0c400c00`**（含 FUNC_Native） | **`00007FFA7A5C8190`**（execCallCSharp，与默认不同） | **42 = 41+1 ✅ 真实派发** |
| 接口 UClass 的 ShapeInterfaceMethod | `0c400800`（无FUNC_Native） | `00007FFB78085B10` 默认 | -777 未变 ❌ |
| 控件 ShapeFunction（UFunction+BlueprintCallable only） | `04400000` | 默认 | -777 未变 |
- 接口UFunction仍正常存在 `ifaceFuncsDirect=1`，IRefl methods1，外形 signature: InValue int32、None return int32、parmsSize8/returnOffset4。
- 原始无事件修饰 I1（`b322-dispatch-fix1`）：InterfaceFn/ClassFn flags均 `00400000`，Interface/Class/Control ProcessEvent全 -777；说明普通 `[UFunction]` 仅生成元数据，不注册 native thunk。

### 4.3 语义与边界
- 通过 `[BlueprintImplementableEvent]`，实现类 UFunction 被 FCSharpBind 识别为 FUNC_BlueprintEvent 并 `RegisterCallCSharpNativeFunction` 设 Native/execCallCSharp；`UClass::FindFunctionByName` 会先查目标 class 的 FuncMap（Class.cpp:6901-6988），故动态接口方法的常规实现类 UFunction 路径可以经原生 ProcessEvent 真派发。
- **直接拿接口 UClass 的 UFunction 对实现对象 ProcessEvent 仍不派发**（返回-777）；接口 UFunction 自身还没有 native thunk/descriptor 路由到实现类。本轮不宣称接口对象本身可直接 ProcessEvent，也未做真实 Blueprint 图 VM 调用来验证；只证明实现类 UFunction 原生派发。

---

## 5. 全量回归
- 纯最终候选（probe/临时日志/事件fixture 全删）：`build-final-noprobe.log` Succeeded 52.16s。Content/Script/Game.dll 原版 `059E…0C7977`，UE.dll fixed `449F…B2CA5`。
- clean Dynamic.json（无B319）环境：`b322/run-regression3.txt`（13:40:23→13:42:21 exit0，crash0）：
  - PIE#1 `…13-40-54-909.csv` **2108/0** SHA `0E153AEA…6C34`
  - PIE#2 `…13-42-10-55.csv` **2108/0** 同SHA；错误模式0。
- `b322/run-regression2.txt` 同样两轮2108/0同SHA。
- **异常记录（不可隐藏）**：首次 `b322/run-regression.txt` 在残留 fixture 的 Dynamic.json 环境运行（文件13:38:27才被重新生成干净）：PIE#1 2108/0；PIE#2 **2108/1**，唯一失败 `BlueprintReflectionGetArrayProperty,false`（非接口断言）。清理后连续两次全量均绿且无该失败；我们未将首次失败归因最终候选逻辑，可能是残留 fixture类/动态清单导致的偶发测试状态，记录保留。

---

## 6. 仍存缺口 / 后续
1. 直接调用接口 UFunction（而不是实现类同名 UFunction）的 native派发尚未实现；若需要 `ProcessEvent(InterfaceFn...)`/接口 `Execute_` 直接可用，需给接口 UFunction 建立到实际 C# 实现的路由/descriptor。
2. 只做原生 ProcessEvent 路径，未编译真实 Blueprint 图在 VM 中调用接口方法。
3. 内存/ALC 仍未重测；B319进程级数据最近仍有效。
4. 首次回归的偶发 ArrayProperty 失败在清理环境后未重现；保留观察。

---

## 7. 归档/还原
- 产物：`b322/a2-beta-v4-shapefix-codeanalysis-candidate.patch`（SHA256 `7F328FA7…DDBF39`），`b322/RESULTS.md`、`B322Probe.cpp.artifact`、`fixture-eventvariant/`、`fixture-i1-original/`、`b322_idle_probe.py`、`b322_dispatch_driver.py`、各 run/build日志与 `out/b322-*/editor.log`。
- 清理：临时日志/探针/事件fixture全部移除；插件所有 tracked 源(含 Utils.cs)恢复 clean fb289da7；csproj net10；原 managed重建后 Content UE.dll `4C13DF0B…B36B0`、Game.dll `059E…0C7977`；UBT restore Succeeded41.15s；无本工程 editor进程。
- 更正已追加：报告359与b321/RESULTS.md顶部撤回声明作废，报告358/b320 RESULTS的B321撤回注要再更正，INDEX/README/F-DOM-031台账将加B-322结果。
