# 轮 B-307 F-MIX-002 施工：CreateEvent 签名不符改为编辑器 Warning（commandlet 保持 Error）（2026-12-12）

> **性质**：施工轮（**1 文件 +12/−3**；插件提交 **`fb289da`**）。
> **对象**：F-MIX-002（P2，编辑器＋cook）——`UK2Node_CreateCSharpDelegate::ValidateSignature` 对签名不匹配无条件 `MessageLog.Error`，与基类 `UK2Node_CSharpMember`（编辑器 Warning / commandlet Error）策略不一致。

## 0. 结论摘要

| 项 | 结果 |
|---|---|
| 修法 | CreateEvent 的「签名不匹配」分支改为：**commandlet → Error；编辑器 → Warning**（与 `K2Node_CSharpMember::ValidateSignature` 同策略）；消息文本不变 |
| 提交 | **`fb289da`**（父 `cee9fbbb`；1 文件 +12/−3；子模块指针保持 `99e4263b`） |
| 验证 | 探针构造 CreateEvent 节点并置 `FunctionHash=0` 制造不匹配，直接 `ValidateNodeDuringCompilation`：修复前 `errors=1 warnings=1`（硬 Error）→ 修复后 `errors=0 warnings=2`（签名告警 + EditorOnly 告警） |
| 回归 | `-game` 套件 2,108 / 2,108 / 0，CSV SHA `0E153AEA…` 同基线；5.6 Editor 实编 Succeeded |
| 规范 | §8 style PASS（Added 12 / OverWidth 0 / max 86）；§7 xversion CLEAN；G7 新增 0 |
| 残余 | commandlet 仍为 Error（按设计保留硬阻断；本轮未加 commandlet 预编译刷新）；F-MIX-011（域未就绪 fail-open）不在本单 |

## 1. 修法（提交 `fb289da`）

```diff
--- a/Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp
+++ b/Source/UnrealCSharpEditor/Private/Mixin/K2Node_CreateCSharpDelegate.cpp
@@
 					if (FCSharpMixinMemberLibrary::GetFunctionHash(Function) != FunctionHash ||
 						Member->GetParamCount() != ParamCount)
 					{
-						MessageLog.Error(*LOCTEXT("FunctionChanged",
-						                          "@@ does not match the C# signature, right-click Refresh Nodes and recompile")
-						                 .ToString(), this);
+						const auto Message = LOCTEXT("FunctionChanged",
+							"@@ does not match the C# signature, right-click Refresh Nodes and recompile");
+						if (IsRunningCommandlet())
+						{
+							MessageLog.Error(*Message.ToString(), this);
+						}
+						else
+						{
+							MessageLog.Warning(*Message.ToString(), this);
+						}
+					}
```

- 与 `K2Node_CSharpMember::ValidateSignature`（`K2Node_CSharpMember.cpp:606-620`）的策略对齐；`MemberMissing`/`UnsupportedFunction`/`OwnerClassMissing` 等分支不变（沿用基类既有语义）；
- 补丁：`Saved/Retest/b307/fix-B307-F-MIX-002.patch`（1574 B）。

## 2. 验证读数

装置：临时探针（已删）创建 BP（Parent `ATestCSharpFunctionActor`）→ 菜单 Spawner 生成 `K2Node_CreateCSharpDelegate`（`Create Event: MixinAdd`）→ 置节点 `FunctionHash=0` 制造签名不匹配 → 直接调用 `Node->ValidateNodeDuringCompilation(Log)`（编辑器，`IsRunningCommandlet()=0`）。

| 阶段 | errors | warnings | 关键日志 |
|---|---|---|---|
| 修复前（`fb289da`） | **1** | 1 | `LogBlueprint: Error: ... Create Event: MixinAdd does not match the C# signature...` |
| 修复后（`fb289da`） | **0** | 2 | 同一消息降为 `Warning`；另一条为 EditorOnly 模块告警 |

- 证据：`Saved/Retest/b307/{b307-results.md,probe.txt,editor.log}`；
- commandlet 分支：静态保留 `IsRunningCommandlet() → Error`（探针在编辑器内运行，未单独跑 commandlet 用例）。

## 3. 回归与规范

| 项 | 读数 |
|---|---|
| UE 5.6 Editor 实编 | **Succeeded** |
| `-game` 套件 | **2,108 / 2,108 / 0**；CSV SHA `0E153AEA8CE9DD7CC2EFAD0FB729C62EAB237026916B23027CA1237F158A6C34` |
| 日志错误面 | Fatal / Assertion / Ensure / `LogUnrealCSharp: Error` = 0 |
| §8 style-lint | **PASS**（Added 12；Indent/Trailing/SpaceFail/OverWidth 0；AddedMax 86） |
| §7 xversion-lint | **CLEAN** |
| G7 | 新增日志/断言/注释/公开 API = 0（仅 if/else 分支） |
| 提交树 | `git status` 干净；子模块指针 `99e4263b`；HEAD `fb289da` |

## 4. 残余与边界

1. **commandlet 仍硬 Error**：cook/commandlet 下 CreateEvent 签名不匹配仍阻断（与基类策略一致，按 F-MIX-002 建议保留）；「commandlet 先跑预编译刷新」未实现（commandlet 不建 Mixin 监听器，`UnrealCSharpEditor.cpp:208-211`；如需软失败需另立设计）；
2. **F-MIX-011（P2）**：域未就绪时 `IsCompatibleWithSignature` fail-open + 布局哈希回退 → 运行期静默拒绝，与本单方向相反，**未修**；
3. **运行期行为**：编辑器现在可带 Warning 继续编译，运行期由 `CSharpMixinDelegate` 的 FunctionHash/LayoutHash 双闸门拒绝（与既有设计一致）；未做 event 触发端到端用例。

## 5. 台账影响

- `01`：删除 F-MIX-002 行（已修迁出）⇒ **393 行（P1 1 / P2 12 / P3 348 / 撤销 32）**；
- `05-已完成（P2与P3）.md`：新增 **§192**（F-MIX-002 已修，锚点 `fb289da`；残余：commandlet 硬 Error / F-MIX-011 另立）；
- INDEX 增补 344；插件/审计库均未 push。

## 6. 版本记录

| 日期 | 变更 |
|---|---|
| 2026-12-12 | 新建：F-MIX-002 编辑器侧硬 Error 降 Warning（commandlet 保留 Error）；探针验证 errors 1→0；套件 2,108/0 同 SHA；style/xversion/G7 PASS；残 commandlet 策略与 F-MIX-011 |
