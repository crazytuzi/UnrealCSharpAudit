# 367-轮 B-329：F-CV-014 EngineVersion 5.0.0 声明落盘与 UE5.0 实编（2026-12-25）

> 🔴 **2026-12-25 17:15 更正并撤回**：B-329 的 `EngineVersion: 5.0.0` 结论已撤回。UE 的 `EngineVersion` **不是最低版本**，是与当前引擎精确匹配的“designed for build”版本；在 UE5.6 上写 5.0.0 会触发 `was designed for build 5.0.0. Attempt to load it anyway?` 弹窗（`PluginManager.cpp:2647-2673`、`EngineVersion.cpp:56-91`）。该字段已从 `UnrealCSharp.uplugin` 移除（恢复 1237 B，SHA `4341C537…E5B7E3`）；5.6 撤回后启动/两轮回归通过。**以下正文是撤回前原始记录，仅供审计追溯，其“最低版本声明”结论作废；现行口径见 368。**

> **性质**：按用户决定「就写5.0吧」，把 `F-CV-014` 的版本下限声明写为 `EngineVersion: 5.0.0`，并补做 UE 5.0 真实编译。**改动**：插件 `UnrealCSharp.uplugin` 一行（工作区改动，**未提交**）；审计库更新台账/README/INDEX/本报告并本地提交。**一句话**：声明缺失已落地；**UE 5.0.3 Editor（Win64 Development）全量 UBT 实编 exit 0、214 actions、107.93 s、0 warning**，复跑 up-to-date；UE 5.6 Editor 复跑 Succeeded 且 7 个运行产物哈希逐项不变。**残余**：本机无 5.8 引擎/检查工程（`Release` 已 5.9.0），5.8 实编与 Mixin 后逐 API 依据未取得 ⇒ F-CV-014 记「部分处置」，不冒称全量闭环。

## 0. 结论摘要

| 项 | 结果 |
|---|---|
| 插件改动 | `Plugins/UnrealCSharp/UnrealCSharp.uplugin`（工作区）：`VersionName` 后加 `"EngineVersion": "5.0.0",`；1237→1265 B；diff 仅 +1 行；JSON 解析通过（`VersionName=1.5.0`、`EngineVersion=5.0.0`、Modules=7）。备份/补丁：`Saved/Retest/b329/uplugin.before.txt`（SHA256 `4341C537…E5B7E3`）、`uplugin.after.txt`（`8BEA7BC4…ABEB70`）、`uplugin-engineversion-5.0.0.patch`。 |
| README 对齐 | 插件 `README.md:24` 原为 `Unreal Engine 5.0 - Unreal Engine 5.8`；与声明下限 5.0 一致，**无需改 README**。 |
| UE 5.0 实编 | 最小独立检查工程 `Saved/Retest/b329/UE50Check`（Source/Script 目录 junction 回本仓；`.uplugin` 副本与主插件 after 同 SHA）。5.0.3 `Build.bat UE50CheckEditor Win64 Development -WaitMutex`：**exit 0 / 214 actions / 107.93 s / 0 warning**；6 个插件模块 + UHT SourceCodeGenerator + UE50Check target 全 Compile/Link/Metadata，DLL 全产出。复跑 **exit 0，`Target is up to date`，3.80 s**。 |
| UE 5.6 兼容 | `UnrealCSharpTestEditor Win64 Development` 复跑 **exit 0，Result Succeeded，13.85 s，`Target is up to date`**；UBT 接受 EngineVersion 5.0.0。7 个关键产物哈希与 B-328 终态**逐项相同**，时间戳未变。 |
| 台账处置 | **F-CV-014：🟡 部分处置**（声明缺失与最低版本 5.0 实编落地；残余 5.8 实编与逐 API 依据）。仍计 P2；主表仅此一条 P2 未全清。 |

## 1. 插件声明改动

```diff
--- a/UnrealCSharp.uplugin
+++ b/UnrealCSharp.uplugin
@@ -2,6 +2,7 @@
	"FileVersion": 3,
	"Version": 1,
	"VersionName": "1.5.0",
+	"EngineVersion": "5.0.0",
	"FriendlyName": "UnrealCSharp",
```

