# 轮 B-294 新提交回归审：Mixin(#600) 合入 ＋ Game.props 循环守卫(#599)（2026-12-11）

> **性质**：回归审（**0 行插件代码**）。对象 = 两笔从未进入本库的插件提交（**8d9b9df7** Mixin #600 2026-12-08、**f1ea7490** Game.props 守卫 2026-11-20）及其合并提交 **cee9fbbb**（2026-12-10，Merge PR #599），区间 `7bd5a67a..cee9fbbb` = **3 提交 / 69 文件 / +5,212 −35**（`8d9b9df7` 单笔 = 68 文件 / **45 新增 + 23 修改** / +5,210 −33；`cee9fbbb` 相对第一父提交的净效果 = `Template/Game.props` 2 行）。
> **口径**：逐 hunk 回 **HEAD = `cee9fbbb`**（工作树干净）复核；5.6 Editor/Game 实编、套件回归、Game target、Game.props A/B 为本轮**新增读数**；§7/§8 按 [`_CONVENTIONS.md`](../_CONVENTIONS.md) 装置执行；引擎侧 tag 判据用 `D:\file\UnrealEngine\Release`（5.0.0…5.9.0，共 34 tag）。
> **一句话**：**0 条 P0/P1 新缺陷**；新登记 **P2 × 4 ＋ P3 × 4**（其中 7 条为 Mixin 新面、1 条为版本声明）；**1 条库外缺陷已由上游修复**（`F-BLD-027`，模板侧）并归档；合并前评审 28 条对账 = **已闭环 14 / 已换实现 4 / 部分闭环 9 / 仍存在 1**；5.6 Editor＋Game 双 target 实编 **Succeeded**、套件 **2,108 / 0 ×2 轮**且 CSV 与 12-08 基线**逐字节相同**。

---

## 0. 结论摘要

### 0.1 数字（全部机械可复现）

| 指标 | 值 |
|---|---|
| 复核提交 | **3 笔**（`f1ea7490`、`8d9b9df7`、`cee9fbbb`） |
| 变更面 | **69 文件 / +5,212 −35**（模块分布见 §1.2） |
| 新增文件 | **45**（运行时 Mixin 22 ＋ 编辑器 Mixin 20 ＋ Core 3），**0 删除** |
| 5.6 实编 | Editor **Succeeded**（59.82 s / 27 actions）＋ Game target（WITH_EDITOR=0）**Succeeded**（39.31 s / 13 actions） |
| 套件 | **2,108 / 0 失败 ×2 轮**，CSV SHA `0E153AEA…6C34`（与 12-08 运行逐字节相同）；Mixin 相关用例 **132 行全过** |
| 合并前评审对账 | 28 条：已闭环 **14** · 已换实现 **4** · 部分闭环 **9** · 仍存在 **1** · 无法验证 **0** |
| 新登记 | **P2 4 · P3 4**（F-MIX-001…007、F-CV-014）＋ 归档 1 条（F-BLD-027，上游已修） |
| 插件代码改动 | **0 行**（本轮只读 + 装置；临时改动的工程侧文件已全部还原，见 §1.4） |

### 0.2 五个判断

1. **合并形态可编译、可回归**：5.6 Editor 与 **Game target** 均实编通过，直接证否合并前评审的 **P0-1**（runtime 模块引用 `WITH_EDITOR`-only 反射接口 ⇒ Game/打包 target 编译失败）；套件两轮与 12-08 基线逐字节相同 ⇒ 合并没有引入运行期回归。
2. **评审结论大面积已闭环，但不是"逐条修"**：28 条中 14 条已闭环、4 条**已换实现**（P0-2/P0-5/P0-6/P0-8 —— 旧 UMG 属性绑定/新模块方案在重写中被整体替换为 K2 节点方案，**能力未合入**），另 9 条部分闭环、1 条仍存在（版本声明，见 F-CV-014）。
3. **残留风险集中在三处**：① 运行期"跳过实参"兜底仍把 `nullptr` 交给 `Step`（`F-MIX-001`，触发面已由编译期物化收窄）；② 编辑器/cook 的节点签名校验策略不统一（`F-MIX-002`）；③ 刷新监听器仍执行整域 Deactivate/Activate（`F-MIX-003`，且 `03-实施与验证报告.md:80` 的"已删除"描述与 HEAD 不符）。
4. **#599 的 Game.props 守卫修复方向正确**：模板侧守卫 + 嵌套属性传递可阻断"Build → AfterBuildPublish → Publish → Build"静态成环（`F-BLD-027`）；但 **工程侧部署副本 `Script/Game/Game.props` 仍是旧形态**（未含守卫）⇒ 需重生成才生效。本机 SDK 11.0.100 下**改前形态不复现** MSB4006（该缺陷为 SDK 版本相关，10.0.403 复现）。
5. **装置面须记两笔**：① 5.8 实编点**失效** —— 引擎仓 `D:\file\UnrealEngine\Release` 已更新到 **5.9.0 release**（2026-12-10），UE58Check 工程对 5.8 的实编点不再是 5.8（本轮取消全量重建，留 B-295 重定装置）；② `b30-style-lint.ps1` 的 "added comment lines" 列与新增行独立计数矛盾（装置该列误报，见 §4.3）。

---

## 1. 复核对象与基线

### 1.1 三笔提交

| 提交 | 日期 | 文件数 | 行数 | 主题（原文） |
|---|---|---|---|---|
| `f1ea7490` | 2026-11-20 | 1 | +2/−2 | `Template Game Props AfterBuildPublish Cycle Guard` |
| `8d9b9df7` | 2026-12-08 | 68 | +5,210/−33 | `Mixin (#600)`（45 新增 / 23 修改 / 0 删除） |
| `cee9fbbb` | 2026-12-10 | 合并 | — | `Merge pull request #599 from kefengwei/fix/game-props-publish-cycle` |

- 合并树关系：`git diff --stat 83b9c009..8d9b9df7` = **5 文件 / +133**（`UEVersion.h`、`TConsoleVariableScope.h`、`K2Node_CSharpMember.cpp`、`UnrealCSharpEditor.{h,cpp}`）⇒ 合并版 = 重写分支 **cbm1-clean 83b9c009**（2026-12-07）＋ 5 文件。
- `cee9fbbb` 相对第一父 `8d9b9df7` 的净效果 = **`Template/Game.props` 2 行**；相对第二父 `f1ea7490` = Mixin 68 文件。⇒ 区间内容 = Mixin + Game.props 守卫，无其它夹带。



### 1.2 变更面（按模块）

| 组 | 文件数 | +/− | 说明 |
|---|---|---|---|
| 运行时 Mixin（`Source/UnrealCSharp/{Private,Public}/Mixin`） | 19 | +1,884 | 成员/函数/属性/Registry/Descriptor/函数库/委托 |
| 运行时其它（含 `Reflection/Function/FCSharpMixinDescriptor.cpp`、`FCSharpBind.cpp`、`FClassRegistry.*`） | 13 | +752/−21 | Mixin 落点 + 既有面改动 |
| 编辑器 Mixin（`Source/UnrealCSharpEditor/{Private,Public}/Mixin`） | 20 | +2,298 | 4 个 K2 节点 + 2 个 KCHandler + 监听器 + 两个函数库 |
| 编辑器其它（`UnrealCSharpEditor.{h,cpp}`、`Build.cs`） | 3 | +102/−9 | 模块集成、CVar scope 接入 |
| Core（`FRuntimeFunctionRegistry`、`TConsoleVariableScope`、`FReflectionRegistry` 等） | 11 | +151/−2 | 新工具类 + 既有面 |
| CrossVersion（`UEVersion.h`） | 1 | +8 | 4 个新门控宏 |
| ScriptCodeGenerator（`FGeneratorCore.cpp`） | 1 | +15/−1 | 生成器对 Mixin 的配套 |
| Template（`Game.props`） | 1 | +2/−2 | #599 守卫 |

### 1.3 工程侧与子模块快照（判据可复现）

| 项 | 值 |
|---|---|
| 插件仓 | `Plugins/UnrealCSharp` develop HEAD = `cee9fbbb`（2026-12-10 19:50），工作树干净 |
| 工程仓 | `UnrealCSharpTest` HEAD = `2dbd3ce`（ahead 8 / behind 1）；工作树 **122 项脏**（M 56 / D 7 / ?? 59，含未跟踪的 `Script/Game/UnrealCSharpTest/UnitTest/Mixin/` 等测试）；记录的插件指针 `363252ac`（cbm1，2026-11-25）≠ 工作树 `cee9fbbb` |
| UBT 插件子模块 | `Source/SourceCodeGenerator` 记录值 **99e4263b**（origin/5.8，`TargetFramework=net10.0`）⇒ **5.6 实编必须切 `5.5` 分支（net8.0），收口切回**（本轮已按此执行，最终已切回 `99e4263b`） |
| 装置切换记录 | 首次 5.6 构建 **Failed**：`NETSDK1045`（SDK 8.0.300 不支持 net10.0）—— 属**装置问题、非插件缺陷**；切 `5.5` 后重跑通过（`Saved/Retest/b294/submodule-state.txt`） |

### 1.4 本轮 5.6 基线读数

| 项 | 值 | 日志 |
|---|---|---|
| Editor 构建 | **Succeeded**，59.82 s，27 actions（UBA 43.91 s）；`Module.UnrealCSharp / UnrealCSharpEditor / UnrealCSharpCore` 均重编并重链 | `build-56-editor.log` |
| **Game target 构建**（`UnrealCSharpTest Win64 Development`，WITH_EDITOR=0） | **Succeeded**，39.31 s，13 actions（含 `Compile Module.UnrealCSharp.cpp` + `Link UnrealCSharpTest.exe`） | `build-56-game.log` |
| 套件 r1 / r2 | **2,108 断言 / 0 失败 ×2**；CSV SHA `0E153AEA8CE9DD7CC2EFAD0FB729C62EAB237026916B23027CA1237F158A6C34`（两轮相同） | `out/b294-r1`、`out/b294-r2` |
| 与历史基线 | 12-08 运行同为 2,108 / 0 / **同 SHA**（逐字节相同）；11-18 旧基线 1,983 / 0 / `A4BFF990…`（差 +125 例 = 工程侧测试增长） | `Saved/UnrealCSharp-*.csv` |
| 套件错误面 | `Fatal error` / `Assertion failed` / `Ensure condition failed` / `LogUnrealCSharp: Error` = **0** | `suite.log` |
| Mixin 用例 | CSV 中 Mixin 相关 **132 行**（`MixinTestCoreAvailable` / `MixinFindFunction*` / `MixinRuntimeAvailable` …）**全部通过** | 同上 |
| 托管侧 | `Content/Script/Game.dll` 12-08 21:03、`UE.dll` 20:55（均在 merge 20:50 之后）⇒ 运行的是合并后托管侧 | — |

> 本轮临时装置（Game.props A/B、Content/Script 备份）已**全部还原**：`Script/Game/Game.props` 守卫命中数回到 0、`Content/Script` 三个 dll 时间戳回到 12-08；备份在 `Saved/Retest/b294/{deployed-Game.props.orig,content-script-backup/}`。



---

## 2. 逐提交复核：【#599】Game.props AfterBuildPublish 循环守卫

### 2.1 修复内容（模板侧）

```diff
-	<Target Name="AfterBuildPublish" AfterTargets="Build">
-		<MSBuild Projects="$(ProjectPath)" Targets="Publish" Properties="Configuration=$(Configuration)" />
+	<Target Name="AfterBuildPublish" AfterTargets="Build" Condition="'$(UnrealCSharpInPublish)' != 'true'">
+		<MSBuild Projects="$(ProjectPath)" Targets="Publish" Properties="Configuration=$(Configuration);UnrealCSharpInPublish=true" />
```

- 审计库既有登记：**非 F 编号**，而是 [`08-…/136`](136-轮B-101-两个半边施工（F-CB-011极小值·F-CS4-008生成标记）（2026-10-27）.md) **§6「环境事实」**：`dotnet build Script/Game/Game.csproj` 报 `MSB4006`（**观测于 .NET SDK 10.0.403**，2026-10-27；成因 = `AfterBuildPublish` 内嵌套 `MSBuild … Targets="Publish"`，而该版 SDK 的 `Publish` 依赖 `Build` ⇒ 静态成环）。
- 本轮把它从"环境事实"**升格为库外缺陷**（`F-BLD-027`，P2）并登记上游修复。

### 2.2 判据 A/B（本机 dotnet SDK **11.0.100**，系统仅此一个 SDK）

| 侧 | 部署副本 `Game.props` | 命令 | 结果 |
|---|---|---|---|
| A（改前形态） | 无守卫（旧模板生成物） | `dotnet build Script/Game/Game.csproj --nologo -c Debug` | **exit 0 / Build succeeded 0W0E（30.78 s）**；publish 执行一次；`Content/Script` 刷新（Game.dll 13:14:46、UE.dll 13:14:45） |
| B（修复形态） | 加守卫（= HEAD 模板） | 同上 | **exit 0 / Build succeeded 0W0E（3.67 s）**；publish **仅一次、无递归**；`Content/Script/Game.dll` 13:15:04 |

日志：`Saved/Retest/b294/dotnet-A.log` / `dotnet-B.log`。

### 2.3 判定

1. 修复形态**正确、无副作用**：守卫只抑制嵌套 Build 再次触发 publish，B 侧 publish→`CopyDllsAfterPublish` 链仍完整执行一次。
2. ⚠️ **A 侧（改前）在本机不复现 MSB4006** ⇒ 缺陷是 **SDK 版本相关**（10.0.403 复现、11.0.100 不复现）；"改前 repro"**未取得**（本机无 10.0.403 SDK）。修复的必要性依据 = 136 §6 的 10-27 实测 + 静态成环结构。
3. 🔴 **模板 ≠ 部署副本**：工程侧 `Script/Game/Game.props`（未跟踪、头注 "Generated code … DO NOT modify"）仍是旧形态 ⇒ 守卫在**当前工程尚未生效**，需插件重生成 `Script` 树后落地。该点并入 `F-BLD-027` 的"部署面待重生成"。
4. `cee9fbbb` 为真合并提交（父 `8d9b9df7` + `f1ea7490`），合并净效果只有该 2 行 ⇒ **无其它夹带**。

---

## 3. 逐提交复核：【#600】Mixin —— 与合并前评审对账

> 合并前评审产物：`UnrealCSharpTest/Saved/MixinReview/`（对象 = 旧分支 **cbm1 2a6789de**，38 文件/+4,273；结论"不建议按现状合并"，含 P0×9、P1×13、A/B 阻断项）。重写后的合并树（cbm1-clean 83b9c009 + 5 文件）与旧树差异巨大 ⇒ **逐条回 HEAD 重新判定**。完整矩阵（28 条 + 旧→新形态映射）见本轮留档 **`Saved/Retest/b294/reconciliation.md`**（177 行，只读静态对账）。

### 3.1 状态统计

| 口径 | 已闭环 | 已换实现 | 部分闭环 | 仍存在 | 合计 |
|---|---|---|---|---|---|
| 主矩阵（P0×9 + P1×13 + B-XV-07 + B-BLD-02） | 13 | 4 | 6 | 1 | 24 |
| 补充（第二轮 R2 P0×4） | 1 | 0 | 3 | 0 | 4 |
| **合计** | **14** | **4** | **9** | **1** | **28** |

### 3.2 已换实现（4 条：旧能力整块未合入，非逐条修复）

- **P0-2/P0-5/P0-6**（UMG 属性绑定面：5.1+ `UWidgetBlueprintGeneratedClassExtension`、`FAppStyle::GetBrush`、`IPropertyBindingExtension` 纯虚集）：HEAD 树**不存在** `CSharpWidgetBinding.*` / `FCSharpPropertyBindingExtension.*`；`IPropertyBindingExtension` 全仓 0 命中；C# 属性改由 `K2Node_CSharpProperty`（Get/Set）承载 ⇒ 对应 **5.0–5.5 阻断面随能力删除而消失**，但连带 **UMG 属性绑定能力未合入**（如需该能力须另立项）。
- **P0-8**（3 个新模块未注册 `.uplugin`）：三模块在 HEAD 树不存在，`.uplugin` 仍只有 7 个既有模块；子模块 gitlink 与 `7bd5a67a` 相同（未夹带 bump）⇒ 该问题形态消失。

### 3.3 仍存在（1 条）→ 登记 F-CV-014

**B-XV-07 版本下限声明缺失**：`UnrealCSharp.uplugin`（61 行）**无 `EngineVersion`**；`README.md:24` 仍写 "Unreal Engine 5.0 - Unreal Engine 5.8"；`git diff 7bd5a67a..HEAD -- UnrealCSharp.uplugin` 为空。评审期工作树曾写 `EngineVersion: 5.6.0`（`r2-editor.md:215`），合入时丢失。⇒ 实际支持区间无声明、最低版本依据/实编未落地（P0-7 亦只到"部分闭环"）⇒ 合并登记 **F-CV-014（P2）**。

### 3.4 部分闭环（9 条）→ 处置分流

| 评审编号 | 残留一句话 | 处置 |
|---|---|---|
| P0-9 / R2-RT-01 | `SkipExpression` 的 `default:` 仍 `InStack.Step(InObject, nullptr)`（`FCSharpMixinDescriptor.cpp:523-525`）；主触发由"编译期物化全部非引用实参"封堵（`FCSharpMixinCompilerLibrary.cpp:28-49`），但该不变量跨文件、无断言 | **F-MIX-001（P2）** |
| P1-7 | `K2Node_CSharpMember` 已降 Warning（`:606-620`），但 `K2Node_CreateCSharpDelegate.cpp:152-158` 仍无条件 `MessageLog.Error`；commandlet 不建监听（`UnrealCSharpEditor.cpp:208-211`） | **F-MIX-002（P2）** |
| P1-8 | `FCSharpMixinEditorListener::Refresh` 在 `IsOutdated()` 时仍 `Deactivate(); Activate();` 整域重载（`:216-227`）；`03-实施与验证报告.md:80` 称"已删除"与 HEAD 不符 | **F-MIX-003（P2）** |
| P1-6 | 全量刷新已加 PIE/commandlet 守卫 + `FScopedTransaction` + `Modify`，但重建仍是 `Node->ReconstructNode()`（`:302`，非 `Schema->ReconstructNode`）、未 `ClearCompilerMessage`/`NotifyGraphChanged` | **F-MIX-004（P3）** |
| P1-9 | G7 三项已清零（日志/断言 0、6 处既有导出回收），但新增 **6 个 `UNREALCSHARP_API`** 类型 + 编辑器 10 个 Mixin 头仍在 `Public/Mixin`，未按 E2/E3 登记"为何必须公开" | **F-MIX-005（P3）** |
| P0-7 | 门控已补（4 新宏 + 3 既有宏，见 §4.2），但"逐条最低版本依据 + 最低版本实编"未落地 | 并入 **F-CV-014** |
| R2-E-002 | 刷新链路仍 `Node->ReconstructNode`（同 P1-6） | 并入 **F-MIX-004** |
| R2-E-003 | 5.6 Game target 代码面已修（本轮实编 Succeeded），但**构建门禁未建**（仓内无 CI/构建矩阵脚本） | 记为观察项（方法学，不取号） |
| （观察） | `FCSharpMixinFunctionRegistry` 仍向 override 类注入/改写 UFunction 并挂 native thunk（`:191-204 / 266-293 / 304-336`），全仓仅自引用；与 PR 说明"Replace injected UFunctions with K2 nodes"相悖 | **F-MIX-006（P3）** |

### 3.5 已闭环（14 条，摘要）

P0-1（Game target 编译，**本轮实编证否**）、P0-3（`EX_BitFieldConst` 门控）、P0-4（`InsertImplicitCastStatement` 返回类型门控）、P1-1（签名哈希对容器元素类型失明 → 递归身份哈希）、P1-2（返回值构造失败/句柄泄漏）、P1-3（delegate 运行期双闸门）、P1-4（跳过/失败路径返回值槽位销毁）、P1-5（`WithScriptDomain` 清零，改 `IsScriptDomainInitialized` 前置门）、P1-10（UMG 依赖回 private）、P1-11/A-01（InputComponent 越界改动回退）、P1-12（cook 守卫）、P1-13（OverrideClass PathName 统一）、B-BLD-02（无消费方导出宏回收）、R2-E-001（编译前重建时序）。证据行号见 `reconciliation.md` 主矩阵。



---

## 4. 规范面读数

### 4.1 §8-B 排版轴（`b30-style-lint.ps1`）

