# 轮 B-296 F-MIX-009 取证轮：注入 UFunction 的 descriptor 在反射注册表销毁后悬垂（2026-12-11）

> **性质**：判据轮（**0 行交付代码**；临时探针在取证后已**移除并复验**）。对象 = **F-MIX-009**（P1）：C# 域 Deactivate/Activate 后注入 UFunction 的 descriptor 仍持已释放 `FMethodReflection*`，且重注册被 `FindDescriptor` 短路。
> **装置**：UE 5.6 Editor＋Python driver（`Saved/Retest/b296_driver.py`）＋临时 C++ console 探针（`UnrealCSharp.B296Probe.Scan/DestroyReflection/Churn/Peek/Invoke`，落在 `UnrealCSharp` 模块 `#if WITH_EDITOR` 内，取证后删除）＋ PIE 内单轮会话；驱动脚本 `Saved/Retest/run-b296-probe.ps1`。
> **一句话**：**机制实证成立** —— ① 注入路径实活：**14 个注入 UFunction / 14 个 descriptor**；② 执行 `FReflectionRegistry::Deinitialize()`（即 `FCoreCLRDomain::Deinitialize` 内的同一调用）后 registry `initialized=0` 但 **descriptors 仍为 14**、方法指针不变（`staleDescriptor=12/14`）；③ 释放后的 `FMethodReflection` 内存被同尺寸堆风车覆写为 `0xCD`（PEEK 24 字节全 `CD`）⇒ **悬垂指针指向已释放且被覆写的内存**；④ 对该注入函数执行 `ProcessEvent`／直接 `CallCSharp`，均**到达** `FManagedFunctionDescriptor::Invoke` 的 `InMethod->Runtime_Invoke`（悬垂解引用），本次在毒化内存下**未崩溃**、为无效句柄静默 no-op（UB）。
> **连带环境事实**：`UnrealCSharp.Editor.SetActive 0→1` 的**二次初始化在 CoreCLR 下失败**（hostfxr `0x80008081`，`Initialization request is expected to be non-null for requests other than the first one`），随后 PIE#2 启动约 60 s 后 **Background Worker #10 崩溃**（fatal）⇒ 完整域重载在本机配置**不可用**（与既有 `F-REG2-007` 关联）。
> **定级建议**：**F-MIX-009 维持成立，严重度建议由 P1 下调为 P2**（UAF 读已实证；崩溃未复现；当前 CoreCLR 重载路径本身不可用；Mono/LeanCLR 或重载修复后恢复 P1 潜力）—— **待维护者裁定**。

---

## 0. 结论摘要

### 0.1 数字

| 指标 | 值 |
|---|---|
| 基线注入面 | **14 个注入 UFunction / 14 个 descriptor**；`registerCalls=2 / shortCircuit=0`；`coreActive=1 / runtimeAvailable=1 / reflectionInitialized=1` |
| 反射销毁后 | `reflectionInitialized=0`，registry 仍 `descriptors=14`；`[COMPARE] matched=14 missing=0 descriptorRebuilt=0 staleDescriptor=12 liveMethodChanged=12` |
| 悬垂内存 | `sizeof(FMethodReflection)=224`；风车 16 384 blocks / 3 801 088 B 填 `0xCD`；PEEK 24 B = `CDCD…CD` |
| 调用取证 | `ProcessEvent` 与直接 `CallCSharp` 均返回；**无崩溃**（editor exit 0、crash dirs 0）；路径到达 `InMethod->Runtime_Invoke` |
| 域重载装置（v1） | `SetActive 0` 正常；`SetActive 1` → hostfxr `0x80008081`；PIE#2 启动 **~60 s 后 Background Worker #10 崩溃**（fatal） |
| 探针清理 | 临时文件删除、临时改动 `git checkout` 还原 ⇒ 插件 `git status --porcelain=0`；重编 **Succeeded**；套件 **2,108 / 0**、CSV SHA `0E153AEA…6C34`（= 基线） |

### 0.2 五条判断

