# 轮 B-316 F-DOM-031：A2-β 原生 UFunction 派发与真实元数据变更验证（2026-12-15）

> 🟢 **2026-12-24 最新提交对照（[README 的 2026-12-24 当前状态](../README.md)）**：本页的原生 UFunction 派发与真实元数据变更探针属于当时实验分支；最终提交保留了动态接口生成与绑定修复，但没有重跑本页探针，页面读数不是 `204c6b44` 的验证。最新提交为 `204c6b44b5f5c3a625fd98edd4fc715ba358c3b5`（`develop`＝`origin/develop`，parent `fb289da7`）；最新整体对账见 [README 的 2026-12-24 当前状态](../README.md)。

> **性质**：运行期验证轮（未提交插件代码；临时 β-v3 原型＋`B316Probe.cpp`在 `Saved/Retest/b316/`，实验后全部还原并重建干净基线）。
> **基线**：插件 `fb289da7` + β-v3 原型（旧类改名+新建动态接口 UClass + pre-broadcast 全量生成，不要求旧 UClass/旧 BP 兼容）；Windows / UE 5.6 Editor / CoreCLR / Debug。

---

## 0. 结论摘要

| 验证 | 改动/注入 | 旧 DLL PIE#1 | 换盘重载后 PIE#2 | 判读 |
|---|---|---|---|---|
| **原生 UFunction（BlueprintEvent/Override）** | C# `[Override] ATestCSharpFunctionActor.GetInt32ValueFunction()` 由 `return Int32Value;` 改为 `return Int32Value + 1000;`；手动新 Game.dll SHA `55C55F5F…19A87` | 原生 `ProcessEvent` 返回 **21**；PIE#1 CSV 2108/0 SHA `0E153…` | 同一原生 UFunction 经 `ProcessEvent` 返回 **1021**（21+1000）；CSV **1892 行 / 2 failed**（`CSharpGetInt32Function`、`CSharpSetInt32Function`），SHA `AA6AB4D5…B4D05`，其余 1890 通过；exit0、无新 crash | **原生 UFunction 派发现在确实执行重载后的新程序集 override**（FUNC_Native 路径） |
| **真实元数据变更（新增 UProperty/UFunction）** | 动态 `[UClass] ATestRawDynamicFunctionActor` 新增 `[UProperty] int BetaAddedProperty=424243` 与 `[UFunction] int BetaAddedFunction()=>424243`；新 Game.dll SHA `9208B178…40C54` | 旧 UClass：props **27**、funcs **73**，`hasBetaAddedProperty=0`、`hasBetaAddedFunction=0` | 新 canonical UClass 指针换新；props **28**、funcs **74**，`hasBetaAddedProperty=1`（新 FProperty* 命中）、`hasBetaAddedFunction=1`（新 UFunction* 命中）；接口新指针 `ifaceValid=1`。CSV 1892/0 同 SHA `AE8304…8AE6`，exit0、无新 crash | **真实新增成员被重新生成的 UClass 承接**（非仅 C# 直调） |

**三条判断**：
1. **原生派发已取得决定性正证**。`GetInt32ValueFunction` 是 C++ `BlueprintCallable, BlueprintImplementableEvent` + C# `[Override]`（不是 β-v3 之前探的那个普通动态类 `[UFunction]`）。B316Probe 打印 `FunctionFlags=0x5c020c00`（含 `FUNC_Native 0x400`、`FUNC_Event 0x800`、BlueprintCallable/BlueprintEvent/BlueprintPure/Const 等）、`ReturnValueOffset=0`、`ParmsSize=4`；`Actor->ProcessEvent(Function,&ReturnValue)` 旧 DLL=21、换盘重载后=1021。UFunction 指针/Actor 均为新 PIE 上下文，而 NativeFunc 地址为插件通用 thunk 不必变化。这就补上了 B-315 未证的原生路径（普通 `[UFunction]` 动态类方法不适用该路径）。
2. **真实元数据/形状变化被新 UClass 承接**：B-315 只换了同形方法体；本轮在动态类中新增一个 UPROPERTY 和一个 UFUNCTION 后重载，C++ `TFieldIterator`/`FindPropertyByName`/`FindFunctionByName` 在 canonical 新 UClass 上直接命中新成员（27→28、73→74），且新接口有效。说明 β-v3 不是「只重建空壳」，新反射的新成员进入了重新生成的 UClass。
3. **F-DOM-031 仍未到可提交收口**：按「不兼容旧 UClass」裁定，β-v3 已达成 GC 安全/无 Error/新 UClass/新接口/原生 override 新 IL/新增成员可见；但旧 BP 资产 216 条仍不兼容缺失（1892/0 不是全量 2108）；pre-broadcast 与编译 reload 的重复生成去重、`PendingAccessors` 清理、Mixin 注入 descriptor 直测、多轮/内存/其它后端仍未做。且新增成员仅验证了「存在于新 UClass」，未通过 UFunction ProcessEvent 调用新 `BetaAddedFunction`，也未验证改签名/删除/接口新方法。