| 区间 | 文件数 | 结果 | 关键读数 |
|---|---|---|---|
| `f1ea7490..8d9b9df7` | 68 | **FAIL（17 文件）** | 新增行 >110 列 **36 行**，最长 **131** 列；Trailing/SpaceFail **0**；`git diff --check` exit 0 |
| `8d9b9df7..cee9fbbb` | 0 | PASS | 无改动文件 |
| `7bd5a67a..cee9fbbb` | 68 | **FAIL（17 文件）** | 同上（全部来自 Mixin 提交） |

超宽 Top：`FCSharpMixinMemberLibrary.cpp` 5 行/115；`FKCHandler_CSharpMember.cpp` 4/**131**；`K2Node_CreateCSharpDelegate.cpp` 4/116；`FCSharpMixinCompilerLibrary.cpp` 3/120；`K2Node_CSharpMember.cpp` 3/119；`FCSharpMixinFunctionRegistry.cpp` 3/118；`FCSharpMixinEditorLibrary.cpp` 2/119；`FCSharpMixinMemberLibrary.h` 2/116；`FCSharpMixinFunctionRegistry.h` 2/113；其余 8 文件各 1 行（112–115）。⇒ 登记 **F-MIX-007（P3）**。
- 格式化判定：仓内无 `.clang-format`/`.clang-tidy`/`.editorconfig`/`.gitattributes` ⇒ **不跑格式化器**（装置 `formatter: NOT required`）。

### 4.2 §7 门控面（新代码实际使用 **7 个门控**）

| 宏 | 桩值 | HEAD 使用点 | 首个 tag 判据（本轮装置） |
|---|---|---|---|
| `UE_F_FRAME_MOST_RECENT_PROPERTY_CONTAINER`（新） | 5.1.0 | `FCSharpMixinDescriptor.cpp:85/421` | `MostRecentPropertyContainer` @ `CoreUObject/Public/UObject/Stack.h` **FIRST 5.1.0** ✔ |
| `UE_E_EXPR_TOKEN_EX_BIT_FIELD_CONST`（新） | 5.3.0 | `FCSharpMixinDescriptor.cpp:508` | `EX_BitFieldConst` @ `.../Script.h` **FIRST 5.3.0** ✔ |
| `UE_INSERT_IMPLICIT_CAST_STATEMENT_F_BP_TERMINAL`（新） | 5.1.0 | `FKCHandler_CSharpMember.cpp:95` | `InsertImplicitCastStatement` @ `KismetCastingUtils.h` 命中数 **2（5.0.x）→ 4（5.1+）** = 3 参重载在 5.1 出现 ✔ |
| `UE_F_REFERENCER_FINDER_ALLOW_PARALLEL_COLLECTION`（新） | 5.8.0 | `UnrealCSharpEditor.cpp:45/53/296/452`、`UnrealCSharpEditor.h:34/71` | CVar `ref.AllowParallelCollection`（`ReferencerFinder.cpp`）**5.7.4 已存在** ⇒ 桩值**偏保守**（首个 tag 未定，待 B-295 收敛） |
| `UE_F_OPTIONAL_PROPERTY`（既有） | 5.3.0 | `FCSharpMixinMemberLibrary.cpp:19/467` | 沿用既有宏 |
| `UE_F_CORE_DELEGATES_GET_ON_POST_ENGINE_INIT`（既有） | 5.8.0 | `FCSharpMixinEditorListener.cpp:44/72/144` | 沿用既有宏 |
| `UE_F_APP_STYLE_GET`（既有） | 5.1.0 | `K2Node_CSharpProperty.cpp:4/40`、`K2Node_CallCSharpFunction.cpp:3/33`、`K2Node_CreateCSharpDelegate.cpp:15/61` | 沿用既有宏 |

- **未取得**：`§7.4` 要求的"最低版本真编"与"最高版本真编"均**未在本轮取得**（5.0 可做——引擎 5.0.3 + UE50Check 在；5.8 **不可做**——引擎仓已 5.9.0，见 §7.1）。⇒ 转 **B-295** 承接：5.0 模块级 `cl`（沿用 `b294-ue50.bat` 装置）+ 5.8/5.9 装置重定。
- 注意：`MixinReview/03` 的"不再考虑旧引擎版本、目标固定 5.6"约束**未进入合并代码**（合并版反而补了门控），故仍按 5.0–5.8 口径执行 §7。

### 4.3 G7 与公开面（8d9b9df7 新增行 5,210 行口径）

| 项 | 计数 |
|---|---|
| 新增注释 `//`（行首） | **0** |
| `UE_LOG` / `check(` / `ensure(` / `checkNoEntry` / `PURE_VIRTUAL` | **0 / 0 / 0 / 0 / 0** |
| `throw` / `try` / `catch` | **0 / 0 / 0** |
| `UNREALCSHARP_API`（新导出类） | **6**：`UCSharpMixinDelegate`、`UCSharpMixinFunctionLibrary`、`FCSharpMixinFunction`、`FCSharpMixinMember`、`FCSharpMixinMemberLibrary`、`FCSharpMixinProperty` |
| `UNREALCSHARPEDITOR_API` | **0** |
| `FString::Printf` | 6（其中 **1 处新增蓝图编译错误**：`CompilerContext.MessageLog.Error`，`FKCHandler_CSharpMember.cpp`） |

- 既有面改动（非新增行）：`FParamReflection` 加 `UNREALCSHARPCORE_API`；`FClassRegistry::CSharpFunctionHashMap` 值类型 `FCSharpFunctionRegister` → **`TSharedPtr<…>`**；`FCSharpFunctionRegister` 拷贝构造由 `= default` 改显式声明；`ClassMacro.h` 新增 `CLASS_VOID`。⇒ 均为 Mixin 所需，登记于 **F-MIX-005** 的公开面复核（E2 例外理由待补）。
- ⚠️ **装置缺陷（方法学更正）**：`b30-style-lint.ps1` 的 "added comment lines" 列对本区间报 **6 文件 14 行**，而对新增行独立计数（`^\+\s*//`）= **0**、且无块注释 ⇒ **装置该列误报**（本轮以独立计数为准；装置修复列 B-295 待办）。

### 4.4 文档/交付面

- 本轮**0 行插件代码** ⇒ §8 三轴（A 规范/B 风格/C 格式化）**不触发**；审计库文档自身按 CRLF / 无 BOM 写入。
- 工程侧临时改动已还原（§1.4），子模块已切回记录值；工程仓脏项**保持原样**（未清理、未提交）。

---

## 5. 新登记条目（9 条）

> 编号规则：`F-MIX-*` 为**新族**（Mixin 功能面，首次登记，取 001 起）；`F-CV-014` 取 F-CV 族最大号 13 之后；`F-BLD-027` 取 F-BLD 族最大号 26 之后。已对全库 42 族做机械撞号检查（新增 4 个编号在库内 files=0）。

### 5.1 登记表

| 编号 | 级别 | 标题 | 关键证据 |
|---|---|---|---|
| **F-MIX-001** | P2 | 运行期"跳过实参"兜底仍把 nullptr 交给 Step（跳过路径无断言/契约） | `FCSharpMixinDescriptor.cpp:523-525`；`FCSharpMixinCompilerLibrary.cpp:28-49` |
| **F-MIX-002** | P2 | CreateEvent 节点签名不符仍无条件 MessageLog.Error（编辑器/cook 硬阻断） | `K2Node_CreateCSharpDelegate.cpp:152-158`；`UnrealCSharpEditor.cpp:208-211` |
| **F-MIX-003** | P2 | 刷新监听器仍执行整域 Deactivate/Activate；03 报告与代码错位 | `FCSharpMixinEditorListener.cpp:216-227` |
| **F-MIX-004** | P3 | 节点重建未对齐引擎先例（`Node->ReconstructNode` 而非 `Schema->`；缺 `ClearCompilerMessage`/`NotifyGraphChanged`） | `FCSharpMixinEditorListener.cpp:291-302` |
| **F-MIX-005** | P3 | Mixin 公开面未收口/未按 E2 登记（6 新导出 + 编辑器 10 头在 Public/Mixin） | `Public/Mixin/*.h`；`FParamReflection.h:7` |
| **F-MIX-006** | P3 | `FCSharpMixinFunctionRegistry` 仍注入/改写 override 类 UFunction（与 PR 说明相悖，仅自引用） | `FCSharpMixinFunctionRegistry.cpp:191-204/266-293/304-336` |
| **F-MIX-007** | P3 | Mixin 提交 §8-B 排版轴 FAIL（17 文件 / 36 行超宽 / 最长 131 列） | §4.1 表 |
| **F-CV-014** | P2 | 版本下限声明缺失（`.uplugin` 无 `EngineVersion`、README 仍 5.0–5.8、最低版本依据/实编未落地） | `UnrealCSharp.uplugin:18-54`；`README.md:24` |
| **F-BLD-027** | P2 | 模板 `Game.props` 的 `AfterBuildPublish` 与 `Publish/Build` 静态成环（MSB4006）—— **上游 f1ea7490/#599 已修（模板），部署副本待重生成** | `Template/Game.props:16-18`；§2 A/B |



### 5.2 P2 详情（P3 见登记表与 §4）

**F-MIX-001（P2 / 运行时 / 活跃面已收窄）**
- 现状：`FCSharpMixinDescriptor::SkipExpression` 的 `default:` 分支直接 `InStack.Step(InStack.Object, nullptr)`（`:523-525`）。对"需要返回值地址"的 opcode（`EX_FinalFunction`/`EX_LocalFinalFunction`/`EX_VirtualFunction`/`EX_CallMath`/`EX_ArrayConst` 等）仍是引擎断言 / Shipping 空指针写面。
- 为何仍存在：重写选择"**编译期物化全部非引用实参**"（`FCSharpMixinCompilerLibrary.cpp:28-49`）+ 字面量按类型 Step（`FCSharpMixinDescriptor.cpp:457-521`），但不变量**跨文件**（editor handler ↔ runtime descriptor），运行期侧无守卫/断言。
- 触发条件：不经 `FKCHandler_CSharpMember` 的调用（引擎内联、其它 handler、历史资产）或未来未覆盖 opcode；常规 K2 节点路径不可达。
- 建议（交 B-295 定稿）：`default` 分支不 Step 或加 E1 边界断言；descriptor 侧补"实参必为 lvalue"契约。

**F-MIX-002（P2 / 编辑器＋cook）**
- 现状：`K2Node_CreateCSharpDelegate::ValidateSignature` 签名不符直接 `MessageLog.Error`（`:152-158`）；对比 `K2Node_CSharpMember` 已降 Warning（`:606-620`）。
- 影响：升级 C# 后批量 cook/编译蓝图时，CreateEvent 节点会硬阻断；commandlet 下监听器不创建（`UnrealCSharpEditor.cpp:208-211`），无编译前刷新消化窗口。
- 建议：与基类统一策略（编辑器 Warning + 运行期 LayoutHash 兜底；commandlet 先跑预编译刷新）。

**F-MIX-003（P2 / 编辑器＋运行时状态）**
- 现状：`FCSharpMixinEditorListener::Refresh` 在 `CoreModule.IsOutdated()` 且非编译中时执行 `Deactivate(); Activate();`（`:216-227`）；旧 P1-8 的"无条件"已消除，但"由刷新监听器驱动整域重载 + 广播回流"环路仍在。
- 报告错位：`MixinReview/03-实施与验证报告.md:80` 称"删除 RefreshMixin 中的 Deactivate/Activate"，与 HEAD 不符（**审计报告与代码错位本身应登记**）。
- 建议：重载交回 `FCSharpCompilerRunnable`/`FEngineListener` 既有路径，监听器只重解析签名。

**F-CV-014（P2 / 版本兼容＋交付）**
- 现状与影响同 §3.3。二选一：① 恢复 `EngineVersion: 5.6.0` + 改 README；② 维持 5.0–5.8 承诺则补 §7.1 逐 API 依据与 5.0/5.6/5.8 实编点。
- 与 P0-7 的关系：门控已补但依据/实编未落地 ⇒ 本族一条。

**F-BLD-027（P2 / 构建，已修待部署）**
- 同 §2；归档至 [`05 §190`](../09-问题清单/05-已完成（P2与P3）.md)。

---

## 6. 台账影响

| 项 | 变更 |
|---|---|
| 发现登记 | **+9 条**（F-MIX-001…007、F-CV-014、F-BLD-027）；其中 **F-BLD-027 已由上游修复** ⇒ 归档 `05 §190`，不进 01 表（计数按 05 口径）；其余 8 条进 `01` 全量清单 |
| 01 全量清单 | 行数 **360 → 368**（P2 **0 → 4**：F-MIX-001/002/003、F-CV-014；P3 **328 → 332**：F-MIX-004/005/006/007；撤销 32 不变） |
| 05 已完成 | 新增 **§190 轮 B-294 F-BLD-027 关闭（上游 #599 修复模板；部署副本待重生成）** |
| 报告 | 新增 [`08-…/330`](330-轮B-294-新提交回归审-Mixin合并（2026-12-11）.md)（本页） |
| 版本声明 | 插件 `VersionName` 1.5.0（与 `7bd5a67a` 相同，未变） |
| 审计库口径更正 | ① 5.8 实编点**失效**（引擎仓 2026-12-10 已 5.9.0）；② `b30-style-lint.ps1` "added comment lines" 列误报；③ 合并前评审 `03` 报告的 P1-8 描述与 HEAD 不符（记入 F-MIX-003） |

---

## 7. 未取得 / 边界

1. **5.8 / 5.9 实编**：引擎仓 `D:\file\UnrealEngine\Release` 已更新为 **5.9.0 release**（2026-12-10；`git log -1` = `3eff6772 5.9.0 release`）⇒ `UE58Check` 工程对 5.8 的实编点**不再是 5.8**；本轮启动的全量重建（4,512 actions）已取消（超出预算）。**5.8 实编判据本轮未取得**，交 B-295 重定装置（5.8.x tag 检出/独立引擎副本，或改 5.9 实编点并声明）。
2. **5.0–5.5 实编**：未跑。可做条件已确认（5.0.3 引擎 + `UE50Check`，2026-12-01 有构建；装置 `b294-ue50.bat` = 复用 UBT 响应文件 + `/Y-` 绕 PCH 的模块级 `cl`）⇒ 交 B-295。
3. **运行期行为**：P0-9/F-MIX-001、P1-4 的"物化后跳过路径只遇 lvalue"、F-MIX-002/003 的编辑器时序均只有**静态证据**；未做 PIE/蓝图用例（本轮只跑 `-game` 套件）。
4. **SDK 10.0.403 的改前 repro**：本机 `dotnet --list-sdks` 仅 11.0.100 ⇒ F-BLD-027 的"改前 FAILED"未复现（A 侧 exit 0）。
5. **旧分支 cbm1 2a6789de 未 checkout**（只读约束）：对账的"旧证据位置"取自 `Saved/MixinReview/` 报告行号，未在旧树逐行复核；新证据全部回 HEAD 读取。
6. **范围盘点的 §7 候选表未穷尽**：本轮只覆盖"新代码实际使用的 7 个门控"（§4.2）；45 个新增文件里的**其它新引擎 API 调用**（UMG/Blueprint 编辑器 API 等）未逐条取首个 tag —— 交 B-295 的 §7 专项。
7. **Mono / LeanCLR 未跑**（本轮基线为 CoreCLR `-game`）；打包/cook 未跑。
8. **工程侧脏树未清理**（122 项）—— 本轮基线即在该脏树上取得；B-295 若要求"干净基线"需先由维护者裁定提交范围。

---

## 8. 复用价值与 B-295 承接

**复用价值（给下一轮）**
- ① **"Game target 实编"是 P0-1 类（WITH_EDITOR-only 泄漏）的唯一硬判据** —— Editor 构建通过≠打包能过；本轮以 `Build.bat UnrealCSharpTest Win64 Development` 39 s 取得。
- ② **套件与历史 CSV 的逐字节 SHA 比对**可把"合并后无回归"降为机械判据（2,108/0/SHA 相同）；C# 发布产物时间戳（merge 之后）是"跑的是新代码"的旁证。
- ③ **模板缺陷的"部署副本"检查**必须成对：`git show HEAD:Template/Game.props` vs 工程侧 `Script/Game/Game.props`（生成物未跟踪、易漏）。
- ④ **SDK 版本相关性**：MSBuild 静态成环类缺陷（MSB4006）随 SDK 主版本变化，单机复现结论不可外推；报告必须写 SDK 版本。
- ⑤ 装置面：`b30-style-lint.ps1` 的 comment 列不可信（独立计数复核）；5.8 实编点已随引擎升级失效，**任何"5.8 判据"先核 `git -C D:\file\UnrealEngine\Release log -1`**。

**B-295（Mixin #600 逐文件专项审计）承接清单**
1. 45 个新增文件逐文件审计（运行时 22 / 编辑器 20 / Core 3；重点：`FCSharpMixinDescriptor` 签名哈希与跳过路径、3 个 Registry 的 GC/生命周期、`KCHandler` 编译期、`FRuntimeFunctionRegistry`/`TConsoleVariableScope`）。
2. §7 专项：45 文件全部新引擎 API 取"首个 tag + 可见性 + 重载"，补 5.0 模块级实编；5.8/5.9 装置重定。
3. 本页 8 条 01 新登记条目的深度取证（是否维持级别/触发条件/修法）。
4. 编辑器/运行期行为面：PIE + 蓝图用例（F-MIX-002/003/004/006 的"分支进得去吗"）。
5. 取号与台账：新族 F-MIX 后续编号（001 起已用 7），继续按"同族最大号+1"。


---

# 附录

## 附录 A：基线装置读数（构建 / 套件 / 环境）

> 性质：轮 B-294「新提交回归审」的基线装置读数。审计库 = D:\file\UnrealProjects\UnrealCSharpAudit；工程 = D:\file\UnrealProjects\UnrealCSharpTest。

## 1. 快照

| 项 | 值 |
|---|---|
| 插件仓（Plugins/UnrealCSharp） | develop HEAD = `cee9fbbb`（2026-12-10 19:50，Merge PR #599） |
| 上次审计库覆盖的插件提交 | `7bd5a67a`（2026-11-18，轮 B-293 交付） |
| 工程仓 HEAD | `2dbd3ce`（ahead 8 / behind 1）；工作树 **122 项脏**（M 56 / D 7 / ?? 59），含 `Script/Game/UnrealCSharpTest/UnitTest/Mixin/`（未跟踪，Mixin 用例）等 |
| 工程仓记录的插件指针 | index `363252ac`（cbm1，2026-11-25）≠ 工作树 `cee9fbbb`（12-10） |
| 插件仓 SourceCodeGenerator 子模块 | 记录值 `99e4263b`（origin/5.8，ubtplugin TargetFramework=**net10.0**）；5.6 实编需切 `5.5` 分支（net8.0），收口后切回 |

## 2. 构建（UE 5.6）

| 项 | 值 |
|---|---|
| 命令 | `Build.bat UnrealCSharpTestEditor Win64 Development -Project=...UnrealCSharpTest.uproject -WaitMutex` |
| 首次尝试 | **Failed**：UBT plugin `SourceCodeGenerator.ubtplugin.csproj` 报 `NETSDK1045`（SDK 8.0.300 不支持 net10.0）⇒ 装置问题，非插件缺陷；子模块切 `5.5` 后重跑 |
| 正式构建 | **Succeeded**，总 59.82 s，27 actions（UBA 43.91 s），无 plugin 侧新增 warning |
| 重编模块 | `UnrealCSharp` / `UnrealCSharpEditor` / `UnrealCSharpCore` / `Compiler` / `ScriptCodeGenerator` unity 文件 + 工程模块；DLL 全部重链接（13:10） |
| 日志 | `Saved/Retest/b294/build-56-editor.log`；UBT 日志 `D:\file\UnrealEngine\5.6\Engine\Programs\UnrealBuildTool\Log.txt` |

### 2.1 Game target（WITH_EDITOR=0）实编

| 项 | 值 |
|---|---|
| 命令 | `Build.bat UnrealCSharpTest Win64 Development -Project=...`（Game target，非 Editor） |
| 结果 | **Succeeded**，39.31 s，13 actions（含 `Compile Module.UnrealCSharp.cpp` + `Link UnrealCSharpTest.exe`） |
| 意义 | 直接验证合并前评审的 **P0-1（runtime 模块引用 WITH_EDITOR-only 反射接口 ⇒ Game/Server 打包编译失败）在合并形态已闭环** |
| 日志 | `Saved/Retest/b294/build-56-game.log` |

## 3. 套件回归（run-batch 装置 mixin-run-suite.ps1）

| 轮次 | 断言数 | 失败 | CSV | SHA256 | 备注 |
|---|---|---|---|---|---|
| r1 | **2,108** | **0** | `UnrealCSharp-CoreCLR-Windows-Development-2026-12-11-13-11-2-17.csv`（80,262 B） | `0E153AEA8CE9DD7CC2EFAD0FB729C62EAB237026916B23027CA1237F158A6C34` | 与 12-08 基线 CSV **逐字节相同** |
| r2 | **2,108** | **0** | `UnrealCSharp-CoreCLR-Windows-Development-2026-12-11-13-11-44-405.csv`（80,262 B） | `0E153AEA…6C34`（同 r1） | 两轮逐字节相同 |
| 12-08 历史基线 | 2,108 | 0 | `...2026-12-8-13-24-40-919.csv` | 同上 `0E153AEA…6C34` | 说明当前二进制与 12-08 构建行为一致 |
| 11-18 审计基线 | 1,983 | 0 | — | `A4BFF990AA8B8178…729E` | 旧口径（工程侧测试树已增长 125 例） |

- 日志错误面：`Fatal error` / `Assertion failed` / `Ensure condition failed` / `LogUnrealCSharp: Error` = **0**（r1 的 suite.log 100,300 B）。
- C# 发布产物：`Content/Script/Game.dll` 12-08 21:03、`UE.dll` 12-08 20:55、`Interop.dll` 12-03 ⇒ 本次运行的是**合并后**的托管侧。

## 4. 套件构成变化（相对 11-18）

- 2,108 − 1,983 = **+125 例**；其中 Mixin 相关用例 **132 行**（`MixinTestCoreAvailable` / `MixinFindFunction*` / `MixinRuntimeAvailable` …）已包含在 2,108 内，全部通过。


## 附录 B：MixinReview 28 项 × HEAD `cee9fbbb` 对账矩阵

> 复核员：recon（task-2）｜日期：2026-12-11｜只读静态对账，未修改插件源码/审计库，未 checkout/commit，未运行 UE/UBT/dotnet。
>
> - 复核对象：`Plugins/UnrealCSharp` develop HEAD = **cee9fbbb**（2026-12-10，Merge PR #599）；Mixin 功能由 **8d9b9df7 "Mixin (#600)"**（2026-12-08）合入。
> - 评审基线：`Saved/MixinReview/`（对象 = 旧分支 cbm1 **2a6789de**，38 文件/+4273；结论"不建议按现状合并"）。
> - 合并树关系：HEAD = cbm1-clean **83b9c009**（2026-12-07 整体重写）树 + 5 文件/+133（`git diff --stat 83b9c009..8d9b9df7` 实测 5 files/+133，即 UEVersion.h/TConsoleVariableScope.h/K2Node_CSharpMember.cpp/UnrealCSharpEditor.{h,cpp}）+ f1ea7490 的 Template/Game.props 2 行。
> - 旧分支代码未 checkout（约束），"旧证据位置"取自评审报告行号，未在 git 对象上逐行复核。
> - 旁证（非本报告亲自实编）：同轮 B-294 装置产物 `Saved/Retest/b294/baseline.md`（5.6 Editor/Game 实编 Succeeded，`build-56-editor.log`/`build-56-game.log` 由 task-1 侧生成）。

---

## 0. 结论速览

| 统计口径 | 已闭环 | 已换实现 | 部分闭环 | 仍存在 | 无法验证 | 合计 |
|---|---|---|---|---|---|---|
| 主矩阵（旧 P0×9 + P1×13 + B-XV-07 + B-BLD-02） | 13 | 4 | 6 | 1 | 0 | **24** |
| 补充（第二轮 P0×4） | 1 | 0 | 3 | 0 | 0 | **4** |
| **合计** | **14** | **4** | **9** | **1** | **0** | **28** |

- **旧 P0-1 有 HEAD 实编证据**：同轮装置在 HEAD 上跑通 UE 5.6 Editor + Game（WITH_EDITOR=0）target（`baseline.md:15-32`），P0-1 的"Game 打包编译失败"不再复现。
- **仍存在（1 条）**：B-XV-07 —— `.uplugin` 无 `EngineVersion`、README 仍宣称 "UE 5.0–5.8"，最低版本依据/声明缺失（P0-7 因此只能判部分闭环）。
- **部分闭环（主矩阵 6 条）**：P0-7、P0-9、P1-6、P1-7、P1-8、P1-9；风险集中在"跳过路径兜底/编辑器刷新时序/公开面/版本声明"。
- 旧 5.0/5.1–5.5 阻断面（P0-2/P0-5/P0-6）在重写中以"删除 UMG 属性绑定、改用 K2 属性节点"的形态消失，不是逐条修复；对应能力未合入。

---

## 1. 旧形态 → 新形态映射（先对齐再判定）

| 旧（cbm1 2a6789de） | HEAD（cee9fbbb） | 说明 |
|---|---|---|
| `UCSharpDelegateProxy`（Public/Mixin/CSharpDelegateProxy.h） | `UCSharpMixinDelegate`（Public/Mixin/CSharpMixinDelegate.h:8）+ `FCSharpMixinDelegateRegistry` | 类改名；注册表由 cpp 匿名 ns 提为具名类 |
| `FCSharpMixinCallDescriptor` + `FCSharpMixinCallCache`（同头） | `FCSharpMixinDescriptor`（Public/Reflection/Function/FCSharpMixinDescriptor.h:10）+ `FCSharpMixinDescriptorRegistry`/`FCSharpMixinFunctionRegistry` | descriptor/cache 拆分、注册表具名化 |
| `FCSharpMixinMember`/`FCSharpMixinMemberLibrary`（runtime，混入编辑器元数据） | `FCSharpMixinMember`/`FCSharpMixinFunction`/`FCSharpMixinProperty` + `FCSharpMixinMemberLibrary`（runtime）与 `FCSharpMixinEditorLibrary`（editor） | 编辑器元数据（DisplayName/Category/ToolTip/ForEach/FindOwnerClass）迁 editor |
| `CSharpWidgetBinding.*`、`CSharpWidgetBlueprintExtension.*`、`FCSharpPropertyBindingExtension.*`、`FCSharpWidgetBindingClassExtension` | **全部不存在** | UMG 属性绑定能力未合入；C# 属性改由 `K2Node_CSharpProperty`（Get/Set）调用 |
| `K2Node_CSharpMemberBase` | `UK2Node_CSharpMember`（Editor/Public/Mixin/K2Node_CSharpMember.h:15）+ CallCSharpFunction/CSharpProperty/CreateCSharpDelegate 四个节点 | 基类改名，签名/校验逻辑重写 |
| `FKCHandler_CSharpMemberCall` | `FKCHandler_CSharpMember`（Editor/Private/Mixin/FKCHandler_CSharpMember.cpp） | 重新实现（参数物化） |
| `UnrealCSharpBlueprintFunction`/`...Editor`/`UnrealCSharpWidgetBindingEditor` 三模块 | 不存在（HEAD 树无此目录；`.uplugin` 仅 7 个既有模块） | 代码落在既有模块 `UnrealCSharp(|Editor)/{Public,Private}/Mixin` |
| `ECSharpMixinMemberKind` / `GetMemberKind` | `ECSharpMixinMemberType`（UENUM enum class，ECSharpMixinMemberType.h:6-12）/ `GetMemberType` | 词汇统一 Type |
| `WithScriptDomain`（域未就绪即建域） | 删除；改为 `IsScriptDomainInitialized()` 前置门（K2Node_CSharpMember.cpp:447、FCSharpMixinEditorLibrary.cpp:10） | 不再被动初始化 .NET 域 |
| `BuildSignature` / `SignatureHash` 单闸门 | `MakeSignature` / `GetFunctionHash` + `GetFunctionLayoutHash` 双闸门 | 运行时按 FunctionHash+LayoutHash 双重拒绝 |
| `FCSharpMixinCallCache::FKey` / `FProxyKey` | `FCSharpMixinDelegateRegistry::FKey` / `FCSharpMixinDescriptorRegistry::FKey`（内嵌） | 不再撞引擎 `FKey` |
| `EWidgetBinding...`/`FCandidate`/`FCSharpMixinPinDescription` | 全部消失（无 widget binding）；`FCSharpMixinPinInfo`、`FCSharpMixinMemberNodeSpawnData`→`FCSharpMixinMemberNodeInfo` | 随能力/文件拆分消失 |

---

## 2. 主对账矩阵

> 状态口径：**已闭环**＝旧问题在 HEAD 已不存在/已修；**已换实现**＝旧形态在重写中消失且以另一种形态承载（注明替代形态）；**部分闭环**＝旧机制部分消除但残留可指认形态；**仍存在**＝旧结论在 HEAD 成立；**无法验证**＝静态无法判定（本表无）。
> 旧证据编号映射：B-XV-01→P0-2、B-XV-02→P0-3、B-XV-03→P0-4、B-XV-04→P0-5、B-XV-05→P0-6、B-XV-06→P0-7、B-BLD-01→P0-8、A-01→P1-11；B-XV-07、B-BLD-02 单列。

| 编号 | 原问题一句话 | 旧证据位置 | HEAD 状态 | HEAD 证据（file:line） | 备注 / 影响面 |
|---|---|---|---|---|---|
| P0-1 | runtime 模块无条件调用 `#if WITH_EDITOR` 的反射接口，UE 5.6 Game/打包 target 编译失败 | `00-汇总评审报告.md:38-68`；旧 `FCSharpMixinMember.cpp:295-311` | **已闭环** | runtime 仅调运行期 getter（`FReflectionRegistry.h:121/251/253/291`）；三个编辑器 getter 已限定在 `FReflectionRegistry.h:303-408`，唯一调用方为 editor 的 `FCSharpMixinEditorLibrary.cpp:45/52/57`；HEAD 5.6 Game target 实编 Succeeded（`Saved/Retest/b294/baseline.md:29-32`） | 构建/打包面。修复方式：编辑器元数据职责迁 `FCSharpMixinEditorLibrary`，runtime 只留解析/签名 |
| P0-2 | UE 5.0 无法编译：runtime public 头 `#include` 5.1+ UMG 扩展框架并对 `UWidgetBlueprintGeneratedClassExtension` 派生 UCLASS | `00-汇总评审报告.md:72-78`；B `B-crossversion-build-uht.md:315-329`；旧 `CSharpWidgetBinding.h:4,46-47` | **已换实现** | 旧文件/类型全部不在 HEAD：全仓 grep `WidgetBinding|PropertyBindingExtension|UWidgetBlueprintGeneratedClassExtension` = 0；`.uplugin:18-54` 只有 7 个既有模块；runtime `UnrealCSharp.Build.cs:43` UMG 为 private | 替代形态：C# 属性由 `K2Node_CSharpProperty`（Get/Set 节点）承载，**UMG 属性绑定能力未合入**（能力面收窄，非逐条修复） |
| P0-3 | `EX_BitFieldConst` 5.3 才有，5.0–5.2 直接 C2065 | `00-汇总评审报告.md:80-84`；B `B-crossversion-build-uht.md:331-343`；旧 `FCSharpMixinCallDescriptor.cpp:149` | **已闭环** | `FCSharpMixinDescriptor.cpp:508-510`（`#if UE_E_EXPR_TOKEN_EX_BIT_FIELD_CONST` 包 case）；宏 `UEVersion.h:104` = 5.3.0 | 版本兼容。旧版落 default（跳过语义可退化）；HEAD 5.0 实编未做（见 §6） |
| P0-4 | `InsertImplicitCastStatement` 3 参重载返回类型 5.0/5.1 不同，5.0 编译失败 | `00-汇总评审报告.md:86-90`；B `B-crossversion-build-uht.md:345-359`；旧 `FKCHandler_CSharpMemberCall.cpp:145-157` | **已闭环** | `FKCHandler_CSharpMember.cpp:95-104`（`#if UE_INSERT_IMPLICIT_CAST_STATEMENT_F_BP_TERMINAL` 返回 `FBPTerminal*`；`#else` 取 `Result->Key`）；宏 `UEVersion.h:90` = 5.1.0 | 版本兼容；同 P0-3，5.0 未实编 |
| P0-5 | `FAppStyle::GetBrush` 5.1 才有，既有门控未用，5.0 编译失败 | `00-汇总评审报告.md:92-96`；B `B-crossversion-build-uht.md:361-381`；旧 `FCSharpPropertyBindingExtension.cpp:119-121` | **已换实现** | 旧文件已不存在；全仓 `FAppStyle::GetBrush` 只剩基线既有调用（如 `FCSharpCompilerRunnable.cpp:466` 已在门控内）；新节点只用 `FAppStyle::GetAppStyleSetName` 且被 `UE_F_APP_STYLE_GET`（`UEVersion.h:64`=5.1）门控（`K2Node_CreateCSharpDelegate.cpp:61-66` 等） | 原调用点随 UMG 属性绑定文件删除而消失；新代码遵守门控惯例 |
| P0-6 | `IPropertyBindingExtension` 纯虚集只在 5.6 与实现匹配，5.1–5.5 编译失败 | `00-汇总评审报告.md:98-108`；B `B-crossversion-build-uht.md:383-405`；旧 `FCSharpPropertyBindingExtension.h:9-33` | **已换实现** | 全仓 grep `IPropertyBindingExtension` = 0；旧文件不存在；`UnrealCSharpEditor.Build.cs:52-73` 仍保留 UMGEditor 私有依赖但无对应实现 | 属性绑定扩展整体未合入；不再构成版本瓶颈，但能力缺失需产品侧确认 |
| P0-7 | 新增代码 0 处版本门控、无最低版本依据（违反 §7.1/§7.4） | `00-汇总评审报告.md:110-114`；B `B-crossversion-build-uht.md:407-414` | **部分闭环** | 门控已补：`UEVersion.h:90/92/104/108/216`，使用点 `FCSharpMixinMemberLibrary.cpp:19,467`、`FCSharpMixinDescriptor.cpp:85,421,508`、`K2Node_CreateCSharpDelegate.cpp:15,61`、`FCSharpMixinEditorListener.cpp:44,72,144`；**但**最低版本依据/声明仍缺：`UnrealCSharp.uplugin:18-54` 无 `EngineVersion`，`README.md:24` 仍写 "5.0 - 5.8"（详见 §4.1/§4.2） | 版本兼容/交付面。"0 门控"已消除；"最低版本依据 + 最低版本实编"未落地，且合入时丢了 03 报告声称的 `EngineVersion: 5.6.0` |
| P0-8 | 提交新增 3 模块未注册 .uplugin（功能代码从未编译），并夹带子模块指针升级 | `00-汇总评审报告.md:116-119`；B `B-crossversion-build-uht.md:418-424` | **已换实现** | 三模块在 HEAD 树不存在（`git ls-tree HEAD -- Source/UnrealCSharpBlueprintFunction*` 为空）；`.uplugin:18-54` 仅既有 7 模块；子模块 gitlink：`7bd5a67a` 与 HEAD 同为 `99e4263b`（bump 未合入）；代码落 `UnrealCSharp(|Editor)/{Public,Private}/Mixin` | 旧形态消失。仍存在**新形态的夹带改动**：`UnrealCSharp.cpp:13-30`（Game target 延迟 `FDynamicGenerator`）、`UnrealCSharpEditor.cpp:45-55`（5.8 单线程引用采集 scope）、FCSharpBind `MakeShared`/FCSharpFunctionRegister 拷贝构造、`Template/Game.props`；建议按 A-08 类目复评。工作树子模块被切到 `ee7d22f5`（脏，非 HEAD 内容） |
| P0-9 | SkipParams 默认分支把 nullptr 交给 Step：遇到"有返回值的表达式实参"断言/崩溃 | `00-汇总评审报告.md:123-132`；`r2-runtime.md:23-41`（R2-RT-01） | **部分闭环** | 编译期物化：`FCSharpMixinCompilerLibrary.cpp:28-49` 对**所有非引用实参**（含字面量）生成局部量+赋值，调用点 `FKCHandler_CSharpMember.cpp:131-132`；跳过路径改按 ParamCount：`FCSharpMixinDescriptor.cpp:398-415`；字面量/容器常量已按类型 Step：`FCSharpMixinDescriptor.cpp:457-527`（Scratch 128B 仍在 :517） | 主触发路径被封堵，但**兜底 `default: Step(Object,nullptr)` 仍在**（`FCSharpMixinDescriptor.cpp:523-525`）：非本 handler 编译/未来 opcode 仍可空指针写；无 PIE 验证（§6）。影响：运行时 |
| P1-1 | 签名哈希对容器元素类型失明（TArray<int> 与 TArray<FString> 同哈希） | `00-汇总评审报告.md:136-137`（C-R-C-02）；旧 `FCSharpMixinMember.cpp:442-461` | **已闭环** | `FCSharpMixinMemberLibrary.cpp:412-476` 递归 inner/element/key/value、Struct/Class/Interface/Byte/Enum/Delegate/Optional 身份+尺寸；`GetFunctionHash`:257-276、`GetFunctionLayoutHash`:278-310 | 运行时。外层 GetSize + 递归类型身份，容器元素可辨识 |
| P1-2 | 返回值属性构造失败被静默忽略 + 托管句柄泄漏 | `00-汇总评审报告.md:139-140`；旧 `FCSharpMixinMember.cpp:355-368`、`FManagedFunctionDescriptor.cpp:70-87` | **已闭环** | 返回值失败参与 `bSucceeded`：`FCSharpMixinMemberLibrary.cpp:185-189`；`FinishFunction`:384-409 失败即销毁并返回 nullptr；句柄无条件释放：`FManagedFunctionDescriptor.cpp:70-89`（`if (ReturnPropertyDescriptor) {...}` 之后 `:88` 仍 `GCHandle_Free`） | 运行时/内存 |
| P1-3 | delegate 路径不校验被绑定委托真实签名，布局不一致时按 C# 偏移越界读写 | `00-汇总评审报告.md:142-143`（C-R-C-04）；旧 `CSharpDelegateProxy.cpp:171-178` | **已闭环** | 运行期双闸门：`CSharpMixinDelegate.cpp:18-24`（FunctionHash 相等 + `LayoutHash!=0` + descriptor LayoutHash 相等）；编译期：`K2Node_CreateCSharpDelegate.cpp:201-232`（`IsSignatureCompatibleWith`+`GetFunctionLayoutHash` 比较）、`FKCHandler_CreateCSharpDelegate.cpp:35-52,152-153` 写入布局哈希字面量 | 运行时。替代形态=LayoutHash 闸门；旧"仅比 C# hash"已消除 |
| P1-4 | 所有跳过/失败路径不初始化 BP 返回值局部变量 | `00-汇总评审报告.md:145-146`（C-R-C-05） | **已闭环** | `SkipArguments`:398-415 → `SkipReturnArgument`:559-589（返回值槽位的变量读取 DestroyValue+Memzero）；失败路径 `DestroyReturnValue`:546-557 在 :147-159、:205-208 调用；返回槽位识别由 `FKCHandler_CSharpMember.cpp:65-71` 传入 bHasReturnValue | 运行时。残留：非变量形态的返回表达式只跳过不清零（:563-567），K2 常规路径不可达 |
| P1-5 | WithScriptDomain 让菜单/Details/编译等被动同步初始化 .NET 运行时 | `00-汇总评审报告.md:148-149`（D-F-D-003） | **已闭环** | `WithScriptDomain` 全仓 0 命中；入口先判 `IsScriptDomainInitialized`：`K2Node_CSharpMember.cpp:447`、`FCSharpMixinEditorLibrary.cpp:10`；菜单注册仅 `!IsRunningCommandlet`（`K2Node_CSharpMember.cpp:237`） | 编辑器。域未就绪时菜单隐藏/校验走 Note，不建域 |
| P1-6 | Ticker 内无事务直接 ReconstructNode 修改用户蓝图；无 PIE/commandlet 守卫 | `00-汇总评审报告.md:151-152`（D-F-D-004） | **部分闭环** | 编译前按 BP 重建钩子：`FCSharpMixinEditorListener.cpp:131-138,169-176`；全量刷新有 PIE/commandlet 守卫+IsValid 前置+事务+Modify：`FCSharpMixinEditorListener.cpp:276-314`（278/286/291-295/299/302）；模块仅在非 commandlet 建监听：`UnrealCSharpEditor.cpp:208-211` | 残留：仍用 `Node->ReconstructNode()`（:302）而非 `Schema->ReconstructNode`，未 `ClearCompilerMessage`/`NotifyGraphChanged`，orphan pin 防护缺失（r2-editor R2-E-002 未全采纳）；预编译路径无事务（按引擎编译语义可接受）。影响：编辑器/资产 |
| P1-7 | 签名变化被 Error 硬阻断，唯一修复入口是隐藏手动命令 | `00-汇总评审报告.md:154-155`（D-F-D-005） | **部分闭环** | `K2Node_CSharpMember.cpp:606-620`：编辑器内降为 Warning，仅 commandlet 仍 Error；编译前刷新钩子 `FCSharpMixinEditorListener.cpp:131-138` 降低阻断概率；域未就绪改 Note（:584-589） | **CreateEvent 节点仍 Error**：`K2Node_CreateCSharpDelegate.cpp:152-158` 无 commandlet/编辑器分支；commandlet 不建监听（`UnrealCSharpEditor.cpp:208`）→ cook 下若域 ready 且哈希过旧仍硬阻断。影响：编辑器/构建(cook) |
| P1-8 | RefreshBlueprintMember 在 Ticker 中强制 Deactivate/Activate 整域重载 | `00-汇总评审报告.md:157-158` | **部分闭环** | 不再无条件重载：`FCSharpMixinEditorListener.cpp:216-227` 仅 `CoreModule.IsOutdated()` 且非 PIE/编译中才 `Deactivate/Activate`；PIE 守卫 :210 | **03 报告声称"删除 Deactivate/Activate"与实际不符**（`03-实施与验证报告.md:80`）；重载仍由刷新监听器执行，且会再次广播 Active→下一 tick 再刷新（旧结论的环路仍在，但已条件化）。影响：编辑器/运行时状态分叉（域 ready 但 Core inactive 的风险降低） |
| P1-9 | G7 三项未过 + 公开面扩张（9 UE_LOG、5 断言、11+7 导出、5 公开依赖） | `00-汇总评审报告.md:160-161`；A `A-conventions-naming.md:464-505` | **部分闭环** | Mixin 四目录 grep `UE_LOG(|checkNoEntry|PURE_VIRTUAL|ensure(` = **0**；`UNREALCSHARPEDITOR_API` 全仓 = **0**；新增导出仅 6 个新类型（`FCSharpMixinMember.h:12`、`FCSharpMixinFunction.h:9`、`FCSharpMixinProperty.h:10`、`FCSharpMixinMemberLibrary.h:14`、`CSharpMixinFunctionLibrary.h:11`、`CSharpMixinDelegate.h:8`）；既有类型新导出仅保留 `FParamReflection.h:7`（必要）；editor 依赖回落 private（`UnrealCSharpEditor.Build.cs:25-32,52-73`） | 残留：6 个新 runtime 导出类型 + editor Mixin 头仍在 `Public/Mixin`（仅无导出宏）、未按 E2/E3 例外登记（A-02/A-03 已清、A-04 收窄未清零、A-08 新形态夹带见 P0-8）。影响：构建/公开面 |
| P1-10 | runtime 为 UMG 属性绑定把 UMG 由 private 升 public，依赖面扩散/版本瓶颈 | `00-汇总评审报告.md:163-164`；B `B-crossversion-build-uht.md:444-451` | **已闭环** | `UnrealCSharp.Build.cs:25-34` public 依赖仅 Core/Engine/CrossVersion/UnrealCSharpCore；`UMG` 在 private（:43）；该文件相对基线的 diff 为空（`git diff 7bd5a67a..HEAD -- Source/UnrealCSharp/UnrealCSharp.Build.cs` 无输出）；runtime public 头无 UMG（grep 0） | 版本/依赖面。注：private 依赖本身是基线既有，不属本功能新增 |
| P1-11 / A-01 | 越界改动 InputComponent 的 AddToRoot 无配对释放 | `00-汇总评审报告.md:166-167`；A `A-conventions-naming.md:432-460`；旧 `FRegisterInputComponentHelper.cpp:21-25` | **已闭环** | HEAD `FRegisterInputComponentHelper.cpp:15-22` 只 `NewObject`+加入 `DynamicBindingObjects`，无 `AddToRoot`；该文件相对基线 diff 为空 | 内存/越界改动面已回退 |
| P1-12 | StartupWidgetBindingEditor 在 cook 命令行也执行；启停不对称 | `00-汇总评审报告.md:169-170` | **已闭环** | `StartupWidgetBindingEditor` 全仓 0 命中（UMG 绑定删除）；模块启动对 commandlet 有守卫（`UnrealCSharpEditor.cpp:61,104,181`），Mixin 监听仅在 `!IsRunningCommandlet()` 创建（:208-211），`ShutdownModule` 对称 Reset（:226） | 编辑器/cook。替代形态：监听器生命周期由模块统一管理 |
| P1-13 | OverrideClassNames 过滤键与刷新触发键可能不一致（短名 vs `_C` 名） | `00-汇总评审报告.md:172-173`（D-F-D-006） | **已闭环** | 统一用对象 PathName：`FCSharpMixinEditorListener.cpp:31-33,121-129`（`Blueprint->GeneratedClass->GetPathName()` 与 `OverrideClassPaths` 比较）、:261-274（`FClassReflection::GetPathName()`）；`FindOwnerClass` 同源 PathName：`FCSharpMixinEditorLibrary.cpp:29-37` | 编辑器刷新命中率/同名类污染 |
| B-XV-07 | 实际支持区间收窄但 `.uplugin`/文档无任何版本下限声明（静默不兼容） | B `B-crossversion-build-uht.md:434-440`；旧 `UnrealCSharp.uplugin:1-61` | **仍存在** | `UnrealCSharp.uplugin:18-54` 无 `EngineVersion` 字段（全文 61 行）；`README.md:24` 仍写 "引擎版本：Unreal Engine 5.0 - Unreal Engine 5.8"；对比 `r2-editor.md:215` 曾记录"工作树已写 EngineVersion 5.6.0"→合入时丢失 | 版本兼容/交付。若产品仍要 5.0–5.8，需补最低版本依据+CI；若只支持 5.6，应恢复 `EngineVersion` 并改 README |
| B-BLD-02 | 6 处无消费方的新增导出宏（公开面污染） | B `B-crossversion-build-uht.md:426-432`；旧 6 文件 `*_API` 行 | **已闭环** | `FUnrealCSharpModuleDelegates.h:3`、`FFunctionDescriptor.h:6`、`FManagedFunctionDescriptor.h:5`、`FPropertyDescriptor.h:20` 均无 API 宏；且全量新增行 grep `^\+.*UNREALCSHARP(EDITOR)?_API` 仅命中 6 个新 Mixin 类型（无既有类型新增导出）；`FParamReflection.h:7` 保留导出（跨模块 new，评审已认定必要） | 公开面。对应旧 A-04 的"既有类型新导出"部分已回收 |

---

## 3. 补充矩阵：第二轮（r2）P0

| 编号 | 原问题一句话 | 旧证据位置 | HEAD 状态 | HEAD 证据（file:line） | 备注 / 影响面 |
|---|---|---|---|---|---|
| R2-RT-01 | SkipArguments 把 nullptr 传给 Step，字面量实参 → 空指针写 | `r2-runtime.md:23-41`；旧 `FCSharpMixinCallDescriptor.cpp:101-116` | **部分闭环** | 同 P0-9：物化 `FCSharpMixinCompilerLibrary.cpp:28-49`、`FKCHandler_CSharpMember.cpp:131-132`；字面量按类型 Step `FCSharpMixinDescriptor.cpp:457-527`；default 仍 null-Step :523-525 | 与 P0-9 同一残留面：触发路径被封堵，兜底未硬性禁止 |
| R2-E-001 | 自动刷新时序错误：重建在 BP 编译之后，运行期字节码仍带旧签名哈希 | `r2-editor.md:94-164` | **已闭环** | 编译前按 BP 重建：`FCSharpMixinEditorListener.cpp:131-138`（`GEditor->OnBlueprintPreCompile`，:169-176 注册）、`RefreshNodesInBlueprint`:316-329；全量刷新只做动作库/已激活域刷新（:229-252） | 编辑器。Ticker 保留但不再是修复签名的唯一路径；未做 PIE 用例验证（§6） |
| R2-E-002 | 刷新链路缺 PIE/生命周期守卫、无事务/undo、重建方式不符引擎先例 | `r2-editor.md:166-200` | **部分闭环** | PIE/commandlet 守卫 :278，`IsValid` 前置 :286，`FScopedTransaction`+`Blueprint->Modify` :291-299；但重建仍 `Node->ReconstructNode()` :302（非 `Schema->`）、无 `ClearCompilerMessage`/`NotifyGraphChanged`；PIE 判据用 `!GIsPlayInEditorWorld` :210（非 `GEditor->IsPlaySessionInProgress()`） | 编辑器/资产安全。资产标脏与 orphan pin 风险未完全消除 |
| R2-E-003 | 5.6 Game/Server target 无构建门禁，编辑器 API 漏进 runtime 无防线 | `r2-editor.md:202-216` | **部分闭环** | 代码面已修：见 P0-1；HEAD 5.6 Game target 实编 Succeeded（`baseline.md:29-32`）。**门禁未建**：仓库无构建矩阵脚本/CI（`.github` 仅 star-tracker），本目录未新增 `b40-build-matrix.ps1` | 构建面。同类回归仍只能在"有人记得跑 Game target"时发现 |

---

## 4. 仍存在 / 部分闭环逐条明细

### 4.1 B-XV-07【仍存在】版本下限声明缺失（版本兼容/交付）
- 事实：`UnrealCSharp.uplugin:18-54` 的 Modules 仅 7 个既有模块，全文 61 行无 `EngineVersion`；`README.md:24` 仍标 "Unreal Engine 5.0 - Unreal Engine 5.8"。
- 对比：`r2-editor.md:215` 明确记录评审期工作树".uplugin 已写 EngineVersion: 5.6.0"——该声明在 cbm1-clean 重写/合入过程中丢失（`git diff 7bd5a67a..HEAD -- UnrealCSharp.uplugin` 为空）。
- 为何重写后仍存在：重写只处理代码，没有同步插件清单/文档；03 报告第 5 节把"README 版本描述同步"列为未完成建议项（`03-实施与验证报告.md:116`），实际连 uplugin 字段也未落地。
- 影响面：版本兼容 + 交付。用户装到 5.0–5.5 工程时预期与实际支持区间可能不一致（反之若实际已不保证 5.0，则是静默不兼容）。
- 建议：二选一并写进交接：①恢复 `EngineVersion: 5.6.0` + 改 README；②保留 5.0–5.8 声明则补 §7.1 逐 API 最低版本依据与 5.0/5.6/5.8 实编点。

### 4.2 P0-7【部分闭环】版本门控已补，但"最低版本依据+最低版本实编"未落地（版本兼容/构建）
- 已消除：旧"4 个新目录 0 命中 UE_F_/UE_E_"已不成立——新代码使用 7 个门控：`UEVersion.h:64/90/92/104/108/216`，覆盖 `FAppStyle`/`InsertImplicitCastStatement`/`EX_BitFieldConst`/`MostRecentPropertyContainer`/`OptionalProperty`/`OnPostEngineInit getter`。
- 未消除：§7.1 要求"逐条给出最低支持版本依据"，§7.4 要求"最低版本真编一次"；HEAD 无 5.0–5.5 实编证据（`Saved/Retest/b294/b294-ue50.out` 为 2026-11-18 旧轮 cbm1 产物，1.5KB），也无版本依据台账随 PR 提交。
- 为何仍存在：重写把"UE 5.6 唯一目标"当默认前提，但既没有在清单/文档声明（见 4.1），也没有为保留的版本门控提供依据——门控成了"防御性代码"而非"合规证据"。
- 影响面：构建/版本兼容。若维持 README 的 5.0–5.8 承诺，本项与 B-XV-07 应合并为一条交付阻断。

### 4.3 P0-9【部分闭环】跳过路径主触发被封堵，兜底 null-Step 仍在（运行时）
- 已消除：旧"所有实参统一 Step(nullptr)"（r2-runtime 指出的字面量直写 RESULT_PARAM 崩溃面）已被两层处理：编译器把**所有非引用实参物化为局部变量**（`FCSharpMixinCompilerLibrary.cpp:34-46`），跳过侧再对字面量/容器常量按类型给临时存储（`FCSharpMixinDescriptor.cpp:457-521`）。
- 残留：`SkipExpression` 的 `default:` 仍执行 `InStack.Step(InStack.Object, nullptr)`（`FCSharpMixinDescriptor.cpp:523-525`）；对"需要返回值地址"的 opcode（EX_FinalFunction/EX_LocalFinalFunction/EX_VirtualFunction/EX_CallMath/EX_ArrayConst 等）语义不变，仍是断言/空指针写面。
- 触发条件已收窄为：不经过 `FKCHandler_CSharpMember` 的调用（引擎内联/其它 handler/历史资产/未来新增节点）或未来未覆盖 opcode；常规 K2 节点路径不可达。
- 为何重写后仍存在：重写选择"编译期物化"而不是"运行期兜底"；物化不变量跨文件（editor handler ↔ runtime descriptor），无断言/契约文档，回归时易被破坏。
- 影响面：运行时（编辑器断言 / Shipping 空指针写）。建议：default 分支加 `ensureAlwaysMsgf` + 不 Step 兜底（r2-runtime:37 建议），或在 descriptor 侧断言实参必为 lvalue。

### 4.4 P1-6【部分闭环】自动改图有事务/守卫，但重建方式未完全对齐引擎先例（编辑器/资产）
- 已消除：无守卫全量 Ticker 重建（旧 `UnrealCSharpEditor.cpp:677-709`）：现在全量刷新有 `!GIsPlayInEditorWorld && !IsRunningCommandlet`（`FCSharpMixinEditorListener.cpp:278`）、`IsValid` 前置（:286）、`FScopedTransaction`+`Blueprint->Modify`（:291-299）、编译前按 BP 重建（:131-138）。
- 残留：重建仍调用 `Node->ReconstructNode()`（:302），未用 `Schema->ReconstructNode(*Node)`；未 `ClearCompilerMessage()`（节点错误角标不消）、未 `NotifyGraphChanged()`（图面板不刷新）、未处理 orphan pin 保存（r2-editor R2-E-002 第 3 点）。
- 为何仍存在：重写采纳了 r2 的"编译前重建+事务"大方向，但把"重建三步走"简化成直接调 Node 方法；没有实机 undo/orphan 用例驱动，缺口未暴露。
- 影响面：编辑器/资产（undo 语义、资产标脏、pin 膨胀）。建议按 r2-editor:150-153 的三步走补齐。

### 4.5 P1-7【部分闭环】K2 节点降 Warning，CreateEvent 仍 Error（编辑器/构建-cook）
- 已消除：`UK2Node_CSharpMember::ValidateSignature` 编辑器内签名不符降为 Warning（`K2Node_CSharpMember.cpp:606-620`），域未就绪改 Note（:584-589）；并有编译前刷新钩子（`FCSharpMixinEditorListener.cpp:131-138`）。
- 残留：`UK2Node_CreateCSharpDelegate::ValidateSignature` 签名不符仍直接 `MessageLog.Error`（`K2Node_CreateCSharpDelegate.cpp:152-158`），无 commandlet/编辑器分支；而 commandlet 下监听器不创建（`UnrealCSharpEditor.cpp:208-211`），cook 若 C# 域 ready 且节点缓存哈希过期，错误无法被"编译前刷新"消化。
- 为何仍存在：重写时只改了 K2Node_CSharpMember 一处校验策略，CreateEvent 节点沿用了旧 Error 写法；03 报告只笼统写"K2 签名变化降 Warning"（`03-实施与验证报告.md:82`），未覆盖 CreateEvent。
- 影响面：编辑器/cook 阻断（升级 C# 后批量编译）。建议 CreateEvent 与基类统一策略（编辑器 Warning + 运行时 LayoutHash 兜底），commandlet 保留 Error 前先跑预编译刷新。

### 4.6 P1-8【部分闭环】整域重载由刷新监听器执行，03 报告声称已删与 HEAD 不符（编辑器/运行时）
- HEAD 事实：`FCSharpMixinEditorListener::Refresh` 在 `CoreModule.IsOutdated()` 且非 PIE/编译中时执行 `CoreModule.Deactivate(); CoreModule.Activate();`（`FCSharpMixinEditorListener.cpp:216-227`）。
- 与评审差异：旧 P1-8 指"Ticker 中强制重载、与既有重载路径重复、广播 Active 引发下一 tick 再刷新"；HEAD 已把"无条件"改为"仅 Outdated"，并加 PIE/编译守卫——但"由刷新监听器重载域 + 广播 Active 回流"的环路仍在。
- 与 03 报告冲突：`03-实施与验证报告.md:80` 写"删除 RefreshMixin 中的 Deactivate/Activate；Outdated/未加载或 PIE 时直接跳过刷新"，与 HEAD 代码不符（报告与代码错位本身应登记）。
- 影响面：编辑器/运行时状态（域 ready 但 Core inactive 的分叉风险已降低但未消除；重载时机仍由节点刷新驱动而非编译/激活主路径）。建议：把重载交回 `FCSharpCompilerRunnable`/`FEngineListener` 既有路径，监听器只重新解析签名。

### 4.7 P1-9【部分闭环】G7 日志/断言清零，但公开 API/头文件面仍扩张（构建/公开面）
- 已消除：Mixin 四目录 `UE_LOG(/checkNoEntry/PURE_VIRTUAL/ensure(` = 0；`UNREALCSHARPEDITOR_API` = 0；editor 模块公共依赖只剩 Core/UnrealEd（`UnrealCSharpEditor.Build.cs:25-32`），BlueprintGraph/UMG/UMGEditor 回落 private（:52-73）；6 处既有类型新导出已回收，仅留必要的 `FParamReflection.h:7`。
- 残留：新增 6 个 `UNREALCSHARP_API` runtime 类型（`FCSharpMixinMember.h:12` 等，全部在 Public/Mixin），editor 的 10 个头也仍在 `Public/Mixin`（无导出宏，实际不可跨模块链接，但 include 面暴露）；未按 G7 E2/E3 例外在报告/台账登记"为什么必须公开"。
- 为何仍存在：重写目标是"内收 Private"，但 UHT/模块 include 限制下部分头只能留在 Public；登记流程没有随代码落地。
- 影响面：构建/公开 API（ABI 面扩大、后续改名成本）。建议：在 B-294 审计报告中登记这 6 个导出类型的 E2 例外理由，或把纯实现类改回 Private。

---

## 5. 状态统计

| 维度 | 已闭环 | 已换实现 | 部分闭环 | 仍存在 | 无法验证 |
|---|---|---|---|---|---|
| 运行时（P0-1/9、P1-1/2/3/4） | 5 | 0 | 1 | 0 | 0 |
| 编辑器（P1-5/6/7/8/12/13） | 3 | 0 | 3 | 0 | 0 |
| 构建/公开面（P0-2/3/4/5/6/7/8、P1-9/10、B-BLD-02） | 4 | 4 | 2 | 0 | 0 |
| 版本/交付（B-XV-07） | 0 | 0 | 0 | 1 | 0 |
| 越界/内存（P1-11/A-01） | 1 | 0 | 0 | 0 | 0 |
| 第二轮补充（R2-*） | 1 | 0 | 3 | 0 | 0 |
| **合计** | **14** | **4** | **9** | **1** | **0** |

- 主矩阵仍存在条目数：**1**（B-XV-07）。
- 未完全闭合条目数（仍存在+部分闭环）：主矩阵 **7**、含补充 **10**。

---

## 6. 未验证清单（含原因）

1. **HEAD UE 5.8 实编**：`Saved/Retest/b294/build-58.log` 仅 156B 且不可作为文本读取，未取得 Result；5.8 兼容（P0-5/P0-6 相关面虽已删除，但 `UE_F_REFERENCER_FINDER_ALLOW_PARALLEL_COLLECTION` 等新面）静态可判、无实编。
2. **HEAD UE 5.0–5.5 实编**：无。`b294-ue50.out` 为 2026-11-18 旧轮（cbm1 2a6789de）产物；P0-3/P0-4 的"旧版可编"仅为门控静态判定（Macro 档位来自 33 tag 扫描，见 B 报告）。
3. **P0-9/R2-RT-01 与 P1-4 的运行时行为**：未做 PIE/蓝图用例（约束禁止运行编辑器）；"物化后跳过路径只遇 lvalue"是静态推断，缺少运行时断言证据。
4. **FCSharpMixinFunctionRegistry 的实际消费者**：`FCSharpMixinFunctionRegistry.cpp:191-204/266-293/304-336` 会在 override 类上注入/改写 UFunction（含 `get_` 属性访问器）并设 native thunk `exec`；全仓仅自引用（grep 无外部引用），而 PR 提交说明称已"Replace injected UFunctions with K2 nodes"。这些注入函数是否被引擎/蓝图资产实际调用、是否属残留设计冲突，静态无法判定——**建议审计库按"新增风险观察项"复核**。
5. **旧分支 cbm1 2a6789de 未 checkout**（只读约束）：旧证据位置全部取自 `Saved/MixinReview/` 报告行号，未在旧树逐行复核；但已用 HEAD 现状与本报告引用行核对新证据。
6. **子模块状态**：HEAD gitlink `99e4263b` 与 `7bd5a67a` 相同（bump 未合入）；工作树子模块被切到 `ee7d22f5`（脏，见 `Saved/Retest/b294/submodule-state.txt:1`），不影响 HEAD 判定，但复跑 5.6 前需保持"5.5 分支（net8.0）"状态（`baseline.md:13,20`）。
7. **未逐条读取的次要文档**：`Saved/MixinReview/04-改动手动整理指南.md`、`05-声明定义与成员顺序核对.md`、`06-成员信息类型拆分.md`、`07-类型定义规范核对.md`、`08-Mixin类清单与职责.md`、`09-命名与文件内辅助函数整理.md`（结构/进度类，未含 P0/P1 条目）；`10-单出口改造进度.md`、`11-单出口遗漏复核.md` 已读，其"单出口"结论属实现过程记录，未作为评审问题入矩阵。
8. **同轮 5.6 实编日志归属**：`build-56-editor.log`/`build-56-game.log` 由同轮其它装置/成员生成（`baseline.md:15-32`），本报告未亲自复跑构建，仅引用其 Result 行。

---

## 附：HEAD 证据采集方式（只读，可复核）

- 快照：`git log -1` = `cee9fbbb`（2026-12-10 19:50:29 +0800，Merge PR #599）；`git status --porcelain` 仅 `M Source/SourceCodeGenerator`（子模块，见 §6.6）。
- 变更面：`git diff --name-status 7bd5a67a..HEAD` = 69 files/+5212/-35（含 Mixin 全量 + 非 Mixin 夹带项）。
- 合并树核对：`git diff --stat 83b9c009..8d9b9df7` = 5 files/+133（与任务背景一致）；`git diff --stat 8d9b9df7..HEAD` = Template/Game.props 2 行。
- 旧形态存在性：`git ls-tree -r --name-only HEAD -- Source/UnrealCSharpBlueprintFunction*` 空；`git ls-tree 7bd5a67a/HEAD Source/SourceCodeGenerator` 均为 `99e4263b`。
- 代码证据：全部用 read/grep 工具直接读工作树（= HEAD），行号为本报告引用行；缺省性结论用 `grep(pattern, Source/.../Mixin)` = 0 命中表达。


## 附录 C：机械盘点（范围 / §7 门控候选 / §8 装置读数 / G7）

> 只读盘点：未修改插件仓任何文件；未运行 UE/UBT/dotnet build。本文件 = 本轮唯一写入。
> 时间：2026-12-11。插件仓 HEAD = cee9fbbb（develop）。引擎仓 = D:/file/UnrealEngine/Release（工作树 HEAD 3eff6772 = tag 5.9.0-release）。

## 0. 方法与边界

- 装置：`Saved/Retest/b29-xversion-lint.ps1`（Symbol/Access/Syntax）、`Saved/Retest/b30-style-lint.ps1`（-Base/-Target）。
- 装置自检（先做，确认口径）：`-Mode Symbol -Path Engine/Source/Runtime/UMG/Public/Blueprint/UserWidget.h -Symbol void UpdateCanTick` ⇒ 首个 tag 报 5.0.0、5.0.0–5.0.3 行 1440、5.1.0 行 238。该样本正是 §7.1 步 1 的陷阱：符号存在≠可调用（5.0–5.0.3 为 private）⇒ 本报告对可调用面一律补 Access 读数。
- 引擎 tag 数与规范 §7.3 记述不一致：本机实测 **34 个** release tag（5.0.0 … 5.8.4、5.9.0），规范写 32 个（5.0.0–5.8.3）。⇒ “首个 tag”可能落在 5.8.4/5.9.0（插件声明支持区间 5.0–5.8 之外，仅作区间外参照）。
- 未跑编译/实编；§7 步 2（值类别/重载/形参位置）仅对 G1 取证，步 3（处置）不属本任务。

## 1. 范围盘点

### 1.1 提交与工作树

| 项 | 读数 |
|---|---|
| 插件 HEAD | cee9fbbb（2026-12-10，Merge PR #599：P1 = 8d9b9df7，P2 = f1ea7490） |
| 基线 | 7bd5a67a（2026-11-18） |
| 区间提交 | f1ea7490（2026-11-20，Template Game Props AfterBuildPublish Cycle Guard）→ 8d9b9df7（2026-12-08，Mixin #600）→ cee9fbbb（merge） |
| 合并增量 | cee9fbbb 相对 8d9b9df7 仅 Template/Game.props（+2/−2），即 f1ea7490 并入 |
| 工作树 | 唯一非干净项：Source/SourceCodeGenerator 子模块（gitlink 160000 仍 99e4263b，工作树 EE7D22F5/heads-5.5）；区间内该 gitlink 未变，非本轮提交内容 |

### 1.2 区间总量（7bd5a67a..cee9fbbb）

| 指标 | 读数 |
|---|---|
| 变更文件 | 69（A=45 / M=24 / D=0） |
| 新增行 | +5212 |
| 删除行 | −35 |
| 新增文件行数小计 | 4959 |
| 修改文件新增行小计 | 253 |
| 任务书口径 | 任务书写“45 新增/23 修改”= **仅 8d9b9df7 单提交**（68 文件）；区间多出的第 24 个修改文件 = f1ea7490 的 Template/Game.props（+2/−2）⇒ 区间实为 45 A + 24 M = 69 文件 / +5212 −35 |

### 1.3 按模块汇总

| 模块 | 文件数 | + | − |
|---|---|---|---|
| Core UnrealCSharpCore | 11 | +151 | −2 |
| 构建/源生成 ScriptCodeGenerator | 1 | +15 | −1 |
| 模板 | 1 | +2 | −2 |
| 编辑器 UnrealCSharpEditor | 23 | +2400 | −9 |
| 跨版本 CrossVersion | 1 | +8 | −0 |
| 运行时 UnrealCSharp | 32 | +2636 | −21 |
| 合计 | 69 | +5212 | −35 |

### 1.4 新增文件（45 个）

| # | 路径 | 行数 | 模块 |
|---|---|---|---|
| 1 | Source/UnrealCSharp/Private/Mixin/CSharpMixinDelegate.cpp | 51 | 运行时 UnrealCSharp |
| 2 | Source/UnrealCSharp/Private/Mixin/CSharpMixinFunctionLibrary.cpp | 108 | 运行时 UnrealCSharp |
| 3 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinDelegateRegistry.cpp | 106 | 运行时 UnrealCSharp |
| 4 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp | 150 | 运行时 UnrealCSharp |
| 5 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunction.cpp | 40 | 运行时 UnrealCSharp |
| 6 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunctionRegistry.cpp | 336 | 运行时 UnrealCSharp |
| 7 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMember.cpp | 35 | 运行时 UnrealCSharp |
| 8 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp | 552 | 运行时 UnrealCSharp |
| 9 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinProperty.cpp | 37 | 运行时 UnrealCSharp |
| 10 | Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp | 590 | 运行时 UnrealCSharp |
| 11 | Source/UnrealCSharp/Public/Macro/MixinMacro.h | 7 | 运行时 UnrealCSharp |
| 12 | Source/UnrealCSharp/Public/Mixin/CSharpMixinDelegate.h | 37 | 运行时 UnrealCSharp |
| 13 | Source/UnrealCSharp/Public/Mixin/CSharpMixinFunctionLibrary.h | 49 | 运行时 UnrealCSharp |
| 14 | Source/UnrealCSharp/Public/Mixin/ECSharpMixinMemberType.h | 12 | 运行时 UnrealCSharp |
| 15 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinDelegateRegistry.h | 57 | 运行时 UnrealCSharp |
| 16 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinDescriptorRegistry.h | 65 | 运行时 UnrealCSharp |
| 17 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunction.h | 30 | 运行时 UnrealCSharp |
| 18 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunctionRegistry.h | 67 | 运行时 UnrealCSharp |
| 19 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinMember.h | 44 | 运行时 UnrealCSharp |
| 20 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinMemberLibrary.h | 76 | 运行时 UnrealCSharp |
| 21 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinProperty.h | 32 | 运行时 UnrealCSharp |
| 22 | Source/UnrealCSharp/Public/Reflection/Function/FCSharpMixinDescriptor.h | 53 | 运行时 UnrealCSharp |
| 23 | Source/UnrealCSharpCore/Private/Common/FRuntimeFunctionRegistry.cpp | 24 | Core UnrealCSharpCore |
| 24 | Source/UnrealCSharpCore/Public/Common/FRuntimeFunctionRegistry.h | 21 | Core UnrealCSharpCore |
| 25 | Source/UnrealCSharpCore/Public/Common/TConsoleVariableScope.h | 82 | Core UnrealCSharpCore |
| 26 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinCompilerLibrary.cpp | 49 | 编辑器 UnrealCSharpEditor |
| 27 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorLibrary.cpp | 70 | 编辑器 UnrealCSharpEditor |
| 28 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorListener.cpp | 331 | 编辑器 UnrealCSharpEditor |
| 29 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp | 214 | 编辑器 UnrealCSharpEditor |
| 30 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp | 170 | 编辑器 UnrealCSharpEditor |
| 31 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp | 669 | 编辑器 UnrealCSharpEditor |
| 32 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpProperty.cpp | 85 | 编辑器 UnrealCSharpEditor |
| 33 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CallCSharpFunction.cpp | 51 | 编辑器 UnrealCSharpEditor |
| 34 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp | 244 | 编辑器 UnrealCSharpEditor |
| 35 | Source/UnrealCSharpEditor/Public/Mixin/CSharpMixinPinInfo.h | 34 | 编辑器 UnrealCSharpEditor |
| 36 | Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinCompilerLibrary.h | 18 | 编辑器 UnrealCSharpEditor |
| 37 | Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinEditorLibrary.h | 24 | 编辑器 UnrealCSharpEditor |
| 38 | Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinEditorListener.h | 66 | 编辑器 UnrealCSharpEditor |
| 39 | Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinMemberNodeInfo.h | 23 | 编辑器 UnrealCSharpEditor |
| 40 | Source/UnrealCSharpEditor/Public/Mixin/FKCHandler_CSharpMember.h | 15 | 编辑器 UnrealCSharpEditor |
| 41 | Source/UnrealCSharpEditor/Public/Mixin/FKCHandler_CreateCSharpDelegate.h | 19 | 编辑器 UnrealCSharpEditor |
| 42 | Source/UnrealCSharpEditor/Public/Mixin/K2Node_CSharpMember.h | 113 | 编辑器 UnrealCSharpEditor |
| 43 | Source/UnrealCSharpEditor/Public/Mixin/K2Node_CSharpProperty.h | 33 | 编辑器 UnrealCSharpEditor |
| 44 | Source/UnrealCSharpEditor/Public/Mixin/K2Node_CallCSharpFunction.h | 20 | 编辑器 UnrealCSharpEditor |
| 45 | Source/UnrealCSharpEditor/Public/Mixin/K2Node_CreateCSharpDelegate.h | 50 | 编辑器 UnrealCSharpEditor |

### 1.5 修改文件（24 个）

| # | 路径 | +/− | 模块 |
|---|---|---|---|
| 1 | Source/CrossVersion/Public/UEVersion.h | +8/−0 | 跨版本 CrossVersion |
| 2 | Source/ScriptCodeGenerator/Private/FGeneratorCore.cpp | +15/−1 | 构建/源生成 ScriptCodeGenerator |
| 3 | Source/UnrealCSharp/Private/Delegate/FUnrealCSharpDelegates.cpp | +7/−0 | 运行时 UnrealCSharp |
| 4 | Source/UnrealCSharp/Private/Reflection/Function/FCSharpFunctionRegister.cpp | +20/−0 | 运行时 UnrealCSharp |
| 5 | Source/UnrealCSharp/Private/Reflection/Function/FManagedFunctionDescriptor.cpp | +11/−9 | 运行时 UnrealCSharp |
| 6 | Source/UnrealCSharp/Private/Registry/FCSharpBind.cpp | +6/−6 | 运行时 UnrealCSharp |
| 7 | Source/UnrealCSharp/Private/UnrealCSharp.cpp | +46/−3 | 运行时 UnrealCSharp |
| 8 | Source/UnrealCSharp/Public/Delegate/FUnrealCSharpModuleDelegates.h | +4/−0 | 运行时 UnrealCSharp |
| 9 | Source/UnrealCSharp/Public/Reflection/Function/FCSharpFunctionRegister.h | +1/−1 | 运行时 UnrealCSharp |
| 10 | Source/UnrealCSharp/Public/Registry/FClassRegistry.h | +1/−1 | 运行时 UnrealCSharp |
| 11 | Source/UnrealCSharp/Public/Registry/FClassRegistry.inl | +1/−1 | 运行时 UnrealCSharp |
| 12 | Source/UnrealCSharp/Public/UnrealCSharp.h | +5/−0 | 运行时 UnrealCSharp |
| 13 | Source/UnrealCSharpCore/Private/Delegate/FUnrealCSharpCoreModuleDelegates.cpp | +2/−0 | Core UnrealCSharpCore |
| 14 | Source/UnrealCSharpCore/Private/Dynamic/FDynamicGenerator.cpp | +3/−0 | Core UnrealCSharpCore |
| 15 | Source/UnrealCSharpCore/Private/Dynamic/FDynamicGeneratorCore.cpp | +1/−1 | Core UnrealCSharpCore |
| 16 | Source/UnrealCSharpCore/Private/Reflection/FReflectionRegistry.cpp | +7/−0 | Core UnrealCSharpCore |
| 17 | Source/UnrealCSharpCore/Public/CoreMacro/ClassMacro.h | +2/−0 | Core UnrealCSharpCore |
| 18 | Source/UnrealCSharpCore/Public/Delegate/FUnrealCSharpCoreModuleDelegates.h | +4/−0 | Core UnrealCSharpCore |
| 19 | Source/UnrealCSharpCore/Public/Reflection/FParamReflection.h | +1/−1 | Core UnrealCSharpCore |
| 20 | Source/UnrealCSharpCore/Public/Reflection/FReflectionRegistry.h | +4/−0 | Core UnrealCSharpCore |
| 21 | Source/UnrealCSharpEditor/Private/UnrealCSharpEditor.cpp | +76/−5 | 编辑器 UnrealCSharpEditor |
| 22 | Source/UnrealCSharpEditor/Public/UnrealCSharpEditor.h | +19/−1 | 编辑器 UnrealCSharpEditor |
| 23 | Source/UnrealCSharpEditor/UnrealCSharpEditor.Build.cs | +7/−3 | 编辑器 UnrealCSharpEditor |
| 24 | Template/Game.props | +2/−2 | 模板 |

## 2. §7 门控候选

### 2.1 引擎 tag 装置原始读数（b29-xversion-lint）

| # | 查询路径（引擎仓相对） | 符号 | 模式 | 装置 result 读数 |
|---|---|---|---|---|
| Q1 | Engine/Source/Editor/KismetCompiler/Public/KismetCastingUtils.h | InsertImplicitCastStatement | Access | 5.0.0 起存在（5.0.0 行 46 / 5.1.0 行 40；namespace 自由函数 ⇒ access 为问号、可见性不适用）；**5.0 返回 TOptional<TPair<FBPTerminal*, EKismetCompiledStatementType>>，5.1 起返回 FBPTerminal*** |
| Q2 | Engine/Source/Runtime/CoreUObject/Public/UObject/Stack.h | MostRecentPropertyContainer | Access | **FIRST FOUND 5.1.0**，access=public（5.1.0 行 113 → 5.8.4 行 124；5.9.0 行 129 仍存在） |
| Q3 | Engine/Source/Runtime/CoreUObject/Public/UObject/Script.h | EX_BitFieldConst | Symbol | **FIRST FOUND 5.3.0**（行 204；5.9.0 行 214） |
| Q4 | Engine/Source/Runtime/CoreUObject/Private/UObject/ReferencerFinder.cpp | AllowParallelCollection | Symbol | **FIRST FOUND 5.0.0**（行 51，全部 34 tag 命中；5.8.0 起同文件新增 GUObjectRegistrationComplete / NotifyRegistrationComplete） |
| Q5 | Engine/Source/Runtime/Core/Public/Misc/CoreDelegates.h | GetOnPostEngineInit | Access | **FIRST FOUND 5.8.0**，access=public（行 237） |
| Q6 | Engine/Source/Runtime/SlateCore/Public/Styling/AppStyle.h | GetAppStyleSetName | Access | **5.0.0 起存在**，access=public（5.0.0 行 30 / 5.9.0 行 31） |
| Q7 | Engine/Source/Editor/UnrealEd/Public/Kismet2/BlueprintEditorUtils.h | FindFirstCompilerRelevantLinkedPin | Access | **5.0.0 起存在**，access=public（5.0.0 行 724 → 5.9.0 行 740） |
| Q8 | Engine/Source/Editor/BlueprintGraph/Public/BlueprintActionDatabase.h | TryGet | Access | **5.0.0 起存在**，access=public（5.0.0 行 48 → 5.9.0 行 70） |
| Q9 | Engine/Source/Editor/BlueprintGraph/Classes/K2Node.h | GetIconAndTint | Access | **NOT FOUND in any scanned release tag**（该路径全 tag 未命中；工作树 5.9 在 Classes/ 下而 tag 内路径不同）⇒ 未取得，待查 |

补充 floor check（git show/git grep，非 32-tag 扫描）：

- FFrame 成员（5.0.0 的 UObject/Stack.h）：MostRecentPropertyAddress 命中 7 次、StepCompiledIn 7 次、ReadObject 5 次、ReadInt 2 次、Step( 4 次；**MostRecentPropertyContainer = 0 次**（与 Q2 的 5.1.0 起点一致）。
- EExprToken（5.0.0 的 UObject/Script.h）：代码使用的 30 个 EX_* 值（EX_StructConst … EX_TransformConst、EX_PropertyConst、EX_SkipOffsetConst、EX_NoInterface 等）在 5.0.0 全部存在、0 缺失；唯一例外 EX_BitFieldConst（Q3=5.3.0，已门控）。
- TAlignedHeapAllocator：git grep 5.0.0-release 命中 Core/Public/Containers/ContainerAllocationPolicies.h ⇒ 5.0 起存在。
- FFieldPath：git grep struct FFieldPath 5.0.0-release 命中 CoreUObject/Public/UObject/UObjectGlobals.h 等 ⇒ 5.0 起存在。

### 2.2 门控候选表（新增/修改代码中的引擎接口/类型/枚举/宏）

| # | 符号 | HEAD 调用点（file:line） | 首个 tag | 可见性 | 现有门控 | 判定/备注 |
|---|---|---|---|---|---|---|
| G1 | UE::KismetCompiler::CastingUtils::InsertImplicitCastStatement（返回类型变更） | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:96（门控内）/ :99（#else 旧分支） | 5.0.0 存在；**返回类型 5.1.0 变更**（Q1） | namespace 函数，不适用 | **有**：新增宏 UE_INSERT_IMPLICIT_CAST_STATEMENT_F_BP_TERMINAL = UE_VERSION_START(5,1,0)（UEVersion.h:90） | PASS：门控必要且起点正确；两分支完整（旧支取 Result->Key） |
| G2 | FFrame::MostRecentPropertyContainer | Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:86、:422 | **5.1.0**（Q2） | public | **有**：新增宏 UE_F_FRAME_MOST_RECENT_PROPERTY_CONTAINER = 5.1.0（UEVersion.h:92） | PASS：起点 = 实测首 tag；5.0 无该成员（floor 0 次） |
| G3 | EX_BitFieldConst（EExprToken） | Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:509 | **5.3.0**（Q3） | 枚举值，不适用 | **有**：新增宏 UE_E_EXPR_TOKEN_EX_BIT_FIELD_CONST = 5.3.0（UEVersion.h:104） | PASS：起点 = 实测首 tag；switch-case 缺省落 default，旧版可编（行为差异未评估） |
| G4 | 控制台变量 ref.AllowParallelCollection（并行引用收集开关） | Source/UnrealCSharpEditor/Private/UnrealCSharpEditor.cpp:45/53/296/452、Public/UnrealCSharpEditor.h:34/71；经 TConsoleVariableScope（FindConsoleVariable + Set(0)）落地 | **5.0.0**（Q4；cvar 自 5.0 起存在且默认 1） | 不适用（cvar 名字符串） | **有**：新增宏 UE_F_REFERENCER_FINDER_ALLOW_PARALLEL_COLLECTION = 5.8.0（UEVersion.h:222） | ⚠ **偏差：支持起点依据不成立** —— 符号/cvar 并非 5.8 才出现；5.8.0 的真实差异是 ReferencerFinder.cpp 新增 GUObjectRegistrationComplete / FReferencerFinder::NotifyRegistrationComplete（行为变化）。门控本身保守（仅 ≥5.8 生效，旧版不改行为），但宏依据应按“5.8 行为变化门控”记档 |
| G5 | FCoreDelegates::GetOnPostEngineInit() | Source/UnrealCSharp/Private/UnrealCSharp.cpp:22/36/84；Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorListener.cpp:45/73/145；Source/UnrealCSharpEditor/Private/UnrealCSharpEditor.cpp:97/269 | **5.8.0**（Q5） | public | **有**：既有宏 UE_F_CORE_DELEGATES_GET_ON_POST_ENGINE_INIT = 5.8.0（UEVersion.h:216，非本轮新增） | PASS：起点 = 实测 |
| G6 | FAppStyle::GetAppStyleSetName() | K2Node_CSharpProperty.cpp:41、K2Node_CallCSharpFunction.cpp:34、K2Node_CreateCSharpDelegate.cpp:62（#if UE_F_APP_STYLE_GET 侧）；旧支 FEditorStyle::GetStyleSetName() | **5.0.0**（Q6） | public | **有**：既有宏 UE_F_APP_STYLE_GET = 5.1.0（非本轮新增） | PASS（保守：符号 5.0 已有，宏放 5.1 仅多走 #else，不产生旧版缺符号） |
| G7 | FBlueprintEditorUtils::FindFirstCompilerRelevantLinkedPin | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:195 | **5.0.0**（Q7） | public | 无 | PASS：5.0 起可调用，无需门控 |
| G8 | FBlueprintActionDatabase::TryGet() / RefreshClassActions(UClass*) | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorListener.cpp:237（TryGet）、:239/:241/:243（RefreshClassActions） | TryGet **5.0.0**（Q8）；RefreshClassActions 未单独查 | public | 无 | PASS（TryGet）；RefreshClassActions 未取证（4.x 既有 API，待查） |
| G9 | UK2Node::GetIconAndTint(FLinearColor&) 覆写 | K2Node_CSharpProperty.h:17、K2Node_CallCSharpFunction.h:15、K2Node_CreateCSharpDelegate.h:19 | **未取得**（Q9 路径全 tag 未命中） | 未取得 | 无 | 未覆盖/待查：引擎中 UK2Node_CallFunction 等自 4.x 起覆写同名虚函数、BlueprintNodeSpawner.cpp 直接调用 NodeTemplate->GetIconAndTint(...)，高置信 5.0 起存在，但未取证 |
| G10 | FFrame 成员组：MostRecentPropertyAddress / StepCompiledIn<FProperty> / Step / ReadObject / ReadInt / Code / Object | FCSharpMixinDescriptor.cpp:79,83,93,95,114,118,124,135,147,151,400,406,411,419,425,433,435,448,462,470,478,486,519,524 | 5.0.0 起（Stack.h floor check） | public（成员） | 仅 MostRecentPropertyContainer 有门控（G2） | PASS（floor check）；成员级精确签名（Step 重载）未逐条核对 |
| G11 | EExprToken 组（30 个使用值：EX_StructConst … EX_TransformConst、EX_PropertyConst、EX_SkipOffsetConst、EX_NoInterface 等） | FCSharpMixinDescriptor.cpp:427-515 | 5.0.0 起（Script.h floor check，0 缺失） | 枚举值 | 仅 EX_BitFieldConst 有门控（G3） | PASS（floor check） |
| G12 | FEdGraphUtilities::GetNetFromPin | FKCHandler_CSharpMember.cpp:46、:78；FKCHandler_CreateCSharpDelegate.cpp:120 | 未查 | 未取得 | 无 | 未覆盖/待查（4.x 既有 API） |
| G13 | FKismetFunctionContext：NetMap、NetNameMap、AppendStatementForNode、CreateLocalTerminalFromPinAutoChooseScope、MessageLog | FKCHandler_CSharpMember.cpp:28/34/39/46/86/110/124/149/169/206-209 | 未查 | 未取得 | 无 | 未覆盖/待查 |
| G14 | FKismetCompilerContext：GetSchema、SpawnIntermediateNode<T>、MovePinLinksToIntermediate | K2Node_CSharpMember.cpp:167/185/210/218；FKCHandler_CSharpMember.cpp:179 | 未查 | 未取得 | 无 | 未覆盖/待查（4.x 既有） |
| G15 | UBlueprintNodeSpawner::Create / FCustomizeNodeDelegate::CreateStatic / DefaultMenuSignature（MenuName/Category/Tooltip/Keywords） | K2Node_CSharpMember.cpp:253-303 | 未查 | 未取得 | 无 | 未覆盖/待查（含 5.0 Create 重载形态风险，§7 步 2 未做） |
| G16 | FBlueprintActionDatabaseRegistrar::IsOpenForRegistration / AddBlueprintAction | K2Node_CSharpMember.cpp:237、:302 | 未查 | 未取得 | 无 | 未覆盖/待查 |
| G17 | FBPTerminal::IsTermWritable | FKCHandler_CSharpMember.cpp:122 | 未查 | 未取得 | 无 | 未覆盖/待查 |
| G18 | UK2Node_PureAssignmentStatement / UK2Node_TemporaryVariable（头文件+类） | K2Node_CSharpMember.cpp:185-221（include :7-8） | 未查 | 未取得 | 无 | 未覆盖/待查 |
| G19 | FNodeHandlingFunctor 覆写（构造、Compile、RegisterNets） | FKCHandler_CSharpMember.cpp:13-14,18,175；FKCHandler_CreateCSharpDelegate.cpp:16,81 | 未查 | 未取得 | 无 | 未覆盖/待查 |
| G20 | IConsoleVariable::GetInt/GetFloat/GetString + Set(int32/float, ECVF_SetByCode) / Set(const TCHAR*) | Source/UnrealCSharpCore/Public/Common/TConsoleVariableScope.h:39-76（G4 落地装置） | 未查 | 未取得 | 无 | 未覆盖/待查（4.x 既有） |
| G21 | FCoreUObjectDelegates::OnAssetLoaded / FEditorDelegates::EndPIE / GEditor->OnBlueprintPreCompile() / FTSTicker::GetCoreTicker() | FCSharpMixinEditorListener.cpp:32,35,173；UnrealCSharpEditor.cpp:174 | 不经装置：**仓内既有先例**（基线版本 Source/UnrealCSharpEditor/Private/Listener/FEditorListener.cpp:71/771/779 同款调用） | — | 无 | PASS（非新增接口面，沿用既有先例） |
| G22 | TAlignedHeapAllocator<16> | FCSharpMixinDescriptor.cpp:439 | floor：5.0.0 已存在（ContainerAllocationPolicies.h） | — | 无 | PASS（floor check） |
| G23 | FFieldPath / FSoftObjectPtr（EX_FieldPathConst / EX_SoftObjectConst 处理） | FCSharpMixinDescriptor.cpp:476-488 | floor：FFieldPath 5.0.0 已存在 | — | 无 | PASS（floor check，字段级未逐条） |

候选统计：**23 条**（新增 4 宏 + 引擎符号/类型/枚举 19）。装置已取证 10 条（PASS 9 / 偏差 1 = G4）；未取证待查 12 条（G9、G12–G20）；G21 按仓内既有先例判 PASS。

### 2.3 已知新增 4 宏的独立结论

| 宏 | 声明起点 | 实测依据 | 判定 |
|---|---|---|---|
| UE_INSERT_IMPLICIT_CAST_STATEMENT_F_BP_TERMINAL | 5.1.0 | 符号 5.0.0 存在但返回类型 5.0 = TOptional<TPair<FBPTerminal*, EKismetCompiledStatementType>>、5.1+ = FBPTerminal*（Q1） | 起点正确（按返回类型变更） |
| UE_F_FRAME_MOST_RECENT_PROPERTY_CONTAINER | 5.1.0 | 首个 tag 5.1.0、public；5.0.0 无该成员（Q2 + floor） | 起点正确 |
| UE_E_EXPR_TOKEN_EX_BIT_FIELD_CONST | 5.3.0 | 首个 tag 5.3.0（Q3） | 起点正确 |
| UE_F_REFERENCER_FINDER_ALLOW_PARALLEL_COLLECTION | 5.8.0 | cvar 自 5.0.0 起存在且默认 1（Q4）；5.8.0 起新增 GUObjectRegistrationComplete/NotifyRegistrationComplete 行为 | **依据不成立**（非符号缺失；属行为门控，需改写依据） |

## 3. §8 机械装置读数（完整贴录）

装置口径：b30-style-lint.ps1 逐文件 Added/Indent/Trailing/SpaceFail/SpaceAlgn/TabInCs/AlignTS/OverWidth/AddedMax/BaseMax/EOL/BOM/Comments/Verdict。

⚠ 装置运行环境：本机宿主把 Format-Table 渲染宽度压到约 120 列，装置 BaseMax/EOL/BOM/Comments/Verdict 5 列被丢弃（原始输出只到 AddedMax）。下表前 9 列 = 装置原值；后 4 列（BaseMax/EOL/BOM/Comments/Verdict）按装置同规则复算补齐（EOL/BOM 读工作树字节；BaseMax = git show 7bd5a67a:path 最大行宽；Comments 同装置正则；Verdict = Trailing+SpaceFail+TabInCs+OverWidth>0）。

### 3.1 区间一：-Base 7bd5a67a -Target cee9fbbb（主读数）

```
base         : 7bd5a67a
target       : cee9fbbb
files        : 68 changed
diff --check : exit 0 (no whitespace error)
formatter    : NOT required -- no .clang-format/.clang-tidy/.editorconfig/.gitattributes in repo (re-check with: git -C D:\file\UnrealProjects\UnrealCSharpTest\Plugins\UnrealCSharp ls-files '*.clang-format' '.editorconfig')
result       : FAIL (17 file(s) need fixes before delivery)
```

逐文件读数（68 文件；FAIL 判定来自 OverWidth 者见 §5）：

| File | Added | Trailing | SpaceFail | SpaceAlgn | TabInCs | AlignTS | OverWidth | AddedMax | BaseMax | EOL | BOM | Comments | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Source/CrossVersion/Public/UEVersion.h | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 82 | 164 | CRLF | no | 0 | PASS |
| Source/ScriptCodeGenerator/Private/FGeneratorCore.cpp | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 89 | 114 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Delegate/FUnrealCSharpDelegates.cpp | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 78 | 104 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Mixin/CSharpMixinDelegate.cpp | 51 | 0 | 0 | 5 | 0 | 3 | 1 | 114 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Private/Mixin/CSharpMixinFunctionLibrary.cpp | 108 | 0 | 0 | 2 | 0 | 2 | 1 | 114 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinDelegateRegistry.cpp | 106 | 0 | 0 | 0 | 0 | 0 | 0 | 108 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp | 150 | 0 | 0 | 0 | 0 | 3 | 1 | 113 | 0 | CRLF | no | 3 | FAIL |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunction.cpp | 40 | 0 | 0 | 1 | 0 | 0 | 0 | 101 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunctionRegistry.cpp | 336 | 0 | 0 | 3 | 0 | 2 | 3 | 118 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinMember.cpp | 35 | 0 | 0 | 0 | 0 | 0 | 0 | 99 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp | 552 | 0 | 0 | 4 | 0 | 33 | 5 | 115 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Private/Mixin/FCSharpMixinProperty.cpp | 37 | 0 | 0 | 1 | 0 | 0 | 0 | 101 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Reflection/Function/FCSharpFunctionRegister.cpp | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 90 | 116 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp | 590 | 0 | 0 | 2 | 0 | 25 | 1 | 113 | 0 | CRLF | no | 3 | FAIL |
| Source/UnrealCSharp/Private/Reflection/Function/FManagedFunctionDescriptor.cpp | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 79 | 116 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/Registry/FCSharpBind.cpp | 6 | 0 | 0 | 0 | 0 | 2 | 0 | 107 | 118 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Private/UnrealCSharp.cpp | 46 | 0 | 0 | 0 | 0 | 0 | 0 | 79 | 117 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Delegate/FUnrealCSharpModuleDelegates.h | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 49 | 75 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Macro/MixinMacro.h | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 85 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/CSharpMixinDelegate.h | 37 | 0 | 0 | 0 | 0 | 2 | 0 | 91 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/CSharpMixinFunctionLibrary.h | 49 | 0 | 0 | 0 | 0 | 4 | 0 | 109 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/ECSharpMixinMemberType.h | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 45 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinDelegateRegistry.h | 57 | 0 | 0 | 0 | 0 | 2 | 0 | 105 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinDescriptorRegistry.h | 65 | 0 | 0 | 0 | 0 | 2 | 0 | 107 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunction.h | 30 | 0 | 0 | 0 | 0 | 0 | 0 | 110 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunctionRegistry.h | 67 | 0 | 0 | 0 | 0 | 0 | 2 | 113 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinMember.h | 44 | 0 | 0 | 0 | 0 | 0 | 0 | 79 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinMemberLibrary.h | 76 | 0 | 0 | 0 | 0 | 5 | 2 | 116 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Public/Mixin/FCSharpMixinProperty.h | 32 | 0 | 0 | 0 | 0 | 1 | 1 | 113 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Public/Reflection/Function/FCSharpFunctionRegister.h | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 65 | 100 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Reflection/Function/FCSharpMixinDescriptor.h | 53 | 0 | 0 | 0 | 0 | 1 | 0 | 100 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/Registry/FClassRegistry.h | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 112 | 105 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharp/Public/Registry/FClassRegistry.inl | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 74 | 98 | CRLF | no | 0 | PASS |
| Source/UnrealCSharp/Public/UnrealCSharp.h | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 48 | 64 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Private/Common/FRuntimeFunctionRegistry.cpp | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 76 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Private/Delegate/FUnrealCSharpCoreModuleDelegates.cpp | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 113 | 113 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharpCore/Private/Dynamic/FDynamicGenerator.cpp | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 69 | 118 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Private/Dynamic/FDynamicGeneratorCore.cpp | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 141 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Private/Reflection/FReflectionRegistry.cpp | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 59 | 113 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/Common/FRuntimeFunctionRegistry.h | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 51 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/Common/TConsoleVariableScope.h | 82 | 0 | 0 | 0 | 0 | 0 | 0 | 76 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/CoreMacro/ClassMacro.h | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 40 | 99 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/Delegate/FUnrealCSharpCoreModuleDelegates.h | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 53 | 75 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/Reflection/FParamReflection.h | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 64 | 91 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpCore/Public/Reflection/FReflectionRegistry.h | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 40 | 81 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinCompilerLibrary.cpp | 49 | 0 | 0 | 3 | 0 | 0 | 3 | 120 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorLibrary.cpp | 70 | 0 | 0 | 1 | 0 | 7 | 2 | 119 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorListener.cpp | 331 | 0 | 0 | 0 | 0 | 0 | 0 | 105 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp | 214 | 0 | 0 | 0 | 0 | 14 | 4 | 131 | 0 | CRLF | no | 1 | FAIL |
| Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp | 170 | 0 | 0 | 0 | 0 | 7 | 0 | 108 | 0 | CRLF | no | 3 | PASS |
| Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp | 669 | 0 | 0 | 2 | 0 | 72 | 3 | 119 | 0 | CRLF | no | 3 | FAIL |
| Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpProperty.cpp | 85 | 0 | 0 | 0 | 0 | 6 | 0 | 103 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Private/Mixin/K2Node_CallCSharpFunction.cpp | 51 | 0 | 0 | 0 | 0 | 3 | 0 | 103 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp | 244 | 0 | 0 | 2 | 0 | 14 | 4 | 116 | 0 | CRLF | no | 1 | FAIL |
| Source/UnrealCSharpEditor/Private/UnrealCSharpEditor.cpp | 76 | 0 | 0 | 0 | 0 | 0 | 0 | 107 | 129 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/CSharpMixinPinInfo.h | 34 | 0 | 0 | 0 | 0 | 0 | 0 | 64 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinCompilerLibrary.h | 18 | 0 | 0 | 0 | 0 | 2 | 0 | 100 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinEditorLibrary.h | 24 | 0 | 0 | 0 | 0 | 0 | 1 | 112 | 0 | CRLF | no | 0 | FAIL |
| Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinEditorListener.h | 66 | 0 | 0 | 0 | 0 | 0 | 0 | 83 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinMemberNodeInfo.h | 23 | 0 | 0 | 0 | 0 | 0 | 0 | 63 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/FKCHandler_CSharpMember.h | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 89 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/FKCHandler_CreateCSharpDelegate.h | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 89 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/K2Node_CSharpMember.h | 113 | 0 | 0 | 0 | 0 | 1 | 0 | 108 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/K2Node_CSharpProperty.h | 33 | 0 | 0 | 0 | 0 | 0 | 0 | 88 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/K2Node_CallCSharpFunction.h | 20 | 0 | 0 | 0 | 0 | 0 | 0 | 88 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/Mixin/K2Node_CreateCSharpDelegate.h | 50 | 0 | 0 | 0 | 0 | 1 | 0 | 105 | 0 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/Public/UnrealCSharpEditor.h | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 88 | 107 | CRLF | no | 0 | PASS |
| Source/UnrealCSharpEditor/UnrealCSharpEditor.Build.cs | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 24 | 79 | CRLF | no | 0 | PASS |

装置原始尾部（逐字）：

```
added comment lines (G7: no new comments -- review each):
Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp: 3 line(s)
Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp: 3 line(s)
Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp: 1 line(s)
Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp: 3 line(s)
Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp: 3 line(s)
Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp: 1 line(s)
```

### 3.2 区间二：-Base f1ea7490 -Target 8d9b9df7

```
base         : f1ea7490
target       : 8d9b9df7
files        : 68 changed
diff --check : exit 0 (no whitespace error)
result       : FAIL (17 file(s) need fixes before delivery)
```

逐文件读数与 §3.1 **逐一相同**（68 行全等：f1ea7490 只改 Template/Game.props，不在装置默认 -Paths Source,Script 内，故 Source/Script 基线内容与 7bd5a67a 相同）。

### 3.3 区间三：-Base 8d9b9df7 -Target cee9fbbb

```
base         : 8d9b9df7
target       : cee9fbbb
files        : 0 changed
diff --check : exit 0 (no whitespace error)
result       : PASS (style axes clean)
```

（该区间只有 Template/Game.props 变化，不在装置默认扫描路径 ⇒ 0 文件，result PASS。）

### 3.4 补充：-Paths Template（覆盖装置默认路径外的 Template/Game.props）

```
base         : 7bd5a67a
target       : cee9fbbb
files        : 1 changed
diff --check : exit 0 (no whitespace error)

File                Added Indent Trailing SpaceFail SpaceAlgn TabInCs AlignTS OverWidth AddedMax
Template/Game.props     2 TAB           0         0         0       0       0         1      128

formatter    : NOT required -- no .clang-format/.clang-tidy/.editorconfig/.gitattributes in repo
result       : FAIL (1 file(s) need fixes before delivery)
```

⚠ 该文件是 MSBuild props 模板（非 C++），默认不在 §8 装置 Source/Script 扫描范围；补充跑显示 AddedMax=128 > WidthLimit=110 ⇒ OverWidth=1（FAIL）。是否适用 §8-B 行宽红线需裁定（本报告仅记机械读数）。

### 3.5 §7.2 语言标准面：b29-xversion-lint -Mode Syntax -DiffBase 7bd5a67a

```
scope      : added lines since 7bd5a67a
result     : CLEAN (no C++20-only construct found outside a STD_CPP_20 branch)
```

判定：CLEAN。

### 3.6 §8 三轴机械判定

| 轴 | 读数 | 判定 |
|---|---|---|
| A-②④（门控/新增 API 面） | G7 计数见 §4；新增公开导出 6 + 2 处；新增 4 宏中 1 条依据偏移（G4）；未取证候选 12 条 | FAIL（未收口）：G4 依据需改写；12 条待查 |
| B-排版 | 68 文件：Trailing 0 / SpaceFail 0 / TabInCs 0 / OverWidth 36（17 文件 FAIL）/ BOM YES=0 / EOL CRLF=68 | FAIL：OverWidth 36 处 > 110 |
| C-格式化 | 仓内无 .clang-format/.clang-tidy/.editorconfig/.gitattributes（装置结论 formatter NOT required） | PASS（无需格式化） |

git diff --check：exit 0（无 trailing whitespace / space before tab / EOF 空白错误）。

## 4. G7 新增行机械计数

口径：8d9b9df7 相对基线、**Source/** 新增行（git diff -U0 逐行解析，行号=新文件行号）。f1ea7490 只改 Template/Game.props，不改变 Source 新增行总量。

| 项 | 计数 |
|---|---|
| 新增行总数（Source/） | **5210**（= numstat +5210） |
| 新增注释（装置口径 //、/*、* 开头） | **14**（= 装置 Comments 计数）——逐行核验：**全部是 * 解引用/续行**（例：*MIXIN_FUNCTION_OBJECT_NAME,），**真注释 0 行**；装置该正则对 * 续行误报 |
| UE_LOG | 0 |
| check( | 0 |
| checkf( | 0 |
| ensure( | 0 |
| ensureAlways* | 0 |
| checkNoEntry | 0 |
| PURE_VIRTUAL | 0 |
| throw | 0 |
| try | 0 |
| catch( | 0 |
| 新增 UNREALCSHARP_API 导出 | **6** |
| 新增 UNREALCSHARPEDITOR_API 导出 | 0 |
| 新增 UNREALCSHARPCORE_API 导出 | **2** |
| UCLASS( | 6 |
| USTRUCT( | 1 |
| UENUM( | 1 |
| UPROPERTY( | 14 |
| UFUNCTION( | 5 |

新增 UNREALCSHARP_API 明细：
- Source/UnrealCSharp/Public/Mixin/CSharpMixinDelegate.h:8
- Source/UnrealCSharp/Public/Mixin/CSharpMixinFunctionLibrary.h:11
- Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunction.h:9
- Source/UnrealCSharp/Public/Mixin/FCSharpMixinMember.h:12
- Source/UnrealCSharp/Public/Mixin/FCSharpMixinMemberLibrary.h:14
- Source/UnrealCSharp/Public/Mixin/FCSharpMixinProperty.h:10

新增 UNREALCSHARPCORE_API 明细：
- Source/UnrealCSharpCore/Public/Common/FRuntimeFunctionRegistry.h:9
- Source/UnrealCSharpCore/Public/Reflection/FParamReflection.h:7

装置 Comments 列 14 行明细（逐行核验：全部为 * 续行，非注释）：
- Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp:54 :: *MIXIN_FUNCTION_OBJECT_NAME,
- Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp:55 :: *InClass->GetName(),
- Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp:56 :: *InName.ToString()));
- Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:141 :: *LastOutParam = &OutParmRec;
- Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:282 :: *InStack.Code != EX_EndFunctionParms;
- Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:313 :: *LastOutParam = OutParam;
- Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:111 :: *LOCTEXT("RefImplicitCast",
- Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp:29 :: *LOCTEXT("NoDelegateFunction",
- Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp:46 :: *LOCTEXT("FunctionLayoutMismatch",
- Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CreateCSharpDelegate.cpp:114 :: *LOCTEXT("InterfaceTarget",
- Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:219 :: *ParameterPin, *PureAssignmentStatement->GetValuePin());
- Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:278 :: *CategoryName));
- Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:300 :: *NodeInfo.MemberName.ToString()));
- Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:222 :: *OutReason = FText::Format(

## 5. 机械风险清单（仅机械面可判定项）

### R1 行宽 > 110（FAIL：36 处 / 17 文件）

| # | file:line | 列宽 | 内容（trim） |
|---|---|---|---|
| 1 | Source/UnrealCSharp/Private/Mixin/CSharpMixinDelegate.cpp:48 | 114 | ? FCSharpMixinDelegateRegistry::Get().GetOrCreate(InTarget, InType, InName, InParamCount, InFunctionHash, |
| 2 | Source/UnrealCSharp/Private/Mixin/CSharpMixinFunctionLibrary.cpp:40 | 114 | static_cast<uint32>(InFunctionHash), static_cast<uint32>(InLayoutHash)); |
| 3 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinDescriptorRegistry.cpp:123 | 113 | FUnrealCSharpModuleDelegates::GetOnUnrealCSharpModuleActive().Remove(OnUnrealCSharpModuleActiveDelegateHandle); |
| 4 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunctionRegistry.cpp:73 | 118 | TUniquePtr<FCSharpMixinDescriptor>&& InDescriptor) |
| 5 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunctionRegistry.cpp:295 | 115 | void FCSharpMixinFunctionRegistry::RestoreFunctionName(UClass* InClass, UFunction* InFunction, const FName& InName) |
| 6 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinFunctionRegistry.cpp:304 | 113 | UFunction* FCSharpMixinFunctionRegistry::GetOrCreateFunction(UClass* InClass, const FCSharpMixinMember& InMember, |
| 7 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp:48 | 115 | return InMethod != nullptr && InMethod->HasAttribute(FReflectionRegistry::Get().GetBlueprintPureAttributeClass()); |
| 8 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp:173 | 115 | UFunction* FCSharpMixinMemberLibrary::MakeFunction(const FCSharpMixinFunction& InFunction, const FName& InBaseName) |
| 9 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp:209 | 115 | UFunction* FCSharpMixinMemberLibrary::MakeFunction(const FCSharpMixinProperty& InProperty, const FName& InBaseName) |
| 10 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp:312 | 115 | TUniquePtr<FMethodReflection> FCSharpMixinMemberLibrary::MakeAccessorMethod(const FCSharpMixinProperty& InProperty) |
| 11 | Source/UnrealCSharp/Private/Mixin/FCSharpMixinMemberLibrary.cpp:493 | 111 | Property = MakeUnique<FCSharpMixinProperty>(InClassReflection, InOwnerClass, PropertyReflection, bIsSetter); |
| 12 | Source/UnrealCSharp/Private/Reflection/Function/FCSharpMixinDescriptor.cpp:398 | 113 | void FCSharpMixinDescriptor::SkipArguments(FFrame& InStack, const int32 InParamCount, const bool bHasReturnValue) |
| 13 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunctionRegistry.h:21 | 113 | FCSharpMixinDescriptor* AddDescriptor(UFunction* InFunction, TUniquePtr<FCSharpMixinDescriptor>&& InDescriptor); |
| 14 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinFunctionRegistry.h:49 | 113 | static UFunction* GetOrCreateFunction(UClass* InClass, const FCSharpMixinMember& InMember, const FName& InName); |
| 15 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinMemberLibrary.h:41 | 112 | static TUniquePtr<FCSharpMixinFunction> FindFunction(UClass* InClass, const FName& InName, int32 InParamCount); |
| 16 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinMemberLibrary.h:63 | 116 | static bool AddParam(UFunction* InFunction, FClassReflection* InType, const FName& InName, EPropertyFlags InFlags); |
| 17 | Source/UnrealCSharp/Public/Mixin/FCSharpMixinProperty.h:15 | 113 | FCSharpMixinProperty(FClassReflection* InClassReflection, UClass* InOwnerClass, FPropertyReflection* InProperty, |
| 18 | Source/UnrealCSharp/Public/Registry/FClassRegistry.h:62 | 112 | TMap<uint32, TTuple<FClassDescriptor*, UFunction*, TSharedPtr<FCSharpFunctionRegister>>> CSharpFunctionHashMap; |
| 19 | Source/UnrealCSharpCore/Private/Delegate/FUnrealCSharpCoreModuleDelegates.cpp:13 | 113 | FUnrealCSharpCoreModuleDelegates::FOnEndDynamicGenerator FUnrealCSharpCoreModuleDelegates::OnEndDynamicGenerator; |
| 20 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinCompilerLibrary.cpp:5 | 120 | FBPTerminal* FCSharpMixinCompilerLibrary::MakeLiteralBPTerminal(FKismetFunctionContext& InContext, UEdGraphNode* InNode, |
| 21 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinCompilerLibrary.cpp:6 | 112 | const FName& InCategory, const FString& InValue) |
| 22 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinCompilerLibrary.cpp:30 | 111 | UEdGraphPin* InPin, FBPTerminal* InBPTerminal) |
| 23 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorLibrary.cpp:8 | 119 | void FCSharpMixinEditorLibrary::ForEachOverrideClassReflection(const TFunctionRef<void(FClassReflection*)>& InFunction) |
| 24 | Source/UnrealCSharpEditor/Private/Mixin/FCSharpMixinEditorLibrary.cpp:64 | 113 | MemberReflection != nullptr && InAttributeClass != nullptr && MemberReflection->HasAttribute(InAttributeClass)) |
| 25 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:29 | 112 | "@@ could not find the UCSharpMixinFunctionLibrary entry function"). |
| 26 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:40 | 126 | "@@ cannot be connected to an interface pin directly, cast it to an object first") |
| 27 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:87 | 131 | "@@ cannot be connected to an interface pin directly, cast it to an object first") |
| 28 | Source/UnrealCSharpEditor/Private/Mixin/FKCHandler_CSharpMember.cpp:112 | 113 | "Reference parameter @@ does not support float/double conversion, use same-precision variable") |
| 29 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:31 | 115 | "{0}\nTarget must be {1} or a subclass; defaults to self when unconnected"), |
| 30 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:256 | 119 | UBlueprintNodeSpawner::FCustomizeNodeDelegate::CreateStatic( |
| 31 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CSharpMember.cpp:495 | 114 | for (TFieldIterator<FProperty> Iterator(Function); Iterator && (Iterator->PropertyFlags & CPF_Parm); ++Iterator) |
| 32 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:93 | 116 | FNodeHandlingFunctor* UK2Node_CreateCSharpDelegate::CreateNodeHandler(FKismetCompilerContext& CompilerContext) const |
| 33 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:195 | 114 | return GetSignatureFromPin(FBlueprintEditorUtils::FindFirstCompilerRelevantLinkedPin(DelegatePin->LinkedTo[0])); |
| 34 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:201 | 116 | bool UK2Node_CreateCSharpDelegate::IsCompatibleWithSignature(const UFunction* InSignature, FString* OutReason) const |
| 35 | Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp:238 | 113 | return FMemberReference::ResolveSimpleMemberReference<UFunction>(InPin->PinType.PinSubCategoryMemberReference); |
| 36 | Source/UnrealCSharpEditor/Public/Mixin/FCSharpMixinEditorLibrary.h:23 | 112 | static FString GetAttributeValue(const FCSharpMixinMember& InMember, const FClassReflection* InAttributeClass); |

### R2 文件最大行宽变差（仅基线上存在的修改文件可判）

- **Source/UnrealCSharp/Public/Registry/FClassRegistry.h**：AddedMax 112 > BaseMax 105（变差 7 列）；同时命中 R1（OverWidth=1）。
- 其余文件 AddedMax ≤ BaseMax，或为新增文件（无基线 BaseMax=0，不适用“变差”判定）。

### R3 TAB/空格/行尾/编码

- Trailing whitespace：0 处（0=通过）。
- SpaceFail（C++ 纯空格缩进且非对齐续行）：0 处（0=通过）。
- TAB+空格对齐续行（AlignTS，合法形）：214 处；SpaceAlgn（合法对齐）：26 处 —— 不判 FAIL。
- TAB-first：68 文件 Indent=TAB；TabInCs=0（未改 .cs 源文件，仅 Build.cs 属构建脚本）。
- BOM：no=68、YES=0；EOL：CRLF=68（全 CRLF）。

### R4 C++17 语法面

- b29 Syntax（新增行，-DiffBase 7bd5a67a）= CLEAN：无 [=,this]、consteval/constinit、协程、std::span/bit_cast、<=>、[[likely]]、char8_t、带初始化 range-for。
- 新代码中的 if constexpr + std::is_same_v（TConsoleVariableScope.h:37-75）属 C++17 合法，不计违规。

### R5 门控缺失候选（机械面）

- 已取证 10 条：门控缺失 0 条；门控依据偏差 1 条（G4 = UE_F_REFERENCER_FINDER_ALLOW_PARALLEL_COLLECTION）。
- 未取证 12 条（G9、G12–G20）：**不能判定“无门控缺失”**，机械面记为“门控缺失候选 = 待查 12 条”（其中 4.x 既有 API 风险低，但按 §7 纪律不得口称通过）。
- 新增 include 的引擎头 20+ 个（Styling/AppStyle.h、EditorStyleSet.h、KismetCastingUtils.h、KismetCompiler(.Misc|.h)、KismetCompiledFunctionContext.h、BlueprintActionDatabase(.Registrar).h、BlueprintNodeSpawner.h、K2Node*.h、EdGraph*.h、Engine/MemberReference.h、UObject/{Script,ScriptMacros,Class,FieldPath,SoftObjectPtr,StrongObjectPtr,UObjectArray,UObjectGlobals,UObjectIterator,ObjectKey,Package,PropertyOptional}.h、Misc/{CoreDelegates,ScopeExit,Build}.h、Containers/Ticker.h、HAL/IConsoleManager.h、Editor.h、ScopedTransaction.h 等）：纯 include 路径未逐条做 tag 存在性检查（待查）。

### R6 其他机械面

- 4 个新宏集中在 Source/CrossVersion/Public/UEVersion.h，并按版本升序插入（5.1.0 区 2 个、5.3.0 区 1 个、5.8.0 区 1 个），命名/分组符合 §7 形态。
- 新增公开导出：UNREALCSHARP_API 6 处 + UNREALCSHARPCORE_API 2 处 —— G7“新增公开面”需逐条裁定（明细见 §4）。
- UnrealCSharpEditor.Build.cs：PrivateDependencyModuleNames 新增 BlueprintGraph / GraphEditor / KismetCompiler / UnrealCSharp，并把 DirectoryWatcher / CollectionManager 移入私有——模块依赖面变更（均为 5.0 起既有引擎模块，非 §7 符号面）。
- 工作树子模块 Source/SourceCodeGenerator 有本地改动（非区间提交；若复现/打包需先归位），机械面记“工作树非全净”。

## 6. 未覆盖 / 待查

1. §7 未取证 12 条：G9 UK2Node::GetIconAndTint（tag 内路径未解析）、G12 FEdGraphUtilities::GetNetFromPin、G13 FKismetFunctionContext 成员组、G14 FKismetCompilerContext 成员组、G15 UBlueprintNodeSpawner/Create/FCustomizeNodeDelegate/DefaultMenuSignature、G16 FBlueprintActionDatabaseRegistrar、G17 FBPTerminal::IsTermWritable、G18 UK2Node_PureAssignmentStatement/TemporaryVariable、G19 FNodeHandlingFunctor、G20 IConsoleVariable Set/Get 重载。
2. §7 步 2（值类别/重载/形参位置）只对 G1 做了（TOptional→FBPTerminal* 返回类型变更）；其余未做重载级核对。
3. §7 步 3（处置）未做：本报告只盘点候选、不裁定修法；未做任何实编验证（任务约束禁止 UE/UBT/dotnet）。
4. 纯 include 路径的 tag 存在性未逐条查（20+ 引擎头）。
5. b30 装置后 5 列（BaseMax/EOL/BOM/Comments/Verdict）因本机宿主渲染宽度被丢弃，§3.1 表中后 4 列为同规则复算；装置对 * 续行的 Comments 误报已核出（14 行）。
6. Template/Game.props 不在装置默认 -Paths Source,Script 内；§3.4 补充读数 OverWidth=1（128 列），是否适用 §8-B 需裁定。
7. UMG 面：本轮 diff 中 IPropertyBindingExtension / UWidget / UMG 相关引擎 API **0 命中**，故 UMG 面只覆盖到 FAppStyle / K2Node / 编译器 Functor；任务提示的 UMG API 未产生实际候选。
8. 未逐文件精读：45 新增文件只精读/抽读 15 个（K2Node_CSharpMember、K2Node_CreateCSharpDelegate、K2Node_CSharpProperty、K2Node_CallCSharpFunction、FKCHandler_CSharpMember、FCSharpMixinEditorListener、FCSharpMixinDescriptor、TConsoleVariableScope 等）；其余（FCSharpMixinMemberLibrary 552 行、FCSharpMixinFunctionRegistry 336 行、FCSharpMixinEditorListener 331 行、FCSharpMixinDescriptorRegistry 150 行等）只经 added-lines 机械扫描与 grep，未逐行阅读。
9. 引擎仓工作树 = 5.9.0-release（超出插件 5.0–5.8 支持区间）；tag 集含 5.8.4/5.9.0（34 个，规范写 32 个）⇒ “首个 tag”可用于支持区间判定，但“最新侧”证据含区间外 tag。

## 7. 附：装置命令（可复跑）

```
pwsh -File Saved/Retest/b30-style-lint.ps1 -Base 7bd5a67a -Target cee9fbbb
pwsh -File Saved/Retest/b30-style-lint.ps1 -Base f1ea7490 -Target 8d9b9df7
pwsh -File Saved/Retest/b30-style-lint.ps1 -Base 8d9b9df7 -Target cee9fbbb
pwsh -File Saved/Retest/b30-style-lint.ps1 -Base 7bd5a67a -Target cee9fbbb -Paths Template
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Syntax -DiffBase 7bd5a67a
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Access -Path Engine/Source/Runtime/CoreUObject/Public/UObject/Stack.h -Symbol MostRecentPropertyContainer
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Symbol -Path Engine/Source/Runtime/CoreUObject/Public/UObject/Script.h -Symbol EX_BitFieldConst
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Symbol -Path Engine/Source/Runtime/CoreUObject/Private/UObject/ReferencerFinder.cpp -Symbol AllowParallelCollection
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Access -Path Engine/Source/Runtime/Core/Public/Misc/CoreDelegates.h -Symbol GetOnPostEngineInit
pwsh -File Saved/Retest/b29-xversion-lint.ps1 -Mode Access -Path Engine/Source/Runtime/SlateCore/Public/Styling/AppStyle.h -Symbol GetAppStyleSetName
```

---

（完）本文件由 B-294 机械盘点生成；只读分析，未修改插件仓任何文件。


## 附录 D：机械读数汇总

> 区间：插件 `7bd5a67a..cee9fbbb`（3 提交）；装置 = `Saved/Retest/b30-style-lint.ps1` / `b29-xversion-lint.ps1`（PS 5.1 下运行）。日志：`Saved/Retest/b294/style-*.log`、`syntax-7bd5a67a.log`。

## 1. §8-B 排版轴（b30-style-lint）

| 区间 | 文件数 | 结果 | 关键读数 |
|---|---|---|---|
| `f1ea7490..8d9b9df7`（Mixin #600） | 68 | **FAIL（17 文件）** | 超宽行 **36 行**（>110 列），最长 **131** 列（`FKCHandler_CSharpMember.cpp`） |
| `8d9b9df7..cee9fbbb`（Merge #599） | 0 | PASS | 无改动文件 |
| `7bd5a67a..cee9fbbb`（合计） | 68 | **FAIL（17 文件）** | 同 Mixin 提交 |

- Trailing / SpaceFail = **0**；BOM/EOL 见装置行（未单列 FAIL）；`git diff --check` exit 0。
- 超宽 Top（文件 | 超宽行数 | 该文件新增行最大列宽）：
  `FCSharpMixinMemberLibrary.cpp` 5/115；`FKCHandler_CSharpMember.cpp` 4/**131**；`K2Node_CreateCSharpDelegate.cpp` 4/116；`FCSharpMixinCompilerLibrary.cpp` 3/120；`K2Node_CSharpMember.cpp` 3/119；`FCSharpMixinFunctionRegistry.cpp` 3/118；`FCSharpMixinEditorLibrary.cpp` 2/119；`FCSharpMixinMemberLibrary.h` 2/116；`FCSharpMixinFunctionRegistry.h` 2/113；其余 8 文件各 1 行（112–115）。
- ⚠️ 装置输出的 "added comment lines" 清单（6 文件 14 行）与对新增行的独立计数（`^\+\s*//` = **0**）矛盾 ⇒ 以独立计数为准，装置该列待复核（记入方法学更正）。

## 2. §7 语言标准面（b29-xversion-lint -Mode Syntax）

- `-DiffBase 7bd5a67a` ⇒ **CLEAN**（无 C++20-only 构造，STD_CPP_20 分支外）。

## 3. G7 机械计数（8d9b9df7 新增行，5,210 行）

| 项 | 计数 |
|---|---|
| 新增注释 `//`（行首） | **0** |
| `UE_LOG` | **0** |
| `check(` / `checkf(` | **0** |
| `ensure(` / `ensureAlways(` | **0** |
| `checkNoEntry` | **0** |
| `PURE_VIRTUAL` | **0** |
| `throw` / `try` / `catch` | **0 / 0 / 0** |
| `UNREALCSHARP_API`（新导出类） | **6**（UCSharpMixinDelegate / UCSharpMixinFunctionLibrary / FCSharpMixinFunction / FCSharpMixinMember / FCSharpMixinMemberLibrary / FCSharpMixinProperty） |
| `UNREALCSHARPEDITOR_API` | **0** |
| `FString::Printf` | 6（其中 1 处 `CompilerContext.MessageLog.Error` 新增蓝图编译错误） |

