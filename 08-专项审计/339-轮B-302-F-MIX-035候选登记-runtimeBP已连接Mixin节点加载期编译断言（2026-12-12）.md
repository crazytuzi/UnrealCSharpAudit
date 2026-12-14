# 轮 B-302 F-MIX-035 登记：runtime BP 中已连接的 C# Mixin K2 节点在加载期编译触发 VMBackend 断言（2026-12-12）

> **性质**：复核与候选登记轮（**0 行插件代码**；临时探针/资产已清理）。对象 = 报告 [`338`](338-轮B-301-J3-Mixin节点编译前刷新人工用例与取证（2026-12-11）.md) §4 的「附加观察」。
> **目的**：判定该崩溃是「合成节点构造产物」还是真实缺陷 —— 本轮改用 **真实菜单路径**（`FBlueprintActionDatabase` → `UBlueprintNodeSpawner::Invoke`，与编辑器右键菜单同一 Spawner/CustomizeNode 路径）重建节点并复现。

## 0. 结论摘要

| 项 | 结果 |
|---|---|
| 判定 | ✅ **真实缺陷**（菜单路径节点同样复现；非合成构造产物） |
| 候选号 | **F-MIX-035**（P1 候选，待维护者裁定） |
| 复现 | ① 新建 BP（Parent `TestCSharpFunctionActor`）→ 菜单路径生成 `K2Node_CallCSharpFunction`（成员 `MixinAdd`）→ execute 连 `Event BeginPlay` 的 then → 保存；② **重启编辑器**后加载该 BP → 崩溃 `Assertion failed: Term->AssociatedVarProperty [KismetCompilerVMBackend.cpp:1143]` |
| 对照 | 同一节点**不接 exec**（J3 人工用例 `BP_B300MixinJ3`）加载/编译均安全 ⇒ 触发条件 = 节点进入编译路径（exec 连接）＋ 加载期（`bIsRegeneratingOnLoad=true`） |
| 同场景告警 | `The node MixinAdd is from an Editor Only module, but is placed in a runtime blueprint! K2 Nodes should only be defined in a Developer or UncookedOnly module.` |
| 影响 | 编辑器打开/加载含此类节点的 runtime BP 即确定性崩溃；cook/打包加载资产时同样会走到该编译路径（未实测 cook，风险高） |
| 证据 | `Saved/Retest/b302/{probe-create.txt,probe-load.txt,editor-load.log,driver.log}`；阳性对照 `Saved/Retest/b300/{j3-*,neg-editor.log}` |

## 1. 复现步骤（可复跑）

1. 临时探针 console command `UnrealCSharp.B302CreateMenuCase`：
   - 取 `FBlueprintActionDatabase::Get().GetAllActions()` 中 `UK2Node_CallCSharpFunction` 的 Spawner（`MenuName` 含 `MixinAdd`）；
   - `Spawner->Invoke(Graph, FBindingSet(), …)` —— 与编辑器菜单同一 `OnCustomize` 路径，确保 `SetNodeInfo`/`RefreshNodeInfo`/`AllocateDefaultPins` 均为**官方流程**；
   - 把节点 execute 接到 `Event BeginPlay` 的 then；保存为 `/Game/UnitTest/Mixin/BP_B300MixinJ3Menu`。
2. **新编辑器会话**（`b302_driver.py -Phase load`）：`LoadObject<UBlueprint>` 加载上述资产。
3. 结果：加载期编译先告警 EditorOnly 模块 → 随后 `Term->AssociatedVarProperty` 断言崩溃（`editor-load.log`；`appError called` ×1、`Critical error`）。

### 1.1 三次独立复现（同一断言）

| # | 节点构造方式 | exec | 会话 | 断言 |
|---|---|---|---|---|
| 1 | 合成（NewObject+SetNodeInfo） | 无 | 新会话加载 | 加载安全（J3 正例） |
| 2 | 合成（NewObject+SetNodeInfo） | 有 | 新会话加载 | `Term->AssociatedVarProperty` 崩溃（`neg-editor.log`） |
| 3 | **菜单 Spawner** | 有 | 新会话加载 | **同一断言崩溃**（本报告；`editor-load.log`） |