1. **缺陷机制成立**：`FCSharpMixinFunctionRegistry` 在反射注册表销毁时不清理 descriptor（无 `OnUnrealCSharpModuleInActive`），且重注册被 `FindDescriptor` 短路 ⇒ 这 14 个 descriptor 及其方法指针跨销毁存活。
2. **悬垂已到内存级**：被删的 `FMethodReflection` 块（224 B）确实回到分配器并被后续同尺寸分配复用/覆写（PEEK `0xCD`）⇒ descriptor 里保存的指针指向**已释放内存**，不是「泄漏但有效」。
3. **解引用路径到达但未崩溃**：`exec → FCSharpMixinDescriptor::CallCSharp → FManagedFunctionDescriptor::Invoke` 中 `InMethod->Runtime_Invoke(...)`（`FManagedFunctionDescriptor.cpp:70`）在悬垂对象上执行；本次对象数据为 0xCD（`ManagedMethod` 句柄变成垃圾值），CoreCLR 侧收到无效句柄后静默返回 ⇒ 结果是 **UB + 静默功能失效**，而非确定性崩溃（崩溃取决于分配器复用形态/后端）。
4. **域重载触发面收窄**：在当前 CoreCLR 配置下，真实 `SetActive 0→1` **不能完成二次初始化**（hostfxr 错误 + PIE#2 后台崩溃）⇒「成功重载后再调用旧注入函数」这一触发链在本机**不可达**；F-MIX-009 的可达形态是「反射销毁发生但注册表未清理」（例如仅 Deactivate、域重载失败的中间态、或 Mono/LeanCLR 成功重载后）。
5. **关联结论**：域二次初始化失败本身是比 F-MIX-009 更前置的问题（`F-REG2-007`「Initialize 无幂等守卫/二次初始化」已有登记），本轮把它从静态推断提升为**实机 fatal 级证据**（`hostfxr 0x80008081 → Background Worker 崩溃`）；同时 **F-MIX-003（刷新监听器整域 Deactivate/Activate）现状 = 该路径实际不可用**，应升级评估。
---

## 1. 对象与探针设计

### 1.1 被证机制（代码事实，详见 [331](../08-专项审计/331-轮B-295-Mixin专项审计（2026-12-11）.md) §4.1）

| 环节 | 位置 |
|---|---|
| 注入注册（仅 EndGenerator/EndDynamicGenerator/ModuleActive/ModuleShutdown，**无 InActive**） | `FCSharpMixinFunctionRegistry.cpp:21-34` |
| 重注册短路 | `FCSharpMixinFunctionRegistry.cpp:236-239` |
| descriptor 持 `const FMethodReflection* Method` | `FCSharpMixinDescriptor.h` 私有字段 |
| 反射销毁时 `delete Method` | `FClassReflection.cpp:500-525`（`Deinitialize`） |
| 域销毁调用点 | `FCoreCLRDomain.cpp:255`（`FReflectionRegistry::Get().Deinitialize()`） |
| 悬垂解引用 | `FCSharpMixinDescriptor::CallCSharp` → `FManagedFunctionDescriptor::Invoke`：`FManagedFunctionDescriptor.cpp:70` 的 `InMethod->Runtime_Invoke(...)` |

### 1.2 探针与驱动

- 临时探针（**已删除**）注册 4 个 console command：`Scan <before|after>`（枚举全 `UClass` 中 native func == `FCSharpMixinFunctionRegistry::exec` 的 UFunction，打印 class/fn/function/descriptor/descriptorMethod/liveMethod/hash 与 summary）、`DestroyReflection`（调 `FReflectionRegistry::Get().Deinitialize()`）、`Churn`（按 `sizeof(FMethodReflection)` 的堆风车）、`Peek`（打印悬垂指针前 24 字节）、`Invoke`（选 `MixinPureValue`，在 PIE 世界找/生成 `TestCSharpFunctionActor`，先 `ProcessEvent` 再直接 `CallCSharp`）。
- Driver 分阶段 ticker：启动 10 s → 开始 PIE → 等套件 CSV（≈13 s）→ 4 s 后 `Scan before` → 3 s → `DestroyReflection` → 3 s → `Scan after` → 3 s → `Churn` → 3 s → `Peek` → 2 s → `Invoke` → 等 DONE（或 25 s）→ `quit_editor`。PIE 全程保持运行（世界内有 `TestCSharpFunctionActor_0` 可用）。
- 结果文件 `Saved/Retest/b296/probe-result.txt`（每行 flush；崩溃时保留崩溃前最后一行）、`Saved/Retest/b296/driver.log`、`Saved/Retest/out/b296-v2|v3/editor.log`。