---

## 1. 原生 UFunction 实验

### 1.1 选点与探针

- 选原生类 `ATestCSharpFunctionActor`（`Source/UnrealCSharpTest/Public/UnitTest/Reflection/TestCSharpFunctionActor.h:42-43` 声明 `UFUNCTION(BlueprintCallable, BlueprintImplementableEvent) int32 GetInt32ValueFunction() const;`）的 C# `[Override]` 实现（`Script/Game/UnrealCSharpTest/UnitTest/Reflection/CSharpFunction/TestCSharpFunctionActor.cs:71-75`）。该函数由 `FCSharpBind` 的 BlueprintEvent/Override 路径绑定：`RegisterCallCSharpNativeFunction` 对非 final 的 BlueprintEvent 调用 `SetNativeFunc(UCSharpFunction::execCallCSharp)` 并 `FunctionFlags |= FUNC_Native`（`FCSharpBind.cpp:305-345, 539-575`），正是 B-315 指出的原生可调用路径。
- 临时 `B316Probe.cpp`（未提交，结束后存 `B316Probe.cpp.artifact`）：注册 `UnrealCSharp.B316Probe`；`FindObject<UClass>(nullptr,"/Script/UnrealCSharpTest.TestCSharpFunctionActor")`、从 `GEngine->GetWorldContexts()` 找 `EWorldType::PIE` world、`UGameplayStatics::GetActorOfClass` 找 actor、`FindFunctionByName("GetInt32ValueFunction", EIncludeSuperFlag::ExcludeSuper)`；打印 flags/nativeFunc/offset/ParmsSize，并 `Actor->ProcessEvent(Function,&ReturnValue)`。同时打印动态类 props/funcs/新增成员是否命中。

### 1.2 读数（`out/b316-native-mutant/editor.log`）

- PIE#1（原 `Game.dll` `2DB2…`）：`[B316PROBE] nativeActor=… flags=5c020c00 nativeFunc=00007FFB854939D0 valueOffset=0 parmsSize=4 returnValue=21`。注意返回 21 是测试前序 setter 改过属性后的当前值，不是默认 12；公式 `Int32Value` 旧代码返回 21。
- `between1` 换盘：`swapped Game.dll before deactivate: want=55c55f5f50d38d15e6914f1f430f05bf5906afa91b23264ed8af30db15719a87 got=… match=True`。调用栈：PIE1 结束→换盘→`SetActive 0`→8s→`SetActive 1`（β-v3 pre-broadcast 生成了新 UClass）→45s→`obj gc` 存活→12s→PIE#2。
- PIE#2（mutant `55C55F5F…19A87`）：`nativeActor=000000414F2D0700 nativeFn=0000000193E96180 flags=5c020c00 nativeFunc=00007FFB854939D0 valueOffset=0 parmsSize=4 returnValue=1021`。返回值由 **21→1021**，恰为 `Int32Value + 1000`。同一 UFunction 的 nativeFunc 是插件通用 thunk，地址不变符合预期；行为随新程序集改变。
- CSV 影响（预期差分）：PIE#2 1892 行中 `CSharpGetInt32Function`、`CSharpSetInt32Function` 两条直接断言该 override 返回值的测试 false，其余 1890 通过；不是崩溃/空返回。原始摘要 `Saved/Retest/b316/run-native-mutant.txt`，CSV SHA `AA6AB4D5157DDCD48DD2B279844D19A4A198BE3ED6F076A98C69935022FB4D05`。
- 源代码改动经手动构建成功：`build-mutant-native.log` 10.30s、0 Warning/0 Error；启动前恢复源码/mtime 与 Content/Script/bin/publish 原制品，由 driver 在运行中换盘并核对 SHA。

