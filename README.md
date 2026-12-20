# Flow.Launcher.Plugin.StreamingAI

**English** | [简体中文](README.zh-CN.md)

A streaming AI chat plugin for Flow Launcher.

Type a question, press Enter, and watch the response appear character by character in the results list. The response so far is shown live in the preview panel. It supports multi-turn conversations, generation cancellation, and one-click copying.

The plugin is designed to be **provider-agnostic**. It supports the OpenAI-compatible `/chat/completions` streaming API (`stream: true` + SSE), allowing you to connect to almost any major AI provider by configuring the endpoint, authentication method, and model name.

It also includes a **native Ollama mode**, which uses Ollama's own `/api/chat` protocol and can automatically discover locally installed models through `/api/tags`.

> **Note:** The plugin's result items and settings panel are currently in Chinese. Where this README mentions a UI label, the actual Chinese label is shown first, with an English translation in parentheses.

## Supported Providers

| Provider | Mode | Authentication | Example Endpoint or Base URL |
| --- | --- | --- | --- |
| OpenAI | OpenAI Compatible | Bearer | `https://api.openai.com/v1/chat/completions` |
| Azure OpenAI | OpenAI Compatible | ApiKey (`api-key`) | `https://<res>.openai.azure.com/openai/deployments/<deploy>/chat/completions?api-version=<api-version>` |
| DeepSeek | OpenAI Compatible | Bearer | `https://api.deepseek.com/v1/chat/completions` |
| OpenRouter | OpenAI Compatible | Bearer | `https://openrouter.ai/api/v1/chat/completions` |
| Groq | OpenAI Compatible | Bearer | `https://api.groq.com/openai/v1/chat/completions` |
| Ollama (Local) | **Ollama Native** | None | `http://localhost:11434` (base URL; `/api/chat` is appended automatically) |
| Ollama (Local) | OpenAI Compatible | None | `http://localhost:11434/v1/chat/completions` |
| LM Studio (Local) | OpenAI Compatible | None | `http://localhost:1234/v1/chat/completions` |

Any provider offering an OpenAI-compatible API can be connected by simply entering its endpoint and API key. No code changes are required.

## Native Ollama Mode

Select **Ollama 原生** (Ollama Native) under **后端供应商** (Backend Provider) to enable this mode.

- Uses Ollama's native `POST /api/chat` endpoint with `stream: true`.
- Reads streaming responses line by line from `message.content`, without relying on Ollama's OpenAI compatibility layer.
- Authentication is automatically set to None and the API key fields are hidden.
- Click **从 Ollama 拉取模型列表** (Fetch Models from Ollama) to retrieve locally installed models from `{base URL}/api/tags` and populate the model dropdown. You can also enter a custom model name manually.
- The default base URL is `http://localhost:11434`, which can be changed to support remote Ollama instances or custom ports.
- Generation parameters are passed through Ollama's `options`, including `temperature` and `num_predict`.

> If you prefer the OpenAI-compatible API, you can also select OpenAI Compatible mode and use `http://localhost:11434/v1/chat/completions` as the endpoint. Both modes are supported. Native mode additionally provides automatic model discovery.

## Installation

### From the Flow Launcher Plugin Store

Search for **Streaming AI Chat** in Flow Launcher's Plugin Store and install it.

If the plugin is not listed in the store yet, use one of the options below.

Flow Launcher checks for plugin updates automatically (**Settings → General → Auto update plugins**, enabled by default) and notifies you when a newer version is available in the plugin manifest.

### From GitHub Releases