---

## 2. 读数

### 2.1 基线（`Scan before`）

- `[before] summary injected=14 descriptors=14 shortCircuit=0 registerCalls=2 coreActive=1 runtimeAvailable=1 reflectionInitialized=1 voidClass=00000001C7264880`
- 逐个条目（节选）：`MixinPureValue descriptorMethod=…CAD64A60 liveMethod=…CAD64A60 match=YES`；共 **12 个函数成员 match=YES**；另 2 个属性访问器（`get_MixinPropertyValue`/`get_MixinReadOnlyValue`）`liveMethod=0`（`FindFunction` 按名解析不到访问器名，属探针口径限制、非缺陷）。

### 2.2 反射销毁后（`DestroyReflection` → `Scan after`）

```
[B296PROBE] [DESTROY] before initialized=1 voidClass=00000001C7264880
[B296PROBE] [DESTROY] after initialized=0 voidClass=00000001C7264880
[B296PROBE] [after] summary injected=14 descriptors=14 shortCircuit=0 registerCalls=2 coreActive=1 runtimeAvailable=1 reflectionInitialized=0
[B296PROBE] [COMPARE] summary matched=14 missing=0 descriptorRebuilt=0 staleDescriptor=12 liveMethodChanged=12
```

- **descriptorRebuilt=0**：14 个 descriptor 全部原样存活（含其 `Method` 指针）——注入注册表**没有**在反射销毁时清理（对比 `FCSharpMixinDescriptorRegistry` 的 InActive 清理）。
- **liveMethodChanged=12**：销毁前后 `FindFunction` 解析到的 `FMethodReflection*` 全部变化/消失（registry `initialized=0`），而 descriptor 仍指向旧指针。
### 2.3 悬垂内存被覆写（`Churn` → `Peek`）

```
[B296PROBE] [CHURN] methodSize=224 allocated=16384 bytes=3801088 (held; freed blocks filled 0xCD)
[B296PROBE] [PEEK] fn=MixinPureValue descriptorMethod=00000001C9C41340 bytes=CDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCD
```

- `sizeof(FMethodReflection)=224`；风车按 224/240/256/208 四个尺寸各 4096 个持有、填 `0xCD`。
- PEEK 直接读出 **24 字节全 0xCD** ⇒ descriptor 的 `Method` 指针指向的块**已被释放并被覆写**（不是「泄漏但内容仍有效」）。这是 F-MIX-009「悬垂指针」的**内存级实证**。

### 2.4 调用取证（`Invoke`）

```
[B296PROBE] [INVOKE] target class=/Script/UnrealCSharpTest.TestCSharpFunctionActor fn=MixinPureValue func=… descriptor=… descriptorMethod=00000001C9C41340 liveMethod=0000000000000000
[B296PROBE] [INVOKE] world=TestMap actor=/Game/FirstPerson/Maps/UEDPIE_0_TestMap.TestMap:PersistentLevel.TestCSharpFunctionActor_0
[B296PROBE] [INVOKE] BEFORE_PROCESS_EVENT pos=1 parmsSize=4
[B296PROBE] [INVOKE] AFTER_PROCESS_EVENT pos=2
[B296PROBE] [INVOKE] BEFORE_DIRECT_CALLCSHARP pos=3
[B296PROBE] [INVOKE] AFTER_DIRECT_CALLCSHARP pos=4
```