- 工作树现为 `M Source/SourceCodeGenerator`（开工前既有子模块指针，仍为 5.5 `ee7d22f`）+ `M UnrealCSharp.uplugin`（本轮）；HEAD 仍 `204c6b44b5f5c3a625fd98edd4fc715ba358c3b5`。
- 本轮没有改插件 C++/C#/脚本或 README，只改 `.uplugin` 的声明；`UnrealCSharp.uplugin` 无 BOM、仍是 CRLF。**改动未提交**，待维护者决定是否纳入插件提交；补丁见 `Saved/Retest/b329/uplugin-engineversion-5.0.0.patch`。
- 插件原有 `Modules` 7 条（含 `SourceCodeGenerator`）保持不变。5.0 检查时该模块以子模块 `origin/5.0` 的传统 C++ 模块形态构建，未走「删模块条目」权宜副本。

## 2. UE 5.0 真实实编

### 2.1 装置（`Saved/Retest/b329/UE50Check`）

- 重建最小工程：`UE50Check.uproject`（模块 `UE50Check`）、`Source/UE50CheckEditor.Target.cs`（Editor、`BuildSettingsVersion.Latest`、`ExtraModuleNames.Add("UE50Check")`）、`Source/UE50Check/UE50Check.Build.cs`（Core/CoreUObject/Engine/InputCore）、`Source/UE50Check/UE50Check.cpp`（`IMPLEMENT_PRIMARY_GAME_MODULE`）。
- `UE50Check/Plugins/UnrealCSharp/`：真实目录，放 `.uplugin` 副本（与主插件 after 哈希相同：`8BEA7BC4A738193C175D4D42275B9A13051BBE4E7C73C81554BF4235E4ABEB70`）并建 `Source`、`Script` 目录 junction 回主插件；`Binaries` / `Intermediate` 产物写检查工程内，不动主工程的 5.6 产物。
- 子模块：`git -C Plugins/UnrealCSharp/Source/SourceCodeGenerator switch --detach origin/5.0` ⇒ HEAD `b851f88362dfd09e14ad54617da8e60d66e4b7c9`（旧 5.0 分支为传统 C++ `SourceCodeGenerator.Build.cs`）。**收口已恢复 `git switch 5.5` ⇒ `ee7d22f535b18ebcba68df96c095a106c0a2974f`，子模块工作区 clean**。

### 2.2 命令与读数

```text
D:\file\UnrealEngine\5.0\Engine\Build\BatchFiles\Build.bat UE50CheckEditor Win64 Development -Project=D:\file\UnrealProjects\UnrealCSharpTest\Saved\Retest\b329\UE50Check\UE50Check.uproject -WaitMutex
```

| 轮次 | 结果 | 日志 |
|---|---|---|
| 首次实编 | **exit 0**；`214` actions；`Total time in Parallel executor: 92.30 seconds`；`Total execution time: 107.93 seconds`；`warning C`/`warning LNK`/`error C`/`fatal error` 命中 0 | `b329/logs/build-ue50check-editor.log` |
| 复跑 | **exit 0**；`Target is up to date`；`Total execution time: 3.80 seconds`（外层计时 4.1 s） | `b329/logs/build-ue50check-editor-r2.log` |

### 2.3 产物（`b329/UE50Check/Plugins/UnrealCSharp/Binaries/Win64`，6 个插件模块全产出）

| DLL | 大小 (B) | SHA-256 |
|---|---:|---|
| UnrealEditor-UnrealCSharp.dll | 5,059,072 | `F6A7EF6F3214EF4DE372A26F1127BDACE6B148035BB78E7B2DFCA1E39DDBEB66` |
| UnrealEditor-UnrealCSharpCore.dll | 1,138,688 | `86B3F1F9C68BA26CFAF70B63C4983A1D7E4388913737AEE520671FDACF4D36D8` |
| UnrealEditor-UnrealCSharpEditor.dll | 1,498,624 | `83B7F406978C3BDB655BD8DE5A75F418E5C8E820CBBC3BAA3310E1B8135F5FC8` |
| UnrealEditor-ScriptCodeGenerator.dll | 424,960 | `E1FBD317955D1AE9AFC620FD6B90E8BF4D365D5A3128A3DBC1B49B6209789EDE` |
| UnrealEditor-Compiler.dll | 139,776 | `2D30A28B8E6CEA31A44EE79BE6092785D50C32E879495D6AA21867B0ED9474BB` |
| UnrealEditor-CrossVersion.dll | 47,616 | `8AE5C2AFFA839597E040B9DB471FBBBE9DAE0E576944FF2E8C4DBA40FB5A735E` |

