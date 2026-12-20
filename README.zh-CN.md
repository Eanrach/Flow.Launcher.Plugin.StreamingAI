# Flow.Launcher.Plugin.StreamingAI

[English](README.md) | **简体中文**

一个 **支持流式输出** 的 Flow Launcher AI 对话插件。输入问题 → 回车发送 → 答案在结果列表里**逐字流式刷新**，完整内容实时显示在预览面板，可多轮对话、可停止、可复制。

核心特点是**供应商无关**：基于 OpenAI 兼容的 `/chat/completions` 流式接口（`stream:true` + SSE），通过配置 Endpoint / 鉴权方式 / 模型，即可对接几乎所有主流供应商。此外内置 **Ollama 原生模式**，使用 Ollama 自家的 `/api/chat` 协议并支持从 `/api/tags` **自动发现本地模型**。

## 支持接入的供应商

| 供应商 | 模式 | 鉴权方式 | Endpoint / 基址示例 |
| --- | --- | --- | --- |
| OpenAI | OpenAI 兼容 | Bearer | `https://api.openai.com/v1/chat/completions` |
| Azure OpenAI | OpenAI 兼容 | ApiKey（`api-key`） | `https://<res>.openai.azure.com/openai/deployments/<deploy>/chat/completions?api-version=<api-version>` |
| DeepSeek | OpenAI 兼容 | Bearer | `https://api.deepseek.com/v1/chat/completions` |
| OpenRouter | OpenAI 兼容 | Bearer | `https://openrouter.ai/api/v1/chat/completions` |
| Groq | OpenAI 兼容 | Bearer | `https://api.groq.com/openai/v1/chat/completions` |
| Ollama（本地） | **Ollama 原生** | None | `http://localhost:11434`（基址，插件自动拼 `/api/chat`） |
| Ollama（本地） | OpenAI 兼容 | None | `http://localhost:11434/v1/chat/completions` |
| LM Studio（本地） | OpenAI 兼容 | None | `http://localhost:1234/v1/chat/completions` |

只要供应商提供 OpenAI 格式兼容接口，直接填 Endpoint + Key 即可，无需改代码。

## Ollama 原生模式

设置面板「后端供应商」选 **Ollama 原生** 即启用：

- 走 Ollama 自带的 `POST /api/chat`（`stream:true`），逐行读取 `message.content`，无需依赖 Ollama 的 OpenAI 兼容层。
- 鉴权强制为 None、自动隐藏，无需填 Key。
- 点击 **「从 Ollama 拉取模型列表」** 按钮，会从 `{基址}/api/tags` 拉取本地已安装模型并填入模型下拉框（也可手填自定义模型名）。
- 基址默认 `http://localhost:11434`，可改（远程 Ollama、带端口等）。
- 参数走 Ollama 的 `options`（`temperature` / `num_predict`）。

> 若你更习惯 OpenAI 兼容路径，也可在「OpenAI 兼容」模式下把 Endpoint 填成 `http://localhost:11434/v1/chat/completions`。两种都支持，原生模式多了模型自动发现。

## 安装到 Flow Launcher

### 从 Flow Launcher 插件商店安装

在 Flow Launcher 的插件商店中搜索 **Streaming AI Chat** 并安装。

若插件尚未上架，请使用下面的方式安装。

Flow Launcher 会自动检查插件更新（**设置 → 通用 → Auto update plugins**，默认开启），发现插件清单中有新版本时会提示你。

### 从 GitHub Releases 安装

