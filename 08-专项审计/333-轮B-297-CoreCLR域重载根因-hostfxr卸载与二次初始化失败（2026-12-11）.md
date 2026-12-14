# 轮 B-297 CoreCLR 域重载失败根因：`ReleaseHostFxr` 卸载 hostfxr 后二次初始化 HostInvalidState（2026-12-11）

> **性质**：根因分析轮（**0 行交付代码**）。对象 = B-296 v1 观察到的 `UnrealCSharp.Editor.SetActive 0→1` 失败（hostfxr `0x80008081` ＋ PIE#2 后台崩溃）。
> **装置**：① 插件代码逐行对照（`FCoreCLRDomain.cpp` / `FCSharpEnvironment.cpp`）；② **隔离复现程序**（纯 C++、无 UE：`Saved/Retest/b297/b297-hostfxr-repro.cpp`，用插件同目录同参数直接调 hostfxr）；③ B-296 v1 的 UE 内日志。
> **一句话**：**根因已隔离复现** —— `FCoreCLRDomain::Deinitialize()`（`:150-176`）→ `ReleaseHostFxr()`（`:329-350`）在 `hostfxr_close` 之后把 **hostfxr DLL 也 `FreeDllHandle`**；而 CoreCLR/hostpolicy 已进程常驻（dotnet/runtime：`fx_muxer.cpp:182`「we do not unload coreclr」），重载 hostfxr 后的再初始化命中 hostpolicy「非首次请求」路径 ⇒ `HostInvalidState 0x80008081`（消息 `Initialization request is expected to be non-null for requests other than the first one`）。**隔离程序用插件同一参数重放该序列，返回码与两条错误消息与 UE 内逐字一致**；而「保留 hostfxr 加载、只 close handle、再 init」返回 `0x00000001`（`Success_HostAlreadyInitialized`）＋可用 delegate ⇒ **修法方向已被实验验证**。
> **第二缺陷**：插件把「已初始化」成功码写成 `0x00000008`（`FCoreCLRDomain.cpp:104`），而 hostfxr 当前语义是 `0x00000001`（`Success_HostAlreadyInitialized`）/ `0x00000002`（`Success_DifferentRuntimeProperties`）⇒ 即便 hostfxr 不被卸载，兼容重初始化仍会被判失败。
> **台账**：新增 **F-DOM-029（P2）** 与 **F-DOM-030（P3）**；`F-REG2-007` / `F-MIX-003` 追加本轮证据。

---

## 0. 结论摘要

### 0.1 数字

| 指标 | 值 |
|---|---|
| 隔离复现场景 | 5 个（0 基线 / 1 插件原序列 / 2 同实例二 init / 3 close 后同实例二 init / 4 reload＋null 参数） |
| 关键复现 | **场景 1 = 场景 4 均 `rc=0x80008081`**，且 hostfxr 错误文本与 UE 日志**逐字相同** |
| 可用二 init | **场景 2 = 场景 3 均 `rc=0x00000001`**（`Success_HostAlreadyInitialized`）＋ `get_delegate rc=0`（delegate 指针与第一次相同） |
| 复现程序产物 | `Saved/Retest/b297/{b297-hostfxr-repro.cpp,b297-hostfxr-repro.exe,scenario-output.txt}` |
| 插件代码面 | 0 行改动（本轮只读＋隔离实验；插件工作树保持 `git status=0`） |

### 0.2 五条判断

1. **根因唯一**：失败不是「参数问题」（场景 4 用 null 参数与场景 1 结果一致，说明 hostfxr 在 reload 后无论如何都拒绝），也不是「hostfxr_close 本身」（场景 2/3 可证明 close 后同实例二 init 是支持的）；唯一变量是 **`FreeLibrary(hostfxr)` + 重新 LoadLibrary**。
2. **hostfxr 不是可卸载组件**：CoreCLR/hostpolicy 一旦加载即进程常驻；hostfxr DLL 卸载再重载后，新 hostfxr 与已存在的 hostpolicy 进入「非首次初始化请求」互操作路径，而该请求在 hostfxr 侧为 null ⇒ `HostInvalidState`。库内 [[F-DOM-002]](../02-UnrealCSharpCore核心/04-脚本域抽象与三大后端.md) 早已给出 dotnet/runtime 源码依据（`fx_muxer.cpp:182`、`hostpolicy.cpp:820-838`、`host_context.cpp:142-145`），并建议「不要清 `HostFxrDllHandle`/delegate」；本轮把它从「一致性建议」升级为**可复现的域重载阻断**。
3. **修法已被实验验证**：保持 hostfxr 常驻（不 FreeLibrary；handle 可 close），第二次 `initialize_for_runtime_config` 返回 `0x1` 且 `get_runtime_delegate` 成功 ⇒ 域重载可继续。
4. **第二缺陷独立成立**：`HostAlreadyInitializedErrorCode = 0x00000008` 不是当前 hostfxr 的成功码；沿用会拒掉合法的 `0x1/0x2` 返回。
5. **影响链**：`Deactivate/Activate`（F-MIX-003 的刷新监听器路径、编辑器 C# 重编译刷新）→ 第二次 `Initialize` 在 hostfxr 处早退（`bIsInitialized/bIsInitializeCompleted` 均 false）→ 域未加载 → PIE#2 后台任务崩溃（B-296 v1 的 fatal 即此后果）。**这是比 F-MIX-009 更前置的功能级缺陷。**