**既有面改动（非新增行）**：`FParamReflection` 加 `UNREALCSHARPCORE_API`；`FClassRegistry::CSharpFunctionHashMap` 值类型 `FCSharpFunctionRegister` → `TSharedPtr<...>`；`FCSharpFunctionRegister` 拷贝构造由 `= default` 改为显式声明；`ClassMacro.h` 新增 `CLASS_VOID` 宏；`UEVersion.h` 新增 4 宏（Mixin 用其中 3 个）。


## 附录 E：Game.props AfterBuildPublish 循环守卫 A/B 核实

> 对象：插件提交 f1ea7490（2026-11-20，Template/Game.props 2 行）与 cee9fbbb（2026-12-10 Merge PR #599）。审计库既有登记 = `08-专项审计/136` §6「环境事实」：`dotnet build Script/Game/Game.csproj` 报 `MSB4006`（AfterBuildPublish 与 Publish/Build 静态成环，观测于 .NET SDK 10.0.403，2026-10-27）。

## 1. 修复内容（模板侧）

```diff
-	<Target Name="AfterBuildPublish" AfterTargets="Build">
-		<MSBuild Projects="$(ProjectPath)" Targets="Publish" Properties="Configuration=$(Configuration)" />
+	<Target Name="AfterBuildPublish" AfterTargets="Build" Condition="'$(UnrealCSharpInPublish)' != 'true'">
+		<MSBuild Projects="$(ProjectPath)" Targets="Publish" Properties="Configuration=$(Configuration);UnrealCSharpInPublish=true" />
```

