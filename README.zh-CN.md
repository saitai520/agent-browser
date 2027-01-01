# agent-browser

面向 AI Agent 的浏览器自动化工具：打开网页、以无障碍树的形式读取页面，然后在 shell 中对元素执行操作。

<p>
  <a href="https://vercel.com/labs#labs-products"><img alt="Vercel Labs Product" src="https://img.shields.io/badge/LABS-PRODUCT-0a0a0a.svg?style=for-the-badge&amp;logo=Vercel&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-browser"><img alt="npm version: agent-browser" src="https://img.shields.io/npm/v/agent-browser.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://github.com/vercel-labs/agent-browser/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/github/license/vercel-labs/agent-browser.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-browser"><img alt="npm downloads per month: agent-browser" src="https://img.shields.io/npm/dm/agent-browser.svg?style=for-the-badge&amp;labelColor=000000&amp;label=npm%20downloads" height="28"></a>
  <a href="https://skills.sh/vercel-labs/agent-browser"><img alt="skills.sh" src="https://skills.sh/b/vercel-labs/agent-browser?style=for-the-badge" height="28"></a>
</p>

agent-browser 是一个原生 Rust CLI，让 AI Agent 一次一条命令地驱动浏览器。`snapshot` 以紧凑的文本形式返回页面，并为每个元素分配一个 `@e1` 这样的 ref。Agent 对 ref 执行操作，再次读取页面确认结果，然后重复这个过程。浏览器在多条命令之间保持打开，因此每一步只是一次简短的 shell 调用。

## 安装

```bash
npm install -g agent-browser
agent-browser install           # 仅首次运行时下载 Chrome for Testing
```

- **Homebrew：** `brew install agent-browser`，然后执行 `agent-browser install`。
- **Linux：** `agent-browser install --with-deps` 会同时安装浏览器所需的系统库。
- **免安装：** `npx agent-browser open example.com`。