⇒ 合成/菜单两种构造方式一致 ⇒ **不是装置产物**；无 exec 时安全 ⇒ 需要节点进入编译。

## 2. 归因假设（未证实，供设计页使用）

1. **模块类型**：`UnrealCSharpEditor` 模块的 K2 节点类被引擎判为 EditorOnly；runtime BP 使用 EditorOnly 节点在「加载期编译」路径上可能产生 VMBackend 无法处理的 term（`AssociatedVarProperty` 为空）。可能修法方向：将 K2 节点类拆到 `UncookedOnly` 模块，或把 `UnrealCSharpEditor` 模块 Type 标为 UncookedOnly（需评估对整个编辑器模块的影响）。
2. **Handler 生成语句**：`FKCHandler_CSharpMember` 的 `KCST_CallFunction` + custom thunk 在 `bIsRegeneratingOnLoad=true`、C# 域未就绪/预编译刷新被跳过的组合下，`ExpandNode` 产物中的某个 term 缺少 `AssociatedVarProperty`（VM 后端在 `EmitTermExpr` 处 `check`）。
3. **加载期跳过刷新**：F-MIX-032 的修复只覆盖非加载期；加载期若节点缓存与 C# 侧不一致（或域未就绪），编译直接使用缓存签名，可能走到上述断言。

## 3. 定级建议（P1 候选）

| 维度 | 评估 |
|---|---|
| 后果 | 编辑器确定性崩溃（打开/加载含节点的 runtime BP）；cook/打包加载同类资产同样进入编译路径（未实测） |
| 可达性 | 中高：使用 Mixin K2 节点的正常方式（连 exec 并保存）即满足；当前仓库无此类资产（本轮已删除复现资产），但 cbm1/后续使用者一旦保存即触发 |
| 规避 | 不接 exec（不可用）；或只在 Editor-only BP 中使用（与 Mixin 运行时目标矛盾）；或每次加载前删除资产不可行 |
| 结论 | 建议 **P1**；最终级别与是否立即开工由维护者裁定（若确认「Mixin 节点只允许 Editor/UncookedOnly BP 使用」，则降为文档/工具约束 P2） |

## 4. 处置建议

1. **先出设计页**（下一轮）：模块类型 vs Handler 生成语句 vs 加载期刷新三条路径的可行性与判据；
2. 设计页通过后施工；施工前**不要**在工程里保留复现资产（本轮已删 `BP_B300MixinJ3Menu.uasset`，规则：含有已连接 Mixin 节点的 runtime BP 会导致编辑器重开崩溃）；
3. 与 F-MIX-032 的关系：F-MIX-032 修复（非加载期刷新）已落地且 J3 通过；F-MIX-035 是**独立**的加载期/runtime BP 编译缺陷。

## 5. 未取得 / 限制

1. **cook/打包路径未实测**（推断会走同一加载期编译）；
2. **根因未定位到单一断言行**（只有断言 + 告警，未取到完整编译器调用栈/变量）；
3. 复现资产已删除（避免工程被崩溃阻塞）；证据日志保留；如需再复现，用探针重建（记录在 `Saved/Retest/b302/`）。

## 6. 台账影响

- `01`：新增 **F-MIX-035（P1，确认，活跃）** ⇒ 计数 **394 → 395 行（P1 2 / P2 13 / P3 348 / 撤销 32）**；
- `338` §4：从「待裁定观察」升级为「已确认真实缺陷 → 339 / F-MIX-035」；
- 本轮未改代码；插件/审计库均未 push。

## 7. 版本记录

| 日期 | 变更 |
|---|---|
| 2026-12-12 | 新建：菜单 Spawner 真实路径复现加载期 `Term->AssociatedVarProperty` 崩溃；登记 F-MIX-035（P1 候选）；给出三条归因假设与设计页建议 |

> **B-303 根因修正（2026-12-12）**：本轮「加载期」归因已被否定 —— 同会话编译即崩，根因是 `MakeArgumentBPTerminal` 在 `Compile` 阶段创建局部变量 term 晚于材质化（`Term->AssociatedVarProperty` 为空），详见设计页 [`340`](340-轮B-303-F-MIX-035根因定位与设计页-编译期局部变量未材质化（2026-12-12）.md)；另发现 `CreateCSharpDelegate` 节点同源风险。