## 2. 判据 A/B（本机 dotnet SDK 11.0.100）

| 侧 | 部署副本 Game.props | 命令 | 结果 |
|---|---|---|---|
| A（改前形态） | 无守卫（旧模板） | `dotnet build Script/Game/Game.csproj --nologo -c Debug` | **exit 0 / Build succeeded 0W0E 30.78 s**，publish 执行一次，Content/Script 刷新（Game.dll 13:14:46、UE.dll 13:14:45） |
| B（修复形态） | 加守卫（= HEAD 模板） | 同上 | **exit 0 / Build succeeded 0W0E 3.67 s**，publish 执行一次（无递归、无二次发布），Content/Script 刷新（Game.dll 13:15:04） |

日志：`dotnet-A.log` / `dotnet-B.log`。

## 3. 结论

1. 修复形态**正确且无副作用**：守卫只抑制嵌套 Build 再次触发 publish，B 侧 publish/拷贝链仍完整执行一次。
2. **A 侧（改前）在本机 SDK 11.0.100 下不复现 MSB4006** ⇒ 该缺陷是 **SDK 版本相关**（10.0.403 复现、11.0.100 不复现）；"改前 repro"未取得（本机 `dotnet --list-sdks` 仅 11.0.100）。
3. 🔴 **模板 ≠ 部署副本**：工程侧生成物 `Script/Game/Game.props`（未跟踪、头注 "Generated code ... DO NOT modify"）仍是旧形态 ⇒ 守卫在当前工程**尚未生效**；需由插件重生成 Script 树（或维护者手动同步）后落地。已在本轮 A/B 后恢复该文件与 Content/Script 备份（不留在工程里）。
4. 登记建议：把 `136` §6 的"环境事实"升格为**库外缺陷（模板侧 MSB4006 循环依赖）**并登记编号（P2：构建/发布失败、影响 Content/Script 刷新；触发条件 = 宿主 .NET SDK 使用 Publish→Build 依赖的版本，如 10.0.403），状态 = **插件 f1ea7490/#599 已修（模板），部署面待重生成**。