1. Download `Flow.Launcher.Plugin.StreamingAI.zip` from [GitHub Releases](https://github.com/Eanrach/Flow.Launcher.Plugin.StreamingAI/releases/latest).
2. Install it using either method:
   - In Flow Launcher, run `pm install <path-to>\Flow.Launcher.Plugin.StreamingAI.zip`; or
   - Extract the contents of the zip into a new folder under `%APPDATA%\FlowLauncher\Plugins\`, for example `%APPDATA%\FlowLauncher\Plugins\Streaming AI Chat\`. The folder name is arbitrary: Flow Launcher finds the plugin through the `plugin.json` at the root of the extracted files.
3. Restart Flow Launcher: run the built-in **Restart Flow Launcher** command, or exit from the tray and start Flow Launcher again.
4. The plugin is enabled by default. If needed, enable **Streaming AI Chat** under Settings → Plugins.

> Portable installs use `<Flow Launcher folder>\UserData\Plugins\` instead of `%APPDATA%\FlowLauncher\Plugins\`.

### From Source

Build the plugin (see [Building from Source](#building-from-source)), then copy all files from `bin/Release/` into a new folder under `%APPDATA%\FlowLauncher\Plugins\` and restart Flow Launcher.

## Usage

- The default action keyword is `ai`. You can customize it in Flow Launcher's plugin settings.
- Enter `ai Explain quantum computing in one sentence` and press Enter. The response will start streaming directly in the results list, with the full text appearing simultaneously in the preview panel.
- Press Enter on a response to copy the complete answer. `Ctrl+C` also works.
- Right-click a result to access:
  - **复制完整回复** (Copy Full Response) — shown when an answer exists
  - **清空对话** (Clear Conversation) — clears the conversation history and current answer
  - **打开设置** (Open Settings)
- While generating, click **⏹ 停止生成** (Stop Generation) to cancel the current request.
- Click **🔄 重新生成** (Regenerate) to resend the same question.
- Click **🗑 清空对话** (Clear Conversation) to reset the conversation context.
- Multi-turn conversations are supported. Previous messages are automatically included in subsequent requests as conversation context.

## Configuration

Open Flow Launcher Settings → Plugins → Streaming AI Chat → Settings.

Available settings:

- **后端供应商** (Backend Provider): `OpenAI 兼容` (OpenAI Compatible) or `Ollama 原生` (Ollama Native). Switching providers automatically shows or hides the relevant configuration fields.
- **API Endpoint**: Full `/chat/completions` URL for OpenAI-compatible providers.
- **鉴权方式** (Authentication Mode): Bearer, ApiKey, or None. Select None for local models.
- **API Key**: Used with Bearer or ApiKey authentication. Leave empty when authentication is disabled.
- **API Key 请求头名称** (API Key Header Name): Used in ApiKey mode. For Azure OpenAI, enter `api-key`.
- **Ollama 基址** (Ollama Base URL): Base URL for native Ollama connections, including the port (default `http://localhost:11434`).
- **从 Ollama 拉取模型列表** (Fetch Models from Ollama): Button that automatically discovers locally installed Ollama models.
- **模型名称** (Model Name): Select a model from the dropdown or enter one manually, such as `gpt-4o-mini`, `deepseek-chat`, or `llama3.2`.
- **系统提示词** (System Prompt)
- **温度** (Temperature)
- **最大 Token 数** (Maximum Tokens)
- **超时时间（秒）** (Timeout in Seconds)

The settings panel also includes a **测试连接** (Test Connection) button, which sends a minimal ping request to verify connectivity. Connection failures and timeouts are reported through a popup with the specific error information. **保存** (Save) persists the settings and **恢复默认** (Reset to Defaults) restores the defaults.

### Timeout and Error Handling

The plugin implements a dedicated **first-token timeout** mechanism. If no response data is received within the configured timeout period, the request is cancelled and the result list shows an error. This typically happens when the endpoint is unreachable, Ollama or another local service is not running, or the network is down.

Other failures — a missing or invalid API key (HTTP 401), other HTTP error statuses, or an error object returned by the API — are shown immediately in the result list as well. They are not timeout conditions. In the results list, errors appear as `⚠ 出错：…`.

Once the first response chunk arrives, the first-token timeout is automatically disabled. This means longer responses are not incorrectly terminated simply because generation takes additional time.

## Building from Source

Requirements:

- Windows 10 version 2004 (build 19041) or later (the plugin uses WPF and targets `net9.0-windows10.0.19041`)
- .NET 9 SDK
- `Flow.Launcher.Plugin` 5.3.2 (NuGet package, restored automatically by `dotnet build`)

```powershell
git clone https://github.com/Eanrach/Flow.Launcher.Plugin.StreamingAI.git
cd Flow.Launcher.Plugin.StreamingAI
dotnet build -c Release
```

Already have the repository? Run `dotnet build -c Release` from the repository root — the `.csproj` is at the root, not in a subfolder.

Build artifacts are generated in `bin/Release/`. The project has `AppendTargetFrameworkToOutputPath=false`, so no additional framework-specific subdirectory is created.

> Note: The output includes large WinRT dependencies such as `Microsoft.Windows.SDK.NET.dll` and `WinRT.Runtime.dll`. This is expected when targeting `net9.0-windows`. Copy these files together with the plugin.

## Releasing

Releases are built and published by GitHub Actions (`.github/workflows/publish-release.yml`). To publish a new version:

1. Update `Version` in `plugin.json` (and `<Version>` in `Flow.Launcher.Plugin.StreamingAI.csproj`) and keep the plugin metadata in sync.
2. Commit and push the change to `main`.
3. Push a matching tag, for example:

   ```powershell
   git tag v1.0.1
   git push origin v1.0.1
   ```

The workflow validates that the tag matches `plugin.json`, builds the plugin on Windows with the .NET 9 SDK, packages `Flow.Launcher.Plugin.StreamingAI.zip`, and attaches it to the GitHub release. This zip is the artifact referenced by `UrlDownload` in the Flow Launcher plugin manifest.

The Flow Launcher manifest updater runs on a schedule, detects the new release, and refreshes the store metadata from the `plugin.json` inside the zip. Once the plugin is listed in the store, no new manifest pull request is needed for a release.

## Project Structure

```text
Flow.Launcher.Plugin.StreamingAI/
├─ .github/workflows/publish-release.yml  # Builds and publishes a release when a version tag is pushed
├─ plugin.json                     # Plugin metadata (ID, keyword, entry point)
├─ Flow.Launcher.Plugin.StreamingAI.csproj
├─ Main.cs                         # Main plugin logic: streaming UI, conversations, cancellation, context reset, context menu
├─ Settings.cs                     # Settings model and authentication enums
├─ ChatService.cs                  # OpenAI-compatible streaming client, SSE parser, native Ollama /api/chat + /api/tags discovery, first-token timeout
├─ SettingsControl.cs              # WPF settings panel (built entirely in code)
├─ icon.png
├─ README.md
├─ README.zh-CN.md
└─ .gitignore
```

## Implementation Details

### Streaming UI Updates

- Uses a background `HttpClient` with `ResponseHeadersRead` and SSE parsing to process streaming responses incrementally.
- Extracts `delta.content` from incoming chunks and appends it to a shared `StringBuilder`.
- A `System.Timers.Timer` throttles UI refreshes to approximately 120 ms, avoiding excessive redraws.
- Each timer callback dispatches `API.ReQuery()` to the actual UI thread through the captured `SynchronizationContext`.

The UI synchronization context is captured in the UI-thread code paths that call `CaptureUiContext()` — `Query` and the send/stop result actions — and stored in `_uiContext`. The timer calls `_uiContext.Post(_ => _context.API.ReQuery(), null)`.

**Important:** Prefer capturing `SynchronizationContext.Current` on the UI thread. `Application.Current.Dispatcher` is only a fallback (`CaptureUiContext()` uses it when the current context is not a `DispatcherSynchronizationContext`); in the Flow Launcher plugin environment it can be `null`, causing UI updates to silently fail and the interface to remain stuck at "等待首个 token…" (Waiting for first token) until another manual `ReQuery` occurs.

Also, avoid using `DispatcherTimer`. If the plugin's `Init` method is invoked from a non-UI thread, the timer may bind to a thread without a running message loop and never tick.

### Multi-Provider Support

The OpenAI-compatible streaming protocol is used as the common integration layer.

The `AuthMode` implementation supports three authentication methods:

- Bearer token authentication.
- Custom API key header authentication.
- No authentication.

This allows the same client implementation to support providers with different authentication requirements, including Azure OpenAI and Ollama's OpenAI-compatible API.

### Native Ollama Integration

When `Provider.Ollama` is selected, the plugin switches to Ollama's native `/api/chat` endpoint and uses `/api/tags` to discover available local models.

Generation parameters are mapped to Ollama's native `options` object.

### Timeout Implementation

- `HttpClient.Timeout` is set to infinite.
- Each request uses its own first-token timeout cancellation token.
- A timeout is converted into an explicit `TimeoutException` and displayed as an error.
- User cancellation is handled separately, preventing timeouts from being mistaken for intentional cancellation.

This avoids silent failures and indefinite waiting when an endpoint is unavailable or fails to return the first token.

### Settings Persistence

Settings are persisted using Flow Launcher's built-in JSON storage methods:

- `API.LoadSettingJsonStorage<T>()`
- `API.SaveSettingJsonStorage<T>()`