---

## 2. 真实元数据变更实验

### 2.1 变更与构建

在 `Script/Game/UnrealCSharpTest/UnitTest/Dynamic/RawDynamicFunction/TestRawDynamicFunctionActor.cs`（`[UClass]`）中只新增：
```csharp
[UProperty]
public int BetaAddedProperty { get; set; } = 424243;

[UFunction]
public int BetaAddedFunction()
{
    return 424243;
}
```
不改任何既有成员名/类型/签名/特性/命名空间。手动 `dotnet build Script/Game/Game.csproj --nologo -c Debug --disable-build-servers` 成功：`build-mutant-metadata.log` 8.74s、0 Warning/0 Error；新 Game.dll SHA `9208B1786C5B4763BC96B3031BDB49A501836E8D4DF2A020AD413D0BF9B40C54`，存 `new/Game.metadata-mutant.dll`；启动前恢复原源文件与 Content/Script/bin/publish，运行中 `between1` 换盘并核对 want=got=`9208b178…40c54`。

### 2.2 读数（`out/b316-metadata-mutant/editor.log`）

| 探针字段 | PIE#1（旧 `Game.dll`） | PIE#2（metadata mutant 重载后） |
|---|---|---|
| canonical dynamic UClass* | `0000004122E06680` | `000000413322D700`（**新对象**） |
| dynamic interface UClass* / ifaceValid | `000000411FA89D80` / 1 | `000000413367DC00` / 1 |
| UClass 直接声明属性计数 `dynProps` | **27** | **28** |
| UClass 直接声明函数计数 `dynFuncs` | **73** | **74** |
| `FindPropertyByName("BetaAddedProperty")` | 0，ptr=0 | **1**，ptr=`000000416F8BE6A0` |
| `FindFunctionByName("BetaAddedFunction", ExcludeSuper)` | 0，ptr=0 | **1**，ptr=`000000416DC17580` |
| native override ProcessEvent returnValue（未改，对照） | 21 | 21 |

- CSV：PIE#1 `00-41-15-792` 2108/0 SHA `0E153…`；PIE#2 `00-42-30-769` **1892/0** SHA `AE8304344EAAB8B7BF8A1F41330B421D8C7DD7393D8253F5415E5D6697A78AE6`；exit0、新 crash dir0。新增成员未破坏余下 1892 条套件（仍缺旧 BP 资产 216，与原 β-v3 同）。
- 原始摘要 `Saved/Retest/b316/run-metadata-mutant.txt`；探测对象都是 UE 原生反射字段（`TFieldIterator`/`FindPropertyByName`/`FindFunctionByName`），不是 C# 反射或 C# 直调。
- 边界：只证明新 `FProperty`/`UFunction` 已存在于新 UClass；未通过 `ProcessEvent` 调 `BetaAddedFunction`，未改任何已有成员的签名/布局（改签名、删除、接口新方法另需验证）。

---

## 3. 与 B-315 及历史证据的衔接

- B-315 结论仍成立：普通动态类 `[UFunction] GetInt32ValueFunction` 的 `FunctionFlags=0x400000` 无 `FUNC_Native`，不是原生派发路径；B-313/β-v2 mutant 的 C# 直调证明仍仅限托管侧。350/351 顶部补正与 352 的口径保留。
- 本轮新增的是**另一条真正的原生 UFunction 路径**：原生类的 BlueprintEvent + C# `[Override]` 经 `FUNC_Native/execCallCSharp`，重载后 ProcessEvent 返回值按 mutant 变化，原生派发已证。不要把此结论误扩大到所有动态类普通 `[UFunction]`。
- B-315 β-v3 新 UClass/UInterface 指针换新与 warning/error 0 仍成立；本轮进一步证明新 UClass 承接新增成员、原生 override 新 IL。

---

## 4. 当前剩余与下一步