## 附录 F：既有 328 条 P3 的锚点影响与重锚（43 文件行 / 36 条）

> 生成 2026-12-11。口径：对 `01` 开放的 **P3 行**（328 条）中锚点落在 `7bd5a67..cee9fbbb` 改动文件上的部分做逐条回读。**43 = 文件×行计数；去重后 36 条 finding**。判据 = ① 旧行号→现行号映射（旧文本首/末行匹配）② 改动 hunk 与锚点交集 ③ 被改代码逐字回读。

## 0. 汇总

| 判定 | 条数 | 说明 |
|---|---|---|
| 🟢 已修 | 1 | `F-LIFE-013`（台账漂移，baseline 前已修）→ 建议迁出 `05` |
| 🟡 部分修 | 3 | `F-ARCH-010`、`F-FN-011`、`F-ED2-027`（+ 后者带一处新风险） |
| ⚪ 维持 | 32 | 机制锚点未被 #600 触及；仅行号重锚 |
| **合计** | **36** | 另 3 条**撤销**行锚点被触及（`F-ARCH-006`/`F-PERF-029`/`F-BLD-006`，不翻案，仅登记） |

## 1. 逐条重锚表

| # | 编号 | 判定 | 旧锚点 → 现行号 | 备注 |
|---|---|---|---|---|
| 1 | `F-CB-022` | ⚪ 维持 | `FCSharpBind.cpp` 158–188 → **158–188**<br>`FCSharpBind.cpp` 816–816 → **816**<br>`FCSharpFunctionRegister.cpp` 101–101 → **121** | 机制未触及；行号偏移见左栏 |
| 2 | `F-CS1-040` | ⚪ 维持 | `ClassMacro.h` 5–5 → **5**<br>`ClassMacro.h` 7–7 → **7** | 机制未触及；行号偏移见左栏 |
| 3 | `F-PERF-003` | ⚪ 维持 | `FManagedFunctionDescriptor.cpp` 11–21 → **11–21** | 机制未触及；行号偏移见左栏 |
| 4 | `F-PERF-019` | ⚪ 维持 | `FGeneratorCore.cpp` 984–1022 → **987–1025** | 机制未触及；行号偏移见左栏 |
| 5 | `F-ARCH-003` | ⚪ 维持 | `FGeneratorCore.cpp` 1050–1079 → **1053–1076** | 机制未触及；行号偏移见左栏 |
| 6 | `F-ARCH-010` | 🟡 部分修 | `UnrealCSharp.cpp` 36–48 → **未找到（需人工）** | 编辑器模块的 `FDynamicGenerator::Generator()` 由 `StartupModule` 移到 `OnPostEngineInit`（`UnrealCSharpEditor.cpp:326-329`，仅排除 GeneratorScriptCode commandlet）；runtime 非编辑器分支也延迟到 `OnPostEngineInit`（`UnrealCSharp.cpp:82-96`，`OnUnrealCSharpCoreModuleActive` 在句柄仍有效时跳过）。生成时机已向 PostEngineInit 统一。**残**：editor `-game` 路径仍保留 `OnUnrealCSharpCoreModuleActive` 的 `IsRunningGame()` 生成分支 ⇒ 双入口/潜在双次生成；`IsRunningGame()` 语义未实测。（P3 结构面，基本可判收口，待运行期判据） |
| 7 | `F-ENV-004` | ⚪ 维持 | `FCSharpBind.cpp` 14–14 → **14**<br>`FCSharpBind.cpp` 20–20 → **20** | 机制未触及；行号偏移见左栏 |
| 8 | `F-ENV-020` | ⚪ 维持 | `FCSharpBind.cpp` 526–531 → **526–531** | 机制未触及；行号偏移见左栏 |
| 9 | `F-REG2-013` | ⚪ 维持 | `FUnrealCSharpDelegates.cpp` 1–8 → **1–8**<br>`FUnrealCSharpModuleDelegates.h` 1–17 → **未找到（需人工）** | 机制未触及；行号偏移见左栏 |
| 10 | `F-PROP2-016` | ⚪ 维持 | `FCSharpBind.cpp` 122–122 → **122**<br>`FCSharpBind.cpp` 11–14 → **11–14** | 机制未触及；行号偏移见左栏 |
| 11 | `F-FN-011` | 🟡 部分修 | `FCSharpFunctionRegister.h` 11–11 → **11**<br>`FCSharpFunctionRegister.cpp` 29–29 → **29**<br>`FClassRegistry.h` 62–62 → **未找到（需人工）** | `FCSharpFunctionRegister` 的拷贝构造不再是 `= default`，改为用户定义（`FCSharpFunctionRegister.cpp:36-54`，宏下复制后 `AddRegister()`）；注册表容器由**值**改 `TSharedPtr`（`FClassRegistry.h:62`、`FCSharpBind.cpp` 两处 `MakeShared`）。原「一次意外拷贝就让仍在使用中的 UFunction 被标垃圾」的结构性风险大幅收窄。**残**：拷贝构造仍复制同一组弱指针（共享同一 UFunction）且析构副作用未变；`WITH_OVERRIDE_BLUEPRINT_NATIVE_EVENT` 在目标引擎（5.6/5.8）的取值待核 ⇒ 宏关闭时新拷贝构造不 AddRegister，语义需 Step-2 核。 |
| 12 | `F-FN-012` | ⚪ 维持 | `FCSharpFunctionRegister.cpp` 3–3 → **3**<br>`FCSharpFunctionRegister.cpp` 31–31 → **31**<br>`FCSharpFunctionRegister.cpp` 39–39 → **39**<br>`FCSharpFunctionRegister.cpp` 73–73 → **93**<br>`FCSharpBind.cpp` 345–345 → **345**<br>`FCSharpBind.cpp` 386–386 → **386**<br>`FCSharpBind.cpp` 450–450 → **450** | 机制未触及；行号偏移见左栏 |
| 13 | `F-MACRO-009` | ⚪ 维持 | `ClassMacro.h` 5–5 → **5** | 机制未触及；行号偏移见左栏 |
| 14 | `F-REFL-006` | ⚪ 维持 | `FReflectionRegistry.h` 67–67 → **69**<br>`FReflectionRegistry.cpp` 1067–1067 → **1069** | 机制未触及；行号偏移见左栏 |
| 15 | `F-REFL-007` | ⚪ 维持 | `FReflectionRegistry.h` 31–31 → **31**<br>`FReflectionRegistry.cpp` 23–23 → **23**<br>`FReflectionRegistry.cpp` 977–977 → **979** | 机制未触及；行号偏移见左栏 |
| 16 | `F-REFL-009` | ⚪ 维持 | `FReflectionRegistry.cpp` 105–105 → **107**<br>`FReflectionRegistry.cpp` 853–853 → **855** | 机制未触及；行号偏移见左栏 |
| 17 | `F-DYN-015` | ⚪ 维持 | `FDynamicGeneratorCore.cpp` 848–853 → **848–853** | 机制未触及；行号偏移见左栏 |
| 18 | `F-DYN-019` | ⚪ 维持 | `FDynamicGeneratorCore.cpp` 252–252 → **252**<br>`FDynamicGeneratorCore.cpp` 252–252 → **252** | 机制未触及；行号偏移见左栏 |
| 19 | `F-DYN-020` | ⚪ 维持 | `FDynamicGeneratorCore.cpp` 764–772 → **765–773** | 机制未触及；行号偏移见左栏 |
| 20 | `F-BR-018` | ⚪ 维持 | `FUnrealCSharpCoreModuleDelegates.h` 3–5 → **3–5** | 机制未触及；行号偏移见左栏 |
| 21 | `F-GENC-005` | ⚪ 维持 | `FGeneratorCore.cpp` 984–1048 → **987–1051** | 机制未触及；行号偏移见左栏 |
| 22 | `F-GENC-006` | ⚪ 维持 | `FGeneratorCore.cpp` 89–89 → **90**<br>`FGeneratorCore.cpp` 159–159 → **160**<br>`FGeneratorCore.cpp` 170–170 → **171**<br>`FGeneratorCore.cpp` 232–234 → **233–235**<br>`FGeneratorCore.cpp` 246–246 → **247** | 机制未触及；行号偏移见左栏 |
| 23 | `F-GENC-009` | ⚪ 维持 | `FGeneratorCore.cpp` 984–1022 → **987–1025** | 机制未触及；行号偏移见左栏 |
| 24 | `F-GENC-011` | ⚪ 维持 | `FGeneratorCore.cpp` 691–701 → **692–702**<br>`FGeneratorCore.cpp` 278–435 → **279–436** | 机制未触及；行号偏移见左栏 |
| 25 | `F-GEN2-011` | ⚪ 维持 | `FGeneratorCore.cpp` 681–689 → **682–690** | 机制未触及；行号偏移见左栏 |
| 26 | `F-ED2-015` | ⚪ 维持 | `UnrealCSharpEditor.cpp` 320–320 → **323**<br>`UnrealCSharpEditor.cpp` 181–181 → **187** | 机制未触及；行号偏移见左栏 |
| 27 | `F-ED2-016` | ⚪ 维持 | `UnrealCSharpEditor.cpp` 314–393 → **365–444** | 机制未触及；行号偏移见左栏 |
| 28 | `F-ED2-024` | ⚪ 维持 | `UnrealCSharpEditor.cpp` 314–393 → **365–444** | 机制未触及；行号偏移见左栏 |
| 29 | `F-ED2-027` | 🟡 部分修 ＋ 新风险 | `UnrealCSharpEditor.Build.cs` 11–68 → **未找到（需人工）**<br>`UnrealCSharpEditor.Build.cs` 3–3 → **3** | `DirectoryWatcher`/`CollectionManager` 由 **public → private**（`UnrealCSharpEditor.Build.cs:64-65`）；新增 `BlueprintGraph/GraphEditor/KismetCompiler/UnrealCSharp` 私有依赖（`:66-69`）。原『Public 头包含私有模块』的 Slate/UMG 面仍在。**新增风险**：`Public/UnrealCSharpEditor.h:6 → Public/ContentBrowser/DynamicDataSource.h:6 #include "ICollectionManager.h"`，而 CollectionManager 已移 private ⇒ 该 public 头对下游模块不再自洽（当前仅本模块内部 3 处 include 该头，属潜伏，Step-2 判 UBT 影响）。 |
| 30 | `F-CMP-032` | ⚪ 维持 | `UEVersion.h` 5–6 → **5–6**<br>`UEVersion.h` 11–15 → **11–15** | 机制未触及；行号偏移见左栏 |
| 31 | `F-CS2B-014` | ⚪ 维持 | `UEVersion.h` 150–150 → **156** | 机制未触及；行号偏移见左栏 |
| 32 | `F-CS4-020` | ⚪ 维持 | `Game.props` 9–9 → **9**<br>`Game.props` 18–18 → **18**<br>`Game.props` 55–61 → **未找到（需人工）** | 机制未触及；行号偏移见左栏 |
| 33 | `F-BLD-010` | ⚪ 维持 | `Game.props` 4–4 → **4**<br>`Game.props` 13–13 → **13** | 机制未触及；行号偏移见左栏 |
| 34 | `F-LIFE-013` | 🟢 已修 | `UnrealCSharpEditor.cpp` 158–180 → **160–182**<br>`UnrealCSharpEditor.cpp` 167–167 → **167** | baseline `7bd5a67` 已有 `OnFilesLoadedDelegateHandle = …AddLambda` ＋ `ShutdownModule` 中 `Remove`/`Reset`（当前 `UnrealCSharpEditor.cpp:190/240-248`）。引入于 `83d1537c`（2026-10-27，审计库自己的轮次提交），finding 引文仍按旧基线书写 ⇒ **已修未回写（台账漂移）**，01 行应迁出 → 05。 |
| 35 | `F-PERF-020` | ⚪ 维持 | `FGeneratorCore.cpp` 691–701 → **692–702** | 机制未触及；行号偏移见左栏 |
| 36 | `F-PERF-032` | ⚪ 维持 | `FDynamicGeneratorCore.cpp` 254–254 → **254** | 机制未触及；行号偏移见左栏 |