1. 从 [GitHub Releases](https://github.com/Eanrach/Flow.Launcher.Plugin.StreamingAI/releases/latest) 下载最新的 `Flow.Launcher.Plugin.StreamingAI.zip`。
2. 任选一种方式安装：
   - 在 Flow Launcher 中执行 `pm install <path-to>\Flow.Launcher.Plugin.StreamingAI.zip`；或
   - 把 zip 的全部内容解压到 `%APPDATA%\FlowLauncher\Plugins\` 下的一个新目录，例如 `%APPDATA%\FlowLauncher\Plugins\Streaming AI Chat\`。目录名可任意：Flow Launcher 通过其中的 `plugin.json` 识别插件。
3. 重启 Flow Launcher：使用内置的 **Restart Flow Launcher** 命令，或从托盘退出后重新启动。
4. 插件默认启用；如未启用，请在 设置 → 插件 中启用 **Streaming AI Chat**。

> 便携版使用 `<Flow Launcher 目录>\UserData\Plugins\`，而不是 `%APPDATA%\FlowLauncher\Plugins\`。

### 从源码安装

先编译插件（见 [从源码构建](#从源码构建)），再把 `bin/Release/` 下的全部文件复制到 `%APPDATA%\FlowLauncher\Plugins\` 下的一个新目录，然后重启 Flow Launcher。

## 使用

- 默认触发词 `ai`（可在 Flow Launcher 的**插件设置界面**里自定义 Action Keyword）。
- `ai 用一句话解释量子计算` → 回车 → 结果列表开始**流式**显示回答，完整文本同步出现在预览面板。
- 回车（在回答结果上）= 复制完整回复；`Ctrl+C` 同样可复制。
- 右键结果 → 复制完整回复 / 清空对话 / 打开设置。
- 生成中可点「⏹ 停止生成」；「🔄 重新生成」用同一问题重问；「🗑 清空对话」重置上下文。
- 多轮：连续提问时，历史消息会作为上下文一并发给模型。

## 设置项

在 Flow Launcher 设置 → 插件 → Streaming AI Chat → 设置面板：

- **后端供应商**：`OpenAI 兼容` / `Ollama 原生`（切换会显示/隐藏对应配置项）
- **API Endpoint**：（OpenAI 兼容模式）chat/completions 完整地址
- **鉴权方式**：（OpenAI 兼容模式）Bearer / ApiKey / None（本地模型选 None）
- **API Key**：Bearer 或 ApiKey 模式使用；None 模式留空
- **API Key 请求头名称**：ApiKey 模式使用（Azure 填 `api-key`）
- **Ollama 基址 / 从 Ollama 拉取模型列表**：（Ollama 原生模式）填基址后一键拉取本地模型
- **模型名称**：下拉选择或手填，如 `gpt-4o-mini` / `deepseek-chat` / `llama3.2`
- **系统提示词 / 温度 / 最大 Token / 超时**

面板内「测试连接」会用 `ping` 发一次最小请求验证连通性；超时或错误会以弹窗提示具体原因。「保存」保存设置，「恢复默认」恢复默认值。

### 失败与超时提示

插件带**首 token 超时**机制：在「超时时间（秒）」内若未收到任何数据（如 Endpoint 不可达、Ollama 等本地服务未启动、网络不通），会终止请求并在结果列表显示为**明确的错误提示**，不再无限卡在「等待首个 token」。一旦收到首个片段即撤掉超时，长回答不会被误截断。

其他失败（如 API Key 缺失或无效导致的 HTTP 401、其他 HTTP 错误状态、接口返回的错误对象）会立即显示在结果列表中，属于接口错误而非超时；结果列表中显示为 `⚠ 出错：…`。

## 从源码构建

需要：

- Windows 10 2004（build 19041）及以上（插件使用 WPF，目标框架 `net9.0-windows10.0.19041`）
- **.NET 9 SDK**
- `Flow.Launcher.Plugin` 5.3.2（NuGet 包，`dotnet build` 会自动还原）

```powershell
git clone https://github.com/Eanrach/Flow.Launcher.Plugin.StreamingAI.git
cd Flow.Launcher.Plugin.StreamingAI
dotnet build -c Release
```

如果已经克隆了仓库，直接在仓库根目录执行 `dotnet build -c Release` 即可 —— `.csproj` 就在根目录，不在子目录里。

产物在 `bin/Release/`（已设置 `AppendTargetFrameworkToOutputPath=false`，无框架子目录）。

> 注：输出里会附带 `Microsoft.Windows.SDK.NET.dll` / `WinRT.Runtime.dll` 等大体积 WinRT 依赖，这是 `net9.0-windows` 目标的正常现象，一并复制即可。

## 发布

发布由 GitHub Actions（`.github/workflows/publish-release.yml`）自动构建并发布。发布新版本：

1. 更新 `plugin.json` 中的 `Version`（以及 `Flow.Launcher.Plugin.StreamingAI.csproj` 中的 `<Version>`），并保持插件元数据同步。
2. 提交并推送到 `main`。
3. 推送匹配的标签，例如：

   ```powershell
   git tag v1.0.1
   git push origin v1.0.1
   ```

工作流会校验标签与 `plugin.json` 一致，在 Windows 上用 .NET 9 SDK 构建插件，打包 `Flow.Launcher.Plugin.StreamingAI.zip` 并附加到 GitHub Release。该 zip 即 Flow Launcher 插件清单中 `UrlDownload` 指向的产物。

Flow Launcher 的清单更新器会定时运行、检测到新 release，并从 zip 内的 `plugin.json` 刷新商店元数据。插件上架后，发布新版本无需再提交清单 PR。

## 文件结构

```text
Flow.Launcher.Plugin.StreamingAI/
├─ .github/workflows/publish-release.yml  # 推送版本标签时构建并发布 release
├─ plugin.json                     # 插件清单（ID / 触发词 / 入口）
├─ Flow.Launcher.Plugin.StreamingAI.csproj
├─ Main.cs                         # 插件主逻辑：结果列表流式刷新、多轮、停止/清空、右键菜单
├─ Settings.cs                     # 设置模型 + 鉴权枚举
├─ ChatService.cs                  # OpenAI 兼容流式客户端（SSE 解析）、Ollama 原生 /api/chat 与 /api/tags 发现、首 token 超时
├─ SettingsControl.cs              # WPF 设置面板（纯代码构建）
├─ icon.png
├─ README.md
├─ README.zh-CN.md
└─ .gitignore
```

## 实现要点

- 流式刷新：后台 `HttpClient`（`ResponseHeadersRead` + SSE）逐块读取 `delta.content`，写入共享 `StringBuilder` 并置位刷新标志；用 `System.Timers.Timer`（线程池 tick，不依赖任何 Dispatcher）以 ~120ms 节流，在回调里把 `API.ReQuery()` **派发回真正的 UI 线程**重绘结果列表。UI 线程的同步上下文在调用 `CaptureUiContext()` 的 UI 线程代码路径（`Query` 以及发送、停止两个 Action）里捕获，存为 `_uiContext`（`SynchronizationContext`），定时器用 `_uiContext.Post(_ => _context.API.ReQuery(), null)` 派发。**优先捕获 `SynchronizationContext.Current`**；`Application.Current.Dispatcher` 只是兜底（当前上下文不是 `DispatcherSynchronizationContext` 时 `CaptureUiContext()` 才会用它）——在插件上下文里它常为 `null`，会导致刷新静默失效、一直卡在「等待首个 token」直到手动触发 ReQuery（经典坑）。**也不要用 `DispatcherTimer`**——若插件 `Init` 在非 UI 线程被调用，它会绑定到不泵消息的线程而永不 tick。
- 多供应商：仅依赖 OpenAI 兼容协议；`AuthMode` 处理 Bearer / 自定义请求头 / 无鉴权三种情况，从而覆盖 Azure、Ollama（兼容层）等差异。
- Ollama 原生：`Provider.Ollama` 走 `/api/chat`，并从 `/api/tags` 发现本地模型。
- 超时与失败：`HttpClient.Timeout` 设为无限，统一由每次请求的「首 token 超时令牌」控制；超时会转为 `TimeoutException` 显式提示，避免被误判为用户取消而静默卡死。
- 设置持久化：使用 `API.LoadSettingJsonStorage<T>()` / `SaveSettingJsonStorage<T>()`。
