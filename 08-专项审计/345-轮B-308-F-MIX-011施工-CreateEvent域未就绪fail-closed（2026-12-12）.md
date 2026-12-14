# 轮 B-308 F-MIX-011 施工：CreateEvent 域未就绪 fail-open 改为 fail-closed（2026-12-12）

> **性质**：施工轮（**2 文件 +59/−29**；插件提交 **`fb289da`**）。
> **对象**：F-MIX-011（P2）——域未就绪/成员不可解析时 CreateEvent 的签名兼容性判定 fail-open，且 handler 用委托签名布局哈希顶替节点哈希，导致蓝图编译成功但字节码带历史哈希、运行期被静默拒绝。

## 0. 结论摘要

| 项 | 结果 |
|---|---|
| 修法 1 | `UK2Node_CreateCSharpDelegate::IsCompatibleWithSignature` 改为 **fail-closed 三态化**：`InSignature == nullptr` / `FindMember` 失败 / `MakeFunction` 失败 → 返回 false 并写 `OutReason`（含 “is the C# runtime ready?”） |
| 修法 2 | `FKCHandler_CreateCSharpDelegate::Compile` **删除**「节点布局哈希为 0 时改用委托签名布局哈希」的回退；节点哈希 0 → 走既有 `LayoutHashMissing` Error |
| 修法 3 | `ValidateSignature` 域未就绪分支由 `Note` 升级：**编辑器 Warning / commandlet Error**（与 F-MIX-002 的策略一致），提示「以缓存签名编译」 |
| 提交 | **`fb289da`**（父 `cee9fbbb`；2 文件 +59/−29；子模块指针保持 `99e4263b`） |
| 验证 | 探针 `UnrealCSharp.Editor.SetActive 0` 关域后：修复前 `COMPATIBLE=1`（reason 空）→ 修复后 `COMPATIBLE=0`（reason=“C# method MixinAdd could not be resolved, is the C# runtime ready?”）；`ValidateNodeDuringCompilation` warnings 1→2（EditorOnly + DomainNotReady） |
| 回归 | `-game` 套件 2,108/2,108/0，CSV SHA `0E153AEA…` 同基线；5.6 实编 Succeeded |
| 规范 | §8 PASS（Added 59 / OverWidth 0 / max 104）；§7 CLEAN；G7 新增日志/断言/注释/公开 API = 0（style 的“added comment 4 行”为启发式误报，实际无 `//`、`/*` 新增） |
| 残余 | `IsConnectionDisallowed` 仍仅在能解析签名时校验（无法解析时不做额外拦截，但编译期已 fail-closed）；事件运行时触发端到端未重测；commandlet 域未就绪现在为 Error（fail-closed，符合预期） |

## 1. 修法（提交 `fb289da`）

### 1.1 IsCompatibleWithSignature 三态化

```cpp
bool UK2Node_CreateCSharpDelegate::IsCompatibleWithSignature(const UFunction* InSignature, FString* OutReason) const
{
    if (InSignature == nullptr) { /* reason: No delegate signature is connected */ return false; }
    const auto Member = FindMember();
    if (!Member.IsValid()) { /* reason: C# method {0} could not be resolved, is the C# runtime ready? */ return false; }
    const auto Function = Member->MakeFunction(*MIXIN_K2_NODE_FUNCTION_OBJECT_NAME);
    if (Function == nullptr) { /* reason: contains a type not supported by Blueprint */ return false; }
    // ... 原有 IsSignatureCompatibleWith + LayoutHash 比较（成功时仍返回比较结果）
}
```

### 1.2 删除布局哈希回退

```diff
- auto FunctionLayoutHash = Delegate->GetFunctionLayoutHash();
- if (FunctionLayoutHash == 0)
- {
-     FunctionLayoutHash = FCSharpMixinMemberLibrary::GetFunctionLayoutHash(Delegate->GetDelegateSignature());
- }
+ const auto FunctionLayoutHash = Delegate->GetFunctionLayoutHash();
```

- 节点侧哈希为 0（域未就绪时创建/编译）不再用委托签名顶替 → 后续 `LayoutHashMissing` Error 阻断，避免写入历史哈希的字节码。

### 1.3 域未就绪消息升级

- `ValidateSignature`：`MessageLog.Note("C# runtime is not ready ...")` → **编辑器 Warning / commandlet Error**（提示以缓存签名编译，需域就绪后重编）。

- 补丁：`Saved/Retest/b308/fix-B308-F-MIX-011.patch`（4881 B）。

## 2. 验证读数

装置：临时探针（已删）创建 BP + CreateEvent 节点（`MixinAdd`）→ `UnrealCSharp.Editor.SetActive 0` 关域 → 调用 `IsCompatibleWithSignature(GetGameTimeInSeconds)` 与 `ValidateNodeDuringCompilation`。

| 阶段 | domain | COMPATIBLE | reason | VALIDATE errors/warnings |
|---|---|---|---|---|
| 修复前（`fb289da`） | 0 | **1** | 空（fail-open） | 0 / 1（仅 EditorOnly） |
| 修复后（`fb289da`） | 0 | **0** | `C# method MixinAdd could not be resolved, is the C# runtime ready? @@` | 0 / **2**（EditorOnly + DomainNotReady Warning） |

- 断言：0；`SetActive 1` 后立即读取 domain 仍为 0（域重载异步，预期时序）；
- 证据：`Saved/Retest/b308/{b308-results.md,probe.txt,editor.log}`。

## 3. 回归与规范

| 项 | 读数 |
|---|---|
| UE 5.6 Editor 实编 | **Succeeded** |
| `-game` 套件 | **2,108 / 2,108 / 0**；CSV SHA `0E153AEA8CE9DD7CC2EFAD0FB729C62EAB237026916B23027CA1237F158A6C34` |
| 错误面 | Fatal / Assertion / Ensure / `LogUnrealCSharp: Error` = 0 |
| §8 style-lint | **PASS**（2 文件；Added 59；Trailing/OverWidth 0；AddedMax 104） |
| §7 xversion-lint | **CLEAN** |
| G7 | 0（新增行无 UE_LOG/check/ensure/throw/注释/公开 API；style 的 comment 计数为启发式误报） |
| 提交树 | 干净；子模块 `99e4263b`；HEAD `fb289da` |

## 4. 残余与边界

1. `IsConnectionDisallowed`：仅在能解析 OtherPin 签名时调用 `IsCompatibleWithSignature`（现 fail-closed 后行为更严）；无法解析时不额外拦截，但编译期已阻断；
2. 运行期 `CSharpMixinDelegate` 双闸门未改动（历史字节码拒绝行为保留）；事件触发端到端（PIE）未重测；
3. commandlet 下域未就绪现在为 Error（fail-closed）；若需「commandlet 预编译刷新」软处理，另立设计；
4. F-MIX-002 的「commandlet 硬 Error」仍按设计保留。

## 5. 台账影响

- `01`：删除 F-MIX-011 行 ⇒ **392 行（P1 1 / P2 11 / P3 348 / 撤销 32）**；
- `05-已完成（P2与P3）.md`：新增 **§193**（F-MIX-011 已修，锚点 `fb289da`；残余见 §4）；
- INDEX 增补 345；插件/审计库均未 push。

## 6. 版本记录

| 日期 | 变更 |
|---|---|
| 2026-12-12 | 新建：F-MIX-011 fail-closed（IsCompatibleWithSignature 三态、删布局哈希回退、域未就绪升 Warning/Error）；探针 domain=0 下 COMPATIBLE 1→0、warnings 1→2；套件 2,108/0 同 SHA；style/xversion/G7 PASS；F-MIX-011 归档 |
