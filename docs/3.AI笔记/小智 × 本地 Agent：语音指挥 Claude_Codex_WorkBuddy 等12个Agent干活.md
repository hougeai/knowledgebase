前面分享过怎么把 `小智` 和 AI Agent 网关打通。

[小智 × OpenClaw：语音指挥你的 AI 军团，无需公网 IP](https://zhuanlan.zhihu.com/p/2047948271344264122)

[小智 × Hermes：你的 AI 管家，越用越聪明](https://zhuanlan.zhihu.com/p/2049035350635499844)

这条路有个共同前提，Agent 得是一个网关。

`OpenClaw` 和 `Hermes` 都有插件机制，所以我给它们做了插件，就能连上小智Pro服务端。

但，这样的网关是少数。

`Claude Code`、`Codex`、`Qwen Code`、`Kimi Code`、`OpenCode`、`CodeBuddy`，它们没有插件目录，只有命令行程序。

这批 Agent 恰是今年长得最快的，也都把 ACP 模式做了进去。

既然都有 ACP，何不写一个本地小程序，用 ACP 把这批 Agent 拉起来？

这样，服务端就只需维护一套接入协议，脏活都留在本地。

这就是 `XiaozhiPro Agent Connector`，代码已开源：
> https://github.com/hougeai/xiaozhi-pro-connector

今日分享，聊聊它到底解决了什么问题，以及怎么把本机这些 Agent 接进来。

## 1. 三条路的区别

| 对比项 | Connector（新） | 插件版（旧） | API 版（旧） |
|--------|----------------|-------------|-------------|
| 支持范围 | 12 种本地 Agent | 仅 OpenClaw / Hermes | 仅 OpenClaw |
| 网络要求 | 无需公网 IP | 无需公网 IP | Agent 需公网可访问 |
| 连接方式 | Connector 主动 WS 连出 | 插件主动 WS 连出 | 服务端调 HTTP API |
| 配置方式 | 一条环境变量 | 装插件 + 改配置文件 + 重启网关 | 控制台填 Gateway URL + Token |
| 服务端维护 | 一套协议 | 每家一份插件 | 每家一套 API 适配 |
| 消息延迟 | 实时推送 | 实时推送 | 异步轮询 |

插件版和 API 版这两个入口，已经从控制台撤掉了，能力全部并到 Connector。

![agent接入](https://i-blog.csdnimg.cn/img_convert/9df2583a8d1d9167401e8ea46383b1a8.png)

## 2. 怎么工作的

设备和本地 Agent 不直接相连，消息都走小智Pro 服务端中转，本地 Agent 由你电脑上的 Connector 主动接入。

```
小智Pro服务端 <──(WebSocket)──> Connector（你的电脑）
    ↑                              │
    │ 指令 / 回复                   │ ACP over stdio
    │                              v
 小智设备                       本地 Agent
```

Connector 干的是两头翻译。

往里它用 ACP 跟 Agent 说话：起进程、开 session、发 prompt、收结果；往外它跟服务端维持一条 WS。

举个例子，一条语音指令走完全程：

```
小智设备 ────> 小智Pro服务端 <──(WebSocket)──> Connector（ACP 拉起本地 Agent）
                        │                        │
小智设备 <──── 小智Pro服务端 <──(WS 实时推送)──────┘
```

1. 你对设备说「让 Claude Code 总结一下这个仓库的代码结构」
2. 设备端调 `self.agent.send`，消息到服务端
3. 服务端查 `claude` 这个 Agent 的连接，把消息推下去
4. Connector 收到后通过 ACP 发给本地 `claude-agent-acp` 子进程，Agent 开始干活
5. Agent 把结果回给 Connector，Connector 原路推回服务端
6. 服务端把内容推给设备

全程你不用管公网、端口、内网穿透。

核心优势如下：

| 特性 | 说明 |
|------|------|
| 自动探测 | 扫描本机已装的 Agent，不用配启动命令 |
| 多 Agent | 一个进程同时接多个，每个独立子进程 |
| 多机分工 | 不同 Agent 可以分散在不同机器上 |
| 双向桥接 | ACP stdio 与 WebSocket 互转，支持流式 |
| 心跳保活 | 30 秒一次心跳，60 秒无响应判失效 |
| 自动重连 | 断线后自动重连，不用管 |
| 两份实现 | Node.js 和 Python 都能跑，功能一致 |

## 3. 怎么用

### 3.1 太长不看版

把下面这段直接发给你本地的 Agent，让它自己装。

> 帮我装小智Pro的 Agent Connector 并跑起来：
>
> 1. `npm install -g @xiaozhi-pro/connector`
> 2. API 密钥我自己在 https://xzp.qlcloud.top/user-center/api 创建，给你
> 3. `export XIAOZHI_PRO_TOKEN=我的密钥`
> 4. 先在前台跑一次 `xiaozhi-pro-connector`，按提示选择要接入的 Agent，选择结果会存到 `~/.xiaozhi-pro/connector.json`
> 5. 之后再后台跑起来：`nohup xiaozhi-pro-connector >> connector.log 2>&1 &`
> 6. 启动日志里如果没探测到我想要的那个 Agent，检查它是不是命令行版本、ACP 模式能不能单独跑通

### 3.2 手动版

**第一步：获取 API 密钥**

> 前往：https://xzp.qlcloud.top/user-center/api

这是 Connector 连服务端的唯一凭证，别外传。

**第二步：装 Connector**

两种方式二选一：

**方式 A：Node.js，要求 Node 20 以上**

```bash
npm install -g @xiaozhi-pro/connector
```

**方式 B：Python，要求 Python 3.10 以上**

```bash
git clone https://github.com/hougeai/xiaozhi-pro-connector.git
cd xiaozhi-pro-connector/python-connector
uv sync
```

**第三步：启动**

**方式 A：Node.js**

```bash
export XIAOZHI_PRO_TOKEN=你的API密钥
xiaozhi-pro-connector
```

**方式 B：Python**

```bash
export XIAOZHI_PRO_TOKEN=你的API密钥
uv run xiaozhi-pro-connector
```

启动后它自己扫本机，日志会打探测到几个 Agent。

![Connector 自动探测本地 Agent](https://i-blog.csdnimg.cn/img_convert/65358b6d34d3da41211ad055d3316b99.webp?x-oss-process=image/format,png)

首次运行，它会列出探测到的 Agent 让你选择（括号里是 Agent ID）：

```text
检测到以下 Agent，选择要接入小智的（输入编号，多个用逗号分隔，直接回车全选）：

  1. Claude Code  (claude)
  2. Codex  (codex)
  3. Hermes  (hermes)

> 1,3
```

选择结果写进配置文件，之后每次启动直接按配置接入。

不想走交互，或者要改已保存的选择，可以用这几个参数：

- `xiaozhi-pro-connector --agents claude,codex`：本次只接指定的，不写配置
- `xiaozhi-pro-connector --agents claude,codex --save`：同上，并写入配置
- `xiaozhi-pro-connector --reset`：清空已保存的选择，重新选一次

**第四步：验证**
> 前往：https://xzp.qlcloud.top/tools/agent

控制台「指挥Agent」页面，接入的 Agent 卡片会变绿，点卡片能看这个 Agent 的对话记录。

![控制台 Agent 卡片在线状态](https://i-blog.csdnimg.cn/img_convert/ccb861b553a3109af5febae2615f95b7.webp?x-oss-process=image/format,png)

**第五步：测一条**

页面底部选一个目标设备，输入内容点发送。

稍等一下点「刷新记录」看 Agent 的回复。这一步跑通，语音那条链路就通了。

![控制台对话记录](https://i-blog.csdnimg.cn/img_convert/f2bd6a41e99025d785d1c2d56557fcc1.webp?x-oss-process=image/format,png)

![Connector 日志](https://i-blog.csdnimg.cn/img_convert/1884fcc351a91717dafce9447b0e40e9.webp?x-oss-process=image/format,png)

### 3.3 后台常驻版

Agent 选择必须在前台做完：要么已经有配置文件，要么用 `--agents` 显式指定，否则后台启动会直接报错提示。

`Linux / macOS`：

```bash
export XIAOZHI_PRO_TOKEN=你的API密钥
nohup xiaozhi-pro-connector >> connector.log 2>&1 &
# 停止
pkill -f xiaozhi-pro-connector
```

`Windows` 打开PowerShell：

```powershell
$env:XIAOZHI_PRO_TOKEN='你的API密钥'
Start-Process xiaozhi-pro-connector -WindowStyle Hidden -RedirectStandardOutput connector.log -RedirectStandardError connector.err.log
# 停止
Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -match 'xiaozhi-pro-connector' } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

### 3.4 语音操控示例

配好之后，直接对小智说：

```
- '让 Claude Code 总结一下这个仓库的代码结构'
- '让 Hermes 立刻完成今天的AI资讯整理任务'
- '问问欧克劳现在都有哪些定时任务'
```

Agent 回话后服务端推给设备，设备播报出来。

![语音指挥本地 Agent](https://i-blog.csdnimg.cn/img_convert/80ebe3d0cddc7f2e04d3bb8b76fbfef3.webp?x-oss-process=image/format,png)

### 3.5 支持哪些 Agent

当前版本，支持的 Agent 如下：

| Agent | ID | Connector 探测的命令 |
|-------|----|---------------------|
| OpenClaw | `openclaw` | `openclaw acp` |
| Hermes | `hermes` | `hermes acp --accept-hooks` |
| Codex | `codex` | `codex-acp` |
| Claude Code | `claude` | `claude-agent-acp` |
| Qwen Code | `qwen` | `qwen --acp` |
| OpenCode | `opencode` | `opencode acp` |
| Qoder | `qoder` | `qodercli --acp` |
| MiniMax Code | `minimax` | `mcode acp` |
| Kimi Code | `kimi` | `kimi acp` |
| CodeBuddy | `codebuddy` | `codebuddy --acp` |
| DeepSeek Harness | `deepseek` | `dsh --profile acp` |
| Pi | `pi` | `pi-acp` |

右边这一列你不用敲。Connector 认的是本机 PATH 里有没有可执行文件，缺适配器时它会用 `npx` 拉一份。

顺便提一嘴，桌面版 `WorkBuddy` 底层就是 `CodeBuddy`，一样能接进来。

### 3.6 支持多台机器

一台机器跑一个 Connector，能同时接这台机器上所有已装的 Agent。

多台机器也各跑各的，只要接的是不同 Agent，互不打扰。

比如，台式机挂着 `Claude Code` 跑代码，笔记本接 `OpenClaw` 管日程，两台都在线，设备一句话就能找到对应那台。

但，同一个 Agent 只允许一台机器接入。第二台连上来会被直接拒掉，提示已在其他机器接入。

## 写在最后

本地 Agent 的优势主要体现在：能干长活。

改代码、查资料、跑定时任务，但麻烦的是得守着电脑，打开终端敲指令。

现在用嘴就行。

欢迎体验 `小智Pro` 更多功能，请戳👇：

> https://xzp.qlcloud.top

固件建议更到 v2.6.0.1 以上：

> https://github.com/hougeai/xiaozhiPro/releases

![图片](https://i-blog.csdnimg.cn/img_convert/8abe3675ff9f008c67151bdf9050d7c8.jpeg)

目前，小智Pro设备端代码也已开源，如您有自己的板子，欢迎自行下载编译：

> https://github.com/hougeai/xiaozhiPro/tree/dev

有任何问题，欢迎进群交流。