- 两条调用路径（引擎 `ProcessEvent` 与直接 `Descriptor->CallCSharp`）都**返回了**，editor exit code **0**、新增 crash dirs **0**、无 ensure/assert 行。
- 但代码路径已**穿过** `FManagedFunctionDescriptor::Invoke` 的 `if (InMethod != nullptr)` 块（`InMethod` 为非空悬垂指针），在 `:70` 执行 `InMethod->Runtime_Invoke` —— **对已释放对象的方法调用**。本次对象内容为 0xCD，`ManagedMethod` 句柄为垃圾值；CoreCLR 侧对无效方法句柄返回无效值，`Invoke` 的返回值检查（`:70-71`）随后跳过写回 ⇒ **UB + 静默 no-op**。
- 结论：该缺陷的**确定性表现**不是崩溃，而是「悬垂读 + 静默失效」；是否升级为 AV 取决于分配器是否把该块返还/复用为不可读页、以及后端对垃圾句柄的处理。
---

## 3. 连带环境事实：CoreCLR 域「二次初始化」失败（v1 装置）

> v1 装置用既有两阶段域重建路径：PIE#1（套件 CSV 落盘）→ 结束 PIE → `UnrealCSharp.Editor.SetActive 0` → 8 s → `SetActive 1` → PIE#2。结果（editor log 行号取自 `Saved/Retest/out/b296/editor.log`）：

| 时刻（driver） | 事件 |
|---|---|
| T+22.63 s | `SetActive 0`（Deactivate）正常 |
| T+30.79 s | `SetActive 1`（Activate） |
| T+30.79 s | `LogUnrealCSharp: Error: Initialization request is expected to be non-null for requests other than the first one` |
| T+30.80 s | `LogUnrealCSharp: Error: Failed to initialize context for config: …/CoreCLR.runtimeconfig.json. Error code: 0x80008081` |
| T+41.00 s | PIE#2 开始（`editor_request_begin_play`） |
| T+41.00–124 s | 无 driver 进度；PIE#2 约 60 s 后 `LogWindows: Could not start crash report client` + **Background Worker #10 crashed** + `Fatal error!`（editor log :1302/:1349 起） |

- 判定：**CoreCLR 在本机配置下不支持（或插件未正确实现）「Deactivate → Activate」的域二次初始化**：第二次 `hostfxr_initialize_for_runtime_config` 参数不合法（`0x80008081`），随后 PIE#2 的后台编译/后台任务在上崩溃。
- 与既有台账的关系：`F-REG2-007`（P3，已登记「`FDomain/FCSharpEnvironment::Initialize` 没有幂等守卫，重复初始化会整片泄漏并二次初始化脚本域」）——本轮把它从静态推断升级为**实机致命级证据**；同时 **F-MIX-003**（刷新监听器整域 Deactivate/Activate）的现状应视为「该路径实际不可用」，建议升级评估（见 §5 台账影响）。
- 影响 F-MIX-009 的解读：**「成功重载 → 调旧注入函数」在本机不可达**；但「反射销毁已发生而注册表未清理」这一中间态是可构造且已实测的（§2）。在 Mono/LeanCLR 或域重载修复后，该中间态会出现在重载流程内。

---

## 4. 结论与定级建议

| 项 | 结论 |
|---|---|
| 缺陷存在性 | **成立**（descriptor 不清理 + 短路 + 悬垂指针 + 解引用路径），非误报 |
| UAF 性质 | **读已释放内存**已实证（PEEK `0xCD`）；本次调用为 **静默 no-op**，未崩溃 |
| 触发条件 | 反射注册表销毁（域 Deactivate/重载中间态、后端重载）且之后 BP/代码调用旧注入 UFunction；当前 CoreCLR 下完整重载本身失败 ⇒ 触发面收窄 |
| **建议定级** | **P1 → P2（待维护者裁定）**。理由：机制确凿但无崩溃实测、触发链在当前配置不可达；若修复域重载或 Mono/LeanCLR 场景成立，则回到 P1 |
| 修法不变 | 与 331 §4.1 相同：挂 `OnUnrealCSharpModuleInActive` / `OnPreExit` 清理 descriptor + 代际重建；同时处置 F-MIX-003/域重载问题 |