---

## 1. 现象（B-296 v1，UE 内）

| 时刻（driver） | 日志 |
|---|---|
| T+22.63 s | `UnrealCSharp.Editor.SetActive 0`（Deactivate）正常 |
| T+30.79 s | `SetActive 1`（Activate） |
| T+30.79 s | `LogUnrealCSharp: Error: Initialization request is expected to be non-null for requests other than the first one` |
| T+30.80 s | `LogUnrealCSharp: Error: Failed to initialize context for config: …/CoreCLR.runtimeconfig.json. Error code: 0x80008081` |
| T+41.00 s | PIE#2 开始；约 60 s 后 `Background Worker #10 crashed` + `Fatal error!` |

（完整日志：`Saved/Retest/out/b296/editor.log`，行 1302/1349 起。）

---

## 2. 代码路径（HEAD `cee9fbbb`）

| 步 | 代码事实 |
|---|---|
| ① Deactivate | `FUnrealCSharpCoreModule::Deactivate()` → 广播 InActive → `FCSharpEnvironment::Deinitialize()` → `delete Domain` |
| ② Domain 释放 | `FCoreCLRDomain::Deinitialize()`（`:150-176`）：`UnloadAssembly()`，随后**无条件** `ReleaseHostFxr()`（`:169`） |
| ③ 释放 hostfxr | `ReleaseHostFxr()`（`:329-350`）：`hostfxr_close(HostFxrHandle)` → `HostFxrHandle=nullptr` → **`FPlatformProcess::FreeDllHandle(HostFxrDllHandle)`** → `HostFxrDllHandle=nullptr` → `LoadAssemblyAndGetFunctionPointerFn=nullptr` |
| ④ Activate | 新建 `FDomain` → `FCoreCLRDomain::Initialize()`：`HostFxrDllHandle==nullptr` ⇒ 重新 `GetDllHandle` → `hostfxr_initialize_for_runtime_config`（`:99-102`，带 `host_path=引擎可执行文件`、`dotnet_root=插件 Binaries/Win64`） |
| ⑤ 二次 init | 失败 `0x80008081`；插件只接受 `0` 与 `0x00000008`（`:104-110`）⇒ 走 `ReleaseHostFxr()` 早退，`bIsInitialized`/`bIsInitializeCompleted` 保持 false |

> `FCSharpEnvironment` 侧：`Domain=nullptr` 后环境对象仍存在；`IsRuntimeAvailable` 依赖 `IsScriptDomainInitialized`，故第二次 Activate 后为 false（B-296 记录）。
---

## 3. 隔离复现（无 UE 的纯 C++ 实验）

### 3.1 装置

- 源程序：`Saved/Retest/b297/b297-hostfxr-repro.cpp`（约 200 行；`LoadLibraryW` + hostfxr 导出函数直调，include 插件 vendored `hostfxr.h`）。
- 参数与插件**完全一致**：`runtimeconfig = <插件>/Binaries/Win64/CoreCLR.runtimeconfig.json`、`dotnet_root = <插件>/Binaries/Win64`、`host_path = D:\file\UnrealEngine\5.6\Engine\Binaries\Win64\UnrealEditor.exe`（= 插件 `FCoreCLRFunctionLibrary::GetHostPath()` 的 `FPlatformProcess::ExecutablePath()`）。
- 编译：`cl /std:c++17 /EHsc /O2 /I<plugin>/Source/ThirdParty/CoreCLR/src/corehost b297-hostfxr-repro.cpp`；5 个场景各自独立进程运行（避免跨场景运行时状态污染）。
- 读数落盘：`Saved/Retest/b297/scenario-output.txt`（本轮全部输出原文）。

### 3.2 场景与读数