项目内安装、从源码构建、`upgrade` 和 `doctor` 见[安装文档](https://agent-browser.dev/installation)。

## 快速上手

```bash
agent-browser open example.com
agent-browser snapshot -i       # 只看交互元素，每个元素带一个 ref
agent-browser click @e1         # 对快照中的 ref 执行操作
agent-browser get url           # 检查结果
agent-browser close
```

`example.com` 的快照输出：

```
- link "Learn more" [ref=e1]
```

- ref 描述的是快照那一刻的页面。页面发生导航或 DOM 变化后，先重新快照再使用 ref。
- CSS 选择器、文本、XPath 和语义定位同样可用，例如 `agent-browser find role button click --name "Submit"`。见[选择器文档](https://agent-browser.dev/selectors)。
- 当目标元素被隐藏、禁用、位于视口之外，或被其他元素（如 consent banner）遮挡时，click 会直接报错而不是假装成功。先关掉遮挡元素，重新快照，再重试。

完整教程见[快速上手文档](https://agent-browser.dev/quick-start)。

## 工作原理

CLI 把每条命令发给一个后台守护进程，守护进程在第一条命令时启动，并通过 Chrome DevTools Protocol 控制浏览器。每个 `--session` 拥有独立的守护进程和浏览器。默认情况下，守护进程在一小时无命令后关闭无头浏览器并退出，退出前在配置了[会话持久化](https://agent-browser.dev/sessions)时先保存状态。

默认浏览器是 Chrome for Testing。你也可以用 `--cdp` 或 `--auto-connect` 连接到正在运行的 Chrome（见 [CDP 模式](https://agent-browser.dev/cdp-mode)），用 `--engine` 选择 [Lightpanda](https://agent-browser.dev/engines/lightpanda) 或 [Obscura](https://agent-browser.dev/engines/obscura) 引擎，在 [iOS 模拟器](https://agent-browser.dev/ios)中驱动 Mobile Safari，或使用云浏览器服务商，如 [Browserbase](https://agent-browser.dev/providers/browserbase)、[Browserless](https://agent-browser.dev/providers/browserless)、[Browser Use](https://agent-browser.dev/providers/browser-use)、[Kernel](https://agent-browser.dev/providers/kernel) 和 [AgentCore](https://agent-browser.dev/providers/agentcore)。

Firefox 引擎指南见 [Firefox engine guide](https://agent-browser.dev/engines/firefox)。

## 面向 AI Agent

CLI 自带与其版本匹配的 skills：

```bash
agent-browser skills get core                 # 核心循环、refs、等待、常见工作流
agent-browser skills get core --ref commands  # 单个参考，例如完整的命令列表
agent-browser skills get core --full          # 附带完整命令参考和模板
agent-browser skills list                     # 专项 skill：electron、slack、dogfood 等
```

从 [skills.sh](https://skills.sh/vercel-labs/agent-browser) 把发现用的 skill 安装到 Agent 运行环境中：

```bash
npx skills add vercel-labs/agent-browser
```

安装的 skill 是一个轻量入口，告诉 Agent 去加载 `agent-browser skills get core`，因此其指令始终与已安装的 CLI 版本一致。也可以在 `AGENTS.md` 中加入：

```markdown
Use `agent-browser` for browser automation. Before the first use, run
`agent-browser skills get core` and follow it.
```

对于 MCP 客户端，`agent-browser mcp` 会启动一个基于 stdio 的 MCP 服务器。见 [MCP server](https://agent-browser.dev/commands#mcp-server)。

## 命令

运行 `agent-browser --help` 查看完整列表，或用 `agent-browser <command> --help` 查看单条命令。

| 分组 | 命令 | 文档 |
|---|---|---|
| 导航与读取 | `open`, `back`, `forward`, `reload`, `read`, `snapshot`, `get`, `is` | [Core](https://agent-browser.dev/commands#core), [Snapshots](https://agent-browser.dev/snapshots) |
| 交互 | `click`, `dblclick`, `fill`, `type`, `press`, `keyboard`, `hover`, `focus`, `select`, `check`, `uncheck`, `scroll`, `drag`, `upload`, `mouse`, `find` | [Core](https://agent-browser.dev/commands#core), [Find elements](https://agent-browser.dev/commands#find-elements) |
| 等待 | `wait` | [Wait](https://agent-browser.dev/commands#wait) |
| 截取 | `screenshot`, `pdf`, `record`, `download`, `diff` | [Recording](https://agent-browser.dev/recording), [Diffing](https://agent-browser.dev/diffing), [Files](https://agent-browser.dev/files) |
| 页面与网络状态 | `cookies`, `storage`, `network`, `set`, `clipboard`, `eval`, `pushstate` | [Network](https://agent-browser.dev/network), [Settings](https://agent-browser.dev/commands#settings) |
| 标签页、frame 与对话框 | `tab`, `frame`, `dialog` | [Tabs and frames](https://agent-browser.dev/commands#tabs-frames) |
| 调试与性能 | `console`, `errors`, `highlight`, `inspect`, `trace`, `profiler`, `vitals`, `react`, `a11y` | [Debugging](https://agent-browser.dev/debugging), [Profiler](https://agent-browser.dev/profiler), [React](https://agent-browser.dev/react) |
| 会话与认证 | `session`, `state`, `auth`, `profiles`, `confirm`, `deny` | [Sessions](https://agent-browser.dev/sessions), [Security](https://agent-browser.dev/security) |
| Agent 与集成 | `skills`, `mcp`, `webmcp`, `flow`, `chat`, `batch`, `plugin` | [Skills](https://agent-browser.dev/skills), [WebMCP](https://agent-browser.dev/webmcp), [Plugins](https://agent-browser.dev/plugins) |
| 观察 | `stream`, `dashboard`, `pip` | [Streaming](https://agent-browser.dev/streaming), [Dashboard](https://agent-browser.dev/dashboard) |
| 安装配置 | `install`, `upgrade`, `doctor`, `connect`, `close` | [Installation](https://agent-browser.dev/installation) |

命令行标志、环境变量和 `agent-browser.json` 见[配置文档](https://agent-browser.dev/configuration)。

## 平台

提供 macOS（ARM64、x64）、Linux（ARM64、x64，glibc 和 musl）和 Windows（x64）的原生二进制。npm 包会自动选择适配当前主机的二进制。

## 开发

从源码构建需要 Node.js 24 或更高版本、pnpm 11 或更高版本，以及 Rust：

```bash
pnpm install
pnpm build:source               # 构建 dashboard、原生 CLI 和 macOS PiP 助手
pnpm link --global
agent-browser install
```

在 `cli/` 目录运行 Rust 检查：

```bash
cargo fmt -- --check
cargo clippy
cargo test
cargo test e2e -- --ignored --test-threads=1   # 启动真实的无头 Chrome
```

[AGENTS.md](AGENTS.md) 列出了每次改动需要同步更新的文件、文档检查项和发布流程。

## 文档

- [agent-browser.dev](https://agent-browser.dev)：介绍、指南和参考
- [Commands](https://agent-browser.dev/commands) 与 [Configuration](https://agent-browser.dev/configuration)
- [Security](https://agent-browser.dev/security)：auth vault、域名白名单、操作策略和内容边界
- [Next.js and Vercel](https://agent-browser.dev/next) 与 [eve](https://agent-browser.dev/eve)：在 Vercel Sandbox 和 eve Agent 中运行 agent-browser
- [Changelog](CHANGELOG.md)

## 许可证

Apache-2.0