---

## 5. 台账影响

| 项 | 变更 |
|---|---|
| `F-MIX-009`（01 表） | **追加 B-296 实机证据**（14 注入 / descriptor 不清理 / stale=12 / 0xCD 悬垂 / 调用路径到达 `InMethod->Runtime_Invoke` / 未崩溃）+ **建议级别 P1→P2（待裁定）** |
| `F-MIX-003`（01 表） | **追加 B-296 装置证据**：`SetActive 0→1` 二次初始化失败（`0x80008081`）+ PIE#2 Background Worker 崩溃；该「整域重载」路径现状 = 不可用，建议升级评估 |
| 01 增量 | 新增「轮 B-296」增量块（本页链接 + 上述两条更新） |
| 05 已完成 | 无（本轮 0 行交付代码、无修复） |
| 报告 | 新增 [`08-…/332`](332-轮B-296-F-MIX-009取证（2026-12-11）.md)（本页） |
| 计数 | 01 行数不变（390）；F-MIX-009 级别文字改为「P1（建议 P2，待裁定）」，**未改 P 级计数**（避免未裁定先改账） |

---

## 6. 未取得 / 边界

1. **未在 Mono/LeanCLR 上复现**（本机配置 CoreCLR）——该两后端下域重载是否可用未验证。
2. **未用真实 BP 图/资产调用**旧注入函数（仅 C++ `ProcessEvent`/`CallCSharp` 等价路径）；BP 资产路径的差异未验证。
3. **未复现崩溃**：本次 0xCD 毒化下为静默 no-op；不同分配器复用形态/后端下的崩溃潜力未取得。
4. **域重载修复路径未研究**：`0x80008081` 的根因（`hostfxr_initialize_for_runtime_config` 二次调用参数为何非法）未逐行定位——建议独立一轮（关联 `F-REG2-007`）。
5. v1 装置在 fatal 后被人工终止：崩溃现场只有 log 与「Background Worker #10」报告，**无完整调用栈**。
6. 探针的 `FindFunction` 解析属性访问器失败（`liveMethod=0`）属探针口径限制；不影响函数成员 12/14 的对比结论。

---

## 7. 复用价值

- ① **临时 console 探针 + Python 分阶段 driver + PIE 常驻** 的取证装置可复用（探针注册用 `IConsoleManager::RegisterConsoleCommand`；UE 5.6 无 `FAutoConsoleCommandWithArgs`，别照抄旧例）—— 本轮 3 个构建失败点在 `Saved/Retest/b296/build-editor-probe*.log` 留档。
- ② **同尺寸堆风车 + PEEK** 是把「悬垂指针」从「静态怀疑」推到「内存级实证」的最小手段（成本 1 次构建 + 1 次 30 s 运行）。
- ③ **两阶段 `SetActive` 装置在 CoreCLR 上不可用**（`0x80008081`）—— 后续任何"域重载"判据必须先核该前置，否则会把环境错误当被测缺陷。
- ④ 探针清理后必须**重编 + 套件复验**（本轮 2 108/0 同 SHA）才能交付「0 行代码」结论。

---

## 落盘说明（Lead 补记，2026-12-11）

- 本页从 `Saved/Retest/b296/report-332-seg1.md` 原样汇编落盘；报告号沿用 332（B-296）。
- 本页对 F-MIX-009 的建议级别为「P1→P2 待裁定」；后续独立核验（`Saved/Retest/b294/faceA-runtime-verify.md`）判定 **P1 保留、可达性中等**（新 K2 节点路径不经过，旧式 BP/C++ 引用注入函数时触发），定级待维护者裁定。
- 台账登记在本次回收的后续步骤完成。