## 2. 关键判定证据

### 2.1 `F-LIFE-013`（已修）

- baseline `7bd5a67` 的 `UnrealCSharpEditor.cpp:184` 已是 `OnFilesLoadedDelegateHandle = AssetRegistryModule->Get().OnFilesLoaded().AddLambda(...)`，`:240-248` 已 `Remove` + `Reset`（`UnrealCSharpEditor.h:59` 有成员）。
- 引入提交 = `83d1537c`（2026-10-27，`SourceGenerator Null Guard && Module List Cache && Binding Address Duplicate Clear && Module Delegates Accessor`；`git log -S OnFilesLoadedDelegateHandle` 命中）。
- finding 块内代码仍是「`AddLambda` 返回值丢弃、无句柄」的旧形态（`02b` 报告写作时基线）⇒ **台账为已修未回写**；建议 01 删行、05 归档（类别=已修）。

### 2.2 `F-ARCH-010`（部分修）

- 旧：`UnrealCSharp.cpp:36-48`，editor 分支 `if (IsRunningGame()) Generator();`、独立游戏走 `OnUnrealCSharpCoreModuleActive` 立即生成。
- 新：runtime 非编辑器在 `StartupModule` 注册 `FCoreDelegates::OnPostEngineInit`（`UnrealCSharp.cpp:21-29`），`OnPostEngineInit` 里 `if (CoreModule.IsActive()) Generator()`（`:82-96`）；`OnUnrealCSharpCoreModuleActive` 在句柄有效时跳过（`:67-72`）。编辑器侧 `UnrealCSharpEditor.cpp:326-329` 也在 `OnPostEngineInit` 调 `Generator()`。
- 残：editor `-game` 时 `OnUnrealCSharpCoreModuleActive` 的 `IsRunningGame()` 分支仍会生成 ⇒ 与 `OnPostEngineInit` 两个入口；是否双次生成需运行期。