另产出 `UnrealEditor-UE50Check.dll`（48,640 B）与 UHT 的 `SourceCodeGenerator.dll`（107,008 B）。日志里没有 5.0 链接错误或缺失模块。

**边界**：只验证 **UE 5.0.3 Win64 Development Editor** 的完整编译/链接（含 UHT/元数据）；未跑 5.0 运行期套件、未验 5.0 Debug/Shipping、未验其他平台。

## 3. 声明改动后的 UE 5.6 兼容

- 命令：`Build.bat UnrealCSharpTestEditor Win64 Development -Project=…UnrealCSharpTest.uproject -WaitMutex -NoUBA -MaxParallelActions=8`（子模块已回 5.5/ee7d22f）。
- 结果：**exit 0，`Result: Succeeded`，`Total execution time: 13.85 seconds`，`Target is up to date`**；UBT 解析新 `.uplugin` 成功（`b329/logs/build-56-editor-after-engineversion.log`）。
- 对照 `b328/final-pure-hashes.txt`：`Content/Script/{Game,UE,Interop}.dll`、三个 Editor 插件 DLL、`UnrealCSharpTest.exe` **7/7 哈希逐项相同**、LastWriteTime 未变（记于 `b329/final-56-hashes.txt`）⇒ `.uplugin` 声明改动未改变任何运行期二进制；B-328 的 5.6 两轮重载与终态纯回归证据仍适用于同一二进制。CodeAnalysis 仍 1351/4426 clean；无 `UnrealCSharpTest.uproject` 的 UnrealEditor 残留。

## 4. 残余与处置

1. **5.8 实编未取得**：`D:\file\UnrealEngine\Release\Engine\Build\Build.version` 当前为 5.9.0；本机未找到 5.8 检查工程/引擎，未切引擎仓 tag、未用 5.9 冒充 5.8。5.0–5.8 上限一侧在本 204c 后尚未重新实编（此前 B-275 的 5.8 证据属 Mixin 前历史版本）。
2. **逐 API 依据未补**：Mixin #600 新增 `FUNC_BlueprintCallable` 自动 native 绑定、`FReferencerFinder` 5.8+ 分支（F-MIX-008/013/019/026/027）、`UEVersion.h` 新门控等，尚未逐条整理「最低支持版本依据」；这是 330 §5.2 选项 ② 的剩余项，不因写 5.0 就自动完成。
3. **台账口径**：`F-CV-014` 从「确认/—」改为 **「🟡 部分处置（声明已写 5.0.0 + UE5.0/5.6 实编通过）；残余 5.8/逐API依据」**、可达性 `活跃（残余 5.8/逐API依据）`，仍为开放 P2。
4. **下一步**（若要全量关 F-CV-014）：在可用的 UE 5.8/5.9 实编点重编 204c（含 5.0–5.8 跨越的 API 依据表），或经维护者裁定把 README 的 5.8 上限改为实测范围；在此之前不要把 F-CV-014 标已修。

## 5. 证据清单

- `Saved/Retest/b329/RESULTS.md`、`uplugin.before.txt`、`uplugin.after.txt`、`uplugin-engineversion-5.0.0.patch`、`final-56-hashes.txt`
- `Saved/Retest/b329/logs/build-ue50check-editor.log`、`build-ue50check-editor-r2.log`、`build-56-editor-after-engineversion.log`
- `Saved/Retest/b329/UE50Check/`（最小检查工程：`.uplugin` 副本、junction、5.0 Intermediate/Binaries 产物）；`b328/final-pure-hashes.txt`（5.6 对照）