| 场景 | 序列 | init rc | get_delegate rc | 备注 |
|---|---|---|---|---|
| 0 | 仅首次初始化 | **0x00000000** | 0x00000000（fn 非空） | 基线：runtime 解析 + 载入成功 |
| **1** | init → close → **FreeLibrary(hostfxr)** → LoadLibrary → init | **0x80008081** | 未执行 | **与 UE 内失败逐字一致**（两条 hostfxr 文本 + 错误码） |
| 2 | init → 同 hostfxr 实例、handle 未关 → init | **0x00000001** | 0x00000000（delegate 与首次相同） | 兼容再初始化 = 合法成功 |
| **3** | init → close(handle) → **保留 hostfxr 加载** → init | **0x00000001** | 0x00000000（delegate 与首次相同） | **修法方向可行**（正是插件 Activate 需要的形态） |
| 4 | init → close → FreeLibrary → reload → init（**null parameters**） | **0x80008081** | 未执行 | **排除「参数错误」假设**：失败与参数无关，只与 reload 有关 |

### 3.3 场景 1 原文（与 UE 日志逐字相同）

```
-- close + FreeLibrary(hostfxr) + reload + second init --
[hostfxr] Initialization request is expected to be non-null for requests other than the first one
[hostfxr] Failed to initialize context for config: D:ileUnrealProjectsUnrealCSharpTestPluginsUnrealCSharpBinariesWin64CoreCLR.runtimeconfig.json. Error code: 0x80008081
  init rc=0x80008081 handle=0000000000000000
```

### 3.4 结论

- **唯一必要条件是「hostfxr DLL 被 FreeLibrary 后重载」**：场景 1/4 必败；场景 2/3（未重载）必成（rc=0x1）。
- **旧 handle close 后重载**不是问题（场景 3 成功），所以修法可以保留「Deinitialize 时 `hostfxr_close`」——只需**不卸载 DLL**，并在二次 Initialize 时接受 `0x1/0x2`。
- **插件当前实现恰好命中最坏组合**：`ReleaseHostFxr()` 同时做了 close + FreeLibrary，且把成功码判断写成 `0x8`。

---

## 4. 根因陈述

```
Deactivate
  └─ FCSharpEnvironment::Deinitialize() → delete Domain
       └─ FCoreCLRDomain::Deinitialize()                       // :150-176
            ├─ UnloadAssembly()
            └─ ReleaseHostFxr()                                 // :329-350
                 ├─ hostfxr_close(HostFxrHandle)                // 只关上下文（合法）
                 └─ FreeDllHandle(hostfxr.dll)                  // ★ 卸载进程常驻组件（根因）
Activate
  └─ FCoreCLRDomain::Initialize()                               // :37-126
       ├─ HostFxrDllHandle == nullptr ⇒ LoadLibrary(hostfxr)     // ★ 重载
       ├─ hostfxr_initialize_for_runtime_config(...)             // ★ 返回 0x80008081
       └─ 只接受 0 / 0x8 ⇒ ReleaseHostFxr() → 早退              // 域未初始化
```

- **语义层**：CoreCLR/hostpolicy 一旦加载即**进程常驻**（dotnet/runtime `fx_muxer.cpp:182` 注释「we do not unload coreclr」；`hostpolicy.cpp:820-838` 提前返回；`hostfxr_close` 只标记 host context 关闭，`fxr/host_context.cpp:142-145`——这些行号库内 [F-DOM-002](../02-UnrealCSharpCore核心/04-脚本域抽象与三大后端.md) 已核实）。hostfxr 被重载后，新实例向**已存在的 hostpolicy** 发起初始化，而该请求在 hostpolicy 侧被判定为「非首次请求」且请求指针为 null ⇒ 拒绝并返回 `HostInvalidState 0x80008081`。
- **代码层**：插件把「域重载」实现为「卸载 hostfxr DLL + 重新加载」，与运行时的进程常驻语义冲突；且错误处理把可恢复的「已初始化成功码」判成失败。
- **后果层**：第二次 `Initialize` 早退后，`bIsInitialized/bIsInitializeCompleted` 均 false；`FCSharpEnvironment` 认为域已激活但实际未加载程序集 ⇒ PIE#2 的后台任务（编译/生成）在缺失 runtime 的状态下运行 → Background Worker 崩溃（B-296 v1）。

---

## 5. 第二缺陷：成功码常量错误

- 现场（`FCoreCLRDomain.cpp:104-110`）：
  ```
  if (constexpr auto HostAlreadyInitializedErrorCode = 0x00000008;
      HostFxrInitializeForRuntimeConfigErrorCode != 0 &&
      HostFxrInitializeForRuntimeConfigErrorCode != HostAlreadyInitializedErrorCode)
  { ReleaseHostFxr(); return; }
  ```
- hostfxr 现行语义（vendored `hostfxr.h` 注释 + 隔离实验场景 2/3）：`Success = 0`、`Success_HostAlreadyInitialized = 0x00000001`、`Success_DifferentRuntimeProperties = 0x00000002`，后两者**都算成功初始化**。
- 因此 `0x00000008` 既不是成功码也不是本场景返回码 ⇒ 即使未来保留 hostfxr 常驻，二次 `Initialize` 拿到的 `0x1` 仍会被判失败（**独立缺陷**）。