| 项 | 状态 |
|---|---|
| β-v3 pre-broadcast 重生成；旧动态接口改名、新建接口 UClass；GC 存活；无 Error/Warning | ✅ B-315 |
| 原生 BlueprintEvent/Override UFunction ProcessEvent 执行新程序集 | ✅ 本轮 B-316（return 21→1021） |
| 动态 UClass 新增 UPROPERTY/UFUNCTION 被重新生成的 canonical UClass 承接 | ✅ 本轮（27→28 / 73→74，Find 命中） |
| 旧 BP 资产驱动 216 条套件 | ❌ 仍缺（1892/0）；按不兼容旧 UClass 裁定为预期代价 |
| 真实接口形状变化（新增方法/改父链）、改已有成员签名/删除 | ❌ 未测；β-v3 设计从新反射新建接口/类，应作为下一轮负向/正向用例 |
| 原生动态类普通 `[UFunction]` 是否应可被蓝图/ProcessEvent 调用 | ❌ 未证/可能本来不走该路径；本轮确认该 flags 无 FUNC_Native，若需求包含请单独设计绑定，不计入已通过 |
| 去重/瞬态清理 | ⚠️ pre-broadcast 与编译 reload 可能重复生成；`PendingAccessors`/依赖图瞬态清理 B-313 已设计但未合入 β 原型；`FScriptDomainScope` 失败需 fail-closed |
| Mixin 注入 descriptor / 旧 BP 失效以外的回归 / 多轮 / 内存 / 其它后端 / 打包 | ❌ 未做（β 原型仅 1 次重载/1 次 GC；与 A2-α v1/v2 的四轮不同） |

**建议下一项 B-317**（按优先）：① 将 β-v3 从原型推向可提交候选：合并 B-313 的瞬态清理 `PendingAccessors.Empty()`/依赖图 reset、处理 pre-broadcast 与 `FCSharpRunnable` 编译 reload 的一次生成去重及初始化失败保护；② 补真实接口形状变化/已有成员改签名的正负用例；③ 直测 Mixin `FCSharpMixinFunctionRegistry::FindDescriptor=1` 并经 `exec` 调用；④ β 路线 ≥3 轮重载/强制 GC 与退出回归。若只需先验证更多成员类型，可先加测原生 ProcessEvent 调新增 `BetaAddedFunction`（普通动态 `[UFunction]` 当前 flags 无 FUNC_Native，需另选可绑定路径）。

---

## 5. 证据与还原

- 本报告 353；新增证据 `Saved/Retest/b316/{RESULTS.md,new/Game.native-mutant.dll,new/Game.metadata-mutant.dll,B316Probe.cpp.artifact,b316_native_probe_driver.py,b316_meta_probe_driver.py,build-mutant-native.log,build-mutant-metadata.log,build-beta-v3-b316probe.log,run-native-mutant.txt,run-metadata-mutant.txt}` 与 `Saved/Retest/out/b316-{native-mutant,metadata-mutant}/`。
- 已恢复：两个 C# 源（override 文件 `64D4…C9682`、动态类 `AB52…7419`）原字节/mtime、Content/Script 原 `Game.dll` `2DB2…` / `UE.dll` `4C13…`、bin/publish 原 Game.dll；已移除插件 `B316Probe.cpp` 并回退 β-v3 三文件；`build-restore.log` 重建 clean 基线；csproj 还原 net10；插件 `git status` clean；无本项目 UnrealEditor 进程。

---

## 6. 未取得 / 边界

- 只验证原生 BlueprintEvent/Override 的原生 ProcessEvent 路径；不扩大到普通动态 `[UFunction]`。
- 只新增成员（UProperty/UFunction），未改签名/删除/改类型；`BetaAddedFunction` 只验证 UClass 上有该 UFunction，未原生调用；`BetaAddedProperty` 只验证 FProperty 存在，未读写其默认值/序列化。
- 旧 BP 216 缺失依旧；β-v3 无多轮/内存/其它后端数据。Mixin 注入 descriptor 仍未直测。

---

## 7. 版本记录

| 日期 | 变更 |
|---|---|
| 2026-12-15 | 新建：B-316；原生 override mutant ProcessEvent 21→1021 证原生 UFunction 派发；metadata mutant 新 UClass props27→28/funcs73→74 且新成员 Find 命中；β-v3 稳定；记录剩余。 |