### 2.3 `F-FN-011`（部分修）

- 头文件 `FCSharpFunctionRegister.h:23`：`FCSharpFunctionRegister(const FCSharpFunctionRegister&)`（不再 `= default`）。
- `.cpp:36-54`：用户定义拷贝构造，复制 `Function/OriginalFunction/OriginalFunctionFlags/OriginalNativeFuncPtr(/OwnerClassInfo)`，宏下 `AddRegister()`。
- `FClassRegistry.h:62`：`TTuple<…, FCSharpFunctionRegister>` → `TTuple<…, TSharedPtr<FCSharpFunctionRegister>>`；`FCSharpBind.cpp:392-398/443-449` 由值构造改 `MakeShared`；`FClassRegistry.inl:40` 改 `std::move(*Get<2>())`。
- 待核：拷贝构造仍复制同一 UFunction 弱指针 + 析构副作用（恢复 flags/native、`MarkAsGarbage`/`RemoveFromRoot`）不变；`WITH_OVERRIDE_BLUEPRINT_NATIVE_EVENT` 在 5.6/5.8 是否为 1（决定 `AddRegister`/`OwnerClassInfo` 分支是否参编）。

### 2.4 `F-ED2-027`（部分修 + 新风险）

- `UnrealCSharpEditor.Build.cs:25-32` public 列表现只剩 `Core`/`UnrealEd`；`DirectoryWatcher`、`CollectionManager` 移到 private（`:64-65`）；新增 `BlueprintGraph/GraphEditor/KismetCompiler/UnrealCSharp`（`:66-69`）。
- **新风险（潜伏）**：`Public/UnrealCSharpEditor.h:6 → Public/ContentBrowser/DynamicDataSource.h:6` 仍 `#include "ICollectionManager.h"`；当前该 public 头只有本模块 3 处 include（`UnrealCSharpEditor.cpp`/`GeneratorScriptCodeCommandlet.cpp`/`UnrealCSharpPlayToolBar.cpp`），未爆；但下游模块一旦 include 该公共头即需自行补 `CollectionManager` 依赖。
- 原判『Slate/UMGEditor 在 private 而 Public 头包含』面未变（未修）。