---

## 6. 修法方案（B 轮产出，实施待裁定）

| 方案 | 内容 | 验证状态 | 风险 |
|---|---|---|---|
| **A（推荐，最小）** | ① `ReleaseHostFxr` 拆两段：`CloseHostContext()`（hostfxr_close + handle=nullptr，**保留** DLL/委托）与 `FreeHostFxr()`（仅进程退出/不可恢复错误）；② `Deinitialize` 只调 `CloseHostContext`；③ `Initialize` 在 DLL 已加载时仍执行 `initialize_for_runtime_config`，接受 `0/1/2`；④ 常量改 `0x1`（+ `0x2`） | **场景 3 已验证 API 可行**（rc=0x1 + delegate 可用） | 需实测 UE 内两阶段 SetActive 0→1 + PIE#2（下一轮） |
| B（更保守） | 不 close 也不 Free，整段 hostfxr 状态进程常驻；只重置 managed 侧（域/程序集/注册表） | 场景 2 已验证 | 需处理 `UnloadAssembly` 在 CoreCLR 不卸载时的语义（F-LIFE-015 已知） |
| C（不支持重载） | 明确禁用 `Deactivate/Activate` 整域重载（文档化 + 断言/日志），改用「只重绑程序集」路径 | 无需实验 | 功能缺失，需改 F-MIX-003/刷新监听器预期 |

**共同点**：**hostfxr DLL 必须进程常驻**（dotnet 运行时的硬约束），「卸载再加载」路线不可修复；差异只在 handle/委托生命周期与错误码处理。

---

## 7. 影响与台账

| 项 | 结论 |
|---|---|
| F-MIX-009 | 触发链前置条件（域重载）已被证明**当前不可用**；其可达形态需在修好重载或 Mono/LeanCLR 下重估（B-296 已给出 UB 证据） |
| F-MIX-003 | 刷新监听器「Deactivate/Activate」整域重载现状 = **必然失败**（本轮根因），不是偶发 |
| F-REG2-007 | 从「无幂等守卫/重复初始化泄漏」升级为「二次初始化在 hostfxr 层被拒（0x80008081）→ 域重载不可用」 |
| 新增 | **F-DOM-029（P2）** root cause 级 finding；**F-DOM-030（P3）** 成功码常量错误 |
| 01 计数 | 390 → **392**（P2 13→14，P3 344→345） |
| 报告 | [333](333-轮B-297-CoreCLR域重载失败根因（2026-12-11）.md)（本页） |

---

## 8. 未取得 / 边界

1. **未在 UE 内验证修法**：场景 3 只证明 hostfxr API 层可行；UE 内的完整修（A 方案）需下一轮实现＋两阶段设备复验。
2. **未逐行读 dotnet/runtime 源码**：本页对 hostpolicy/fx_muxer 的引用沿用库内 F-DOM-002 已核实的行号；隔离实验与 UE 日志已提供独立行为证据。
3. **未研究 `UnloadAssembly` 在 CoreCLR 下的真实语义**（F-LIFE-015 既有：ALC 不可卸载）——修法 A/B 都需面对「程序集重载是否真的发生」。
4. 隔离程序不链接 UE，**不覆盖 UE 侧多线程/模块加载顺序差异**；但失败码与文本逐字一致，足以定位到 hostfxr 调用序列。
5. Background Worker #10 的具体崩溃栈未取（B-296 v1 fatal 现场只有日志）；修好重载后可复验其消失。

---

## 9. 复用价值

- ① **隔离复现**是定位「嵌入运行时重载」类问题的低成本手段：不构建 UE、不跑设备，60 行 C++ + 5 个场景即可把「插件代码路径」与「运行时 API 语义」解耦（`Saved/Retest/b297/` 全套可重跑）。
- ② **场景矩阵法**（reload / 不reload × close / 不close × params / null）一次性排除了「参数错误」「close 本身」两个伪因，把根因锁到唯一变量。
- ③ **hostfxr 不可卸载**这一结论对未来所有「域重启/热重载」判据通用；修法方向（保留 DLL、接受 0x1/0x2、close 只关 context）可直接复用到编辑器刷新与打包后运行时。

---

## 落盘说明（Lead 补记，2026-12-11）

- 本页从 `Saved/Retest/b297/report-333.md` 原样汇编落盘；报告号沿用 333（B-297）。
- 新增 F-DOM-029/030 的台账登记在本次回收的后续步骤完成。
- 注意：本页取证基于 `cee9fbbb`；其后轮 B-298 的修复提交 `029dc236` 已于 2026-12-11 19:08 被 reset，当前 develop 不含该修复。