## 3. 处置建议（Step-3 台账动作）

1. `01`：删 `F-LIFE-013` 行（迁 `05`，类别=已修，锚点 `83d1537c`）。
2. `01`：`F-ARCH-010`/`F-FN-011`/`F-ED2-027` 行内更新「复核结论/复核证据」为 2026-12-11 重锚读数（保留 P3；前两者待运行期判据，后者登记新风险）。
3. 其余 32 条仅回写行号（建议批量：`01` 行本身不含行号，回写落在各报告块内；或在 `01` 增「B-294 重锚」注记指向本表）。
4. 3 条撤销行不翻案：`F-ARCH-006`/`F-PERF-029`/`F-BLD-006`。


---

## 落盘说明（Lead 补记，2026-12-11）

- 本页由 Lead 在 2026-12-11 19:xx 从 `Saved/Retest/b294/` 的既有草稿汇编落盘（原草稿由同日 13:10–13:28 的另一轮工作产出，报告号沿用 330）。
- 附录 F 为本次汇编新增（原草稿未覆盖「既有 328 条 P3 台账中受 #600 改动影响的 43 文件行」的重锚与判废）。
- 本页中的 F-MIX-004 / F-MIX-008 两条结论已被轮 B-295（报告 331）更正、并由两路独立核验（331 附录 E）复核，引用时以 331 与附录 E 为准。
- 台账（`09-问题清单/01`、`05`）的新号登记与基线段更新在本次回收的后续步骤完成；本页暂不声称台账已回写。
- 体例说明：草稿中的 `Saved/Retest/...` 为工程侧装置路径（相对 `UnrealCSharpTest/`），`D:\file\UnrealProjects\...` 为生成时的绝对路径原文，汇编时未改写。
