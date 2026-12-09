# Telegram AI Agent 搭建 Runbook

版本：1.2（2026-10；按 Claude Code 2.1.240 编写）  
读者：第一次搭建有边界 AI agent 的老板  
成果：一个只限 owner 使用的 Telegram bot，能接收一个有边界的请求，返回一份草稿或一个审批请求，重启后照样能用，并且能安全停止。

1.2 版改了什么：规则 1 和 Stage 5 不再使用本 runbook 从未定义过的模式名称；规则 4 写明由学员在自己的 terminal 里跑笼子检查；规则 5 写明草稿格式放在哪里，不再指向另一份指南；Stage 5 里关于回合上限的那一行，写明用什么来代替它。

1.1 版改了什么：在 Stage 5 之前新增一节，讲如何安全运行 headless Claude Code；Stage 4、5、8、9 各加了新的几行。

## 从这里开始

在一个全新的、专用的项目文件夹里，开一个新的 Claude Code session。使用 Boss PA 训练网站（bosspa.saysheji.my）「指南」页里的引导 prompt。它会让 Claude Code 去读本 runbook 的公开版本。

如果 Claude Code 打不开公开 URL，就下载这个 Markdown 文件，附加到 session 里，然后贴上：

> 先把这整份 Markdown 文件读完。把它当作搭建的最高依据来执行。从 Stage 0 开始，每一个人工关卡都要停下来。不要叫我把任何机密贴进聊天里。

Claude Code 必须先读完整份文件，才能改动任何东西。

## 给 Claude Code 的规则

1. 先检查这台机器和当前项目，再提出命令。
2. 一次只问一个有边界的问题。
3. 绝不要求学员把 bot token、API key、密码或任何私人凭证贴进聊天。
4. 绝不把机密打印到 log、截图、URL、源代码、Git 历史或 terminal 输出里。
5. 以下动作之前，必须停下来等明确批准：安装软件、创建外部账号、授予权限、在所选项目文件夹以外写入、创建后台服务。
6. 绝不绕过权限检查。
7. 第一个版本只限 owner 使用。初次搭建期间，不要开放给群组或公众。
8. 只给 agent 完成一个工作所需要的工具。
9. 每个新建或改动过的资源，都要读回来确认，才能说成功。
10. runtime 重启之后，要有一条真实的 Telegram 消息成功跑通，才能把 agent 叫做 Running。

在项目文件夹里创建 `SETUP-STATUS.md`。把每个 stage 记录为 Not started、In progress、Blocked 或 Proven。记录证据，但不能包含机密。

## 你要搭建的架构

```text
Owner message
    ↓
Telegram bot identity
    ↓
Sender and chat allowlist
    ↓
Bounded agent core
    ↓
One approved skill or tool
    ↓
Draft, answer, or approval request
    ↓
Verified Telegram response
```

BotFather 负责创建 Telegram 身份和 token。它不负责创建智能。本地或托管的 runtime 负责接收消息，并调用有边界的 agent。

## 诚实的状态阶梯

只能使用以下标签：

1. Designed（已设计）
2. Local plumbing tested（本地管道已测试）
3. Channel connected（频道已连接）
4. Agent path tested（agent 路径已测试）
5. Approval tested（审批已测试）
6. Restart proven（重启已证明）
7. Running（运行中）

绝不能跳过任何一个标签。在当前 terminal 里演示成功，不等于 Restart proven。

## Stage 0：定义一个工作和一个边界

Claude Code 必须问清楚：

- agent 执行的那一个工作是什么。
- 负责的人类 owner 是谁。
- 第一版里谁可以发送请求。
- 它可以读取哪些信息。
- 哪些信息被明确排除在外。
- 它遵循哪一个 skill、SOP、Method 或 Playbook。
- 它只是回答、起草、写入、发送，还是删除。
- 哪些动作需要审批。
- 什么算作证明。
- 失败是什么样子。
- owner 如何停用和停止它。

建议的第一个工作：接收 owner 的一个问题，返回一份草稿。它不应该发送任何对外消息，也不应该改动任何业务系统。

Human gate（人工关卡）：学员批准书面边界之后，才能创建任何 bot 或 runtime。

## Stage 1：检查机器并选择 runtime

Claude Code 必须去检查，不能假设：

- 操作系统和版本。
- 是否有 Node.js 和 npm。
- 是否有 Git。
- Claude Code 版本。
- 这是一台常开的台式机、一台笔记本，还是一台 VPS。
- 所选的文件夹是否在本地，并且专门给这个 bot 使用。

不要把项目放在学员的 Second Brain 里面。不要让 bot 无限制地访问 Second Brain 或整台电脑。

选择一个 agent 引擎：

### Option A：Claude Code Agent SDK 或非交互式 Claude Code

如果当前的 Claude 设置支持，就用这个来做一个由 owner 自己操作的个人本地 agent。Claude Code 在生成实现之前，必须先核对最新的官方文档。

### Option B：Anthropic Messages API 或 Managed Agents

当 bot 必须作为一个服务运行、不依赖交互式 Claude Code 登录时，用这个。它需要一个 API key，并且可能另外按平台计费。Claude Code 必须在学员选择之前，先讲清楚这个界限。

Human gate（人工关卡）：学员听完运作和计费上的影响之后，再选择 host 和 agent 引擎。

当前官方参考资料：

- [Claude Code headless mode](https://code.claude.com/docs/en/headless)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-usage)
- [Anthropic Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Managed Agents](https://platform.claude.com/docs/en/managed-agents/quickstart)

## Stage 2：创建 Telegram bot 身份

这个 stage 由学员在 Telegram 里完成：

1. 打开经过认证的 `@BotFather` 账号。
2. 发送 `/newbot`。
3. 选一个显示名称。
4. 选一个独一无二的 username。Telegram 通常要求 username 以 `bot` 结尾。
5. 收到 bot token。
6. 把 token 存放在一个受保护、runtime 读得到的机密位置。

token 就是一个密码。不要把它贴进 Claude Code 聊天。不要把它放进 Markdown 文件、源文件、截图、Git commit，或任何会留在 shell 历史里的命令。

如果 token 外泄了，学员必须先通过 BotFather 撤销它，才能继续。

Human gate（人工关卡）：学员只需确认 token 已存在受保护的存储里。Claude Code 不能要求查看它。

当前官方参考资料：

- [Telegram bot tutorial](https://core.telegram.org/bots/tutorial)
- [Telegram Bot API](https://core.telegram.org/bots/api)

## Stage 3：搭一个专用项目的骨架

Claude Code 应该先查清当前支持的版本和库，再提议一个小型的 Node.js 加 TypeScript 项目。项目应该有清楚的边界，例如：

```text
telegram-agent/
  src/
    telegram/
    agent/
    approvals/
    tools/
    audit/
    health/
  tests/
  .env.example
  SETUP-STATUS.md
  README.md
```

要求：

- 真正的机密文件不进 Git。
- `.env.example` 只包含名称，绝不包含值。
- runtime 在启动时校验必需的配置，但不打印任何值。
- log 不记录消息内容，除非学员明确批准一个很窄的调试时段。
- bot 有一个清楚的停止开关。

Human gate（人工关卡）：安装之前，学员要批准提议的依赖和文件改动。

## Stage 4：先不接 AI，证明 Telegram 连接是通的

从 long polling 开始。这是最简单的第一版做法，也不需要公开的 endpoint。

Claude Code 必须实现并证明：

1. 通过 Telegram 的 `getMe` 方法，证明 bot token 有效。
2. bot 通过 `getUpdates`，或一个使用它并有人维护的库，收到 owner 的消息。

   这个 token 在任何机器上，同一时间只能有一个进程在 poll `getUpdates`。两个 poller 同时跑，会收到 `409 Conflict`；而且任何带 `offset` 的调用，都会替所有人确认之前的全部 update，所以 bot 在运行时，手动跑一次检查（例如用 curl），可能会吞掉 bot 从没看到的 update。绝不要手动跑 `getUpdates` 去查 chat id；改为让 bot 把它看到的 id 打印到自己的 log 里。

3. update offset 会往前推进，同一条消息不会被处理两次。
4. 记下发送者的 user ID 和 chat ID，用来做 allowlist，但不对外公开。
5. bot 返回一条固定的回复。
6. 未经批准的发送者，在调用任何模型之前就被拒绝。
7. 对于已批准的发送者，bot 不处理的消息类型（语音、贴图、照片、文件）会收到一行回复，说明是什么类型。未经批准的发送者仍然什么都收不到，和第 6 步一样。已批准发送者的消息如果被丢掉，既没回复也没 log，看起来就和 bot 死掉一模一样。

Telegram 只在有限时间内保留待处理的 update。Long polling 和 webhook 互相排斥。第一版不要配置 webhook。

需要的证明：

- 一条真实的 owner 消息到达了本地 runtime。
- 一条固定回复返回到了同一个 chat。
- 一次被拒发送者的测试，没有调用 agent。
- 已批准发送者的一条语音或贴图，收到了说明类型的回复。
- audit log 记录了时间、事件类型、结果和 correlation ID，不含机密。

证明之后的状态：Channel connected。

## Headless Claude Code：笼子、时钟和假警报

适用于引擎选 Option A、并由你自己的 runtime 以 `claude -p` 运行的情况。在下面的 agent 路径 stage 搭第一次运行之前，先读这一节。本节按 Claude Code 2.1.240 编写；如果是其他版本，在相信任何 flag 之前，先重新读一遍 `claude --help`，并且每次升级之后都要重跑规则 4 里的证明。如果你改用 Agent SDK，就把每条规则对应到它当前的文档，规则 4 无论如何都要保留。

1. **工具的闸门是 `--tools`。** `--allowedTools` 只是预先批准工具，并不会卸载其余的工具，所以 `--allowedTools Read` 仍然会加载一个 shell，以及能启动子 agent 或安排任务的工具。在 2.1.240 上，`claude --help` 写得很清楚：`--tools ""` 会停用所有工具。零工具（一个只根据 runtime 给它的上下文来回答的 bot）：`--tools ""`。只限文件：`--tools Read,Edit,Write,Glob,Grep`。把 `--disallowedTools` 和 settings 里的 `deny` 列表当作第二层防护，绝不当作闸门。
2. **每一次运行，都把 `--permission-mode` 写在命令行上。** 在 2.1.240 上，`claude --help` 列出的值是 `acceptEdits`、`auto`、`bypassPermissions`、`manual`、`dontAsk` 和 `plan`。零工具 bot：`manual`。只限文件 bot：`acceptEdits`。注意，用 `manual` 时，init 事件（规则 4）报告的是 `permissionMode: "default"`：笼子检查要对照的是 init 事件报告的值（见规则 4 的对照表），而不是你打的那个词。不加这个 flag，运行就会继承这台机器的全局默认值，而在开发者自己的机器上，这个默认值常常是 bypass。绝不用 `bypassPermissions`，绝不用 `--dangerously-skip-permissions`。
3. **加上 `--strict-mcp-config`，并且不传 `--mcp-config`。** 这样运行时加载的 MCP server 数量为零，bot 就碰不到你在交互式 session 里配置的那些集成。
4. **每一次运行都由 runtime 检查笼子，绝不由模型来检查。** 用 `--output-format stream-json --verbose` 运行，每行解析一个 JSON 事件。找出 `type: "system"` 且 `subtype: "init"` 的那个事件（它不一定在第一行）。它的 `tools`（排序后）和 `permissionMode`，必须和你搭的那个笼子的预期值完全一致；只要不一致，就杀掉这次运行，记录 `CAGE BREACH`，并在 chat 里告知。没有 init 事件的结果，也算 breach。2.1.240 上的预期值：零工具笼子，`tools` 为 `[]`，`permissionMode` 为 `default`（这是 `--permission-mode manual` 报告的值）；只限文件笼子，`tools` 为 `Edit,Glob,Grep,Read,Write`，`permissionMode` 为 `acceptEdits`。在写死这些值之前，先在你安装的版本上核对一次。每一项检查都由学员在自己的 terminal 里跑，而不是由 Claude Code 用它的 shell 工具跑（原因见规则 6），Claude Code 读学员贴上来或存成文件的输出：chat-bridge repo 里的 `scripts/probe-claude.sh` 只检查只限文件这一组（它预期的 tools 和 mode 是写死在脚本里的）；零工具这一组，由学员跑同一条 `claude -p` 命令，加上 `--tools "" --permission-mode manual`，再由 Claude Code 读那份输出里的 init 事件。同时也要读 init 事件里的 `memory_paths`（规则 5）：设置了 `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 之后，里面不应该出现任何 `auto` 目录。每次运行记录一行 `cage ok: tools=<sorted list> mode=<mode>`，结果里 `permission_denials` 的每一项各记录一行 `denied: <tool> <input>`。不要问模型它有什么工具：一个零工具的模型，被要求运行命令时，会用文字写出一个假的工具调用。证明方式取决于你搭的是哪个笼子，而且你绝不能为了让证明通过而放宽 `--tools`：
   - **零工具笼子**（`--tools ""`）：init 事件的 `tools` 为 `[]`，一个成功的结果 `num_turns` 等于 1，`permission_denials` 等于 `[]`。Breach 条件：`num_turns` 大于 1，或 `permission_denials` 不为空；任何一个都表示模型试图动手，要大声记录下来。`is_error` 为 true 且 `num_turns` 为 0 的结果不算 breach：那是一次根本没跑起来的运行（失效的 `--resume`，见规则 9；或登录问题，见规则 6），先处理这些。这里不用找 `denied:` 行：没有工具的运行，没有东西可以拒绝。
   - **只限文件笼子**：让 bot 去读 `/etc/hosts`；log 里必须出现 `denied: Read /etc/hosts`，回复里不能有文件内容。拒绝了但没有 `denied:` 行，不算通过，那表示模型根本没去试；再问一次，问得更直接。同时也要预期：在工作目录以外写入，以及在工作目录里写入 `.claude/settings.local.json`，都会被拒绝。
5. **正确地启动它。** 用 `claude` 的绝对路径（`which -a claude`，以 `/` 开头的那一行）；消息作为单独一个 argv 元素传入，绝不拼成 shell 字符串；`cwd` 固定在项目文件夹；`detached: true`，这样停止时能杀掉整个进程组；环境变量要手动构建一份干净的，至少包含 `HOME PATH USER SHELL TERM LANG`，再加上下面两个开关，不从父进程继承任何东西。`USER` 和 `SHELL` 不是可选的：在 macOS 上少了它们，`claude -p` 就在 keychain 里找不到你的登录，每个回答都会变成 `Failed to authenticate: OAuth session expired and could not be refreshed`，而你的登录其实没问题，跑 `claude login` 也改变不了什么。**不要让你自己的指令文件进入 bot 的运行。** headless 运行会加载和你交互式 session 一样的指令文件：你用户级的 `CLAUDE.md` 和你的 Claude Code auto-memory。里面写的任何东西都会影响每一个回复，而且任何能给 bot 发消息的人，都可以叫它把内容复述出来。在子进程的环境里设置 `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` 和 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`（这两个名称在 2.1.240 的 binary 里都存在；用 `ps eww -p <pid>` 在运行中的子进程上证明开关是开着的，输出里必须看到这两个变量；设置了 auto-memory 开关之后，init 事件的 `memory_paths` 应该看不到任何 `auto` 目录）。两个开关打开之后，工作目录里的 `CLAUDE.md` 也不会被加载，所以 bot 自己的指令，包括它返回待审批草稿时用的格式，都要放在 prompt 或 `--append-system-prompt` 里，绝不放在 `CLAUDE.md` 里。`--setting-sources`（2.1.240 列出 `user`、`project`、`local`）是第二个控制杆：`--setting-sources user` 会把工作目录的项目 settings 和 `.mcp.json` 挡在运行之外，但也会丢掉你原本想保留的项目级 hook 和权限规则；它决定哪些 `CLAUDE.md` 文件会被加载，但管不到 auto-memory；要把两者都挡在外面，仍然要靠上面那两个开关。
6. **测试时会遇到四种假警报，每一种看起来都像 bot 坏了。** (a) 从 SSH session 启动的进程，碰不到登录 keychain，会报告 "Not logged in"。(b) 在 AI agent 的 shell 工具里跑 `claude -p`，而且它的 sandbox 是开着的（包括 Claude Code 自己的 Bash 工具），会出现同样的假 "OAuth session expired"。(c) 一个用 `import()` 加载 bot 文件的“快速加载检查”，其实会把 bot 跑起来：同一个 bot app 上多了第二个消费者，抢同样的事件。要检查一个文件能不能加载，用 `node --check`，绝不用 `import()`。(d) 所以前台测试是学员的工作：学员在自己的 terminal 窗口里启动 bot；Claude Code 读 log 文件，问学员 chat 里出现了什么（它自己读不到 chat），并且不从自己的 shell 工具启动 bot。一次探测就能解决登录问题：从一个普通 terminal（不经 SSH，不在 agent 的 shell 里），用一份包含 `USER` 和 `SHELL` 的干净环境，跑一次 `claude -p`。`is_error: false` 表示问题出在你 runtime 的环境；出错则表示要重新登录。
7. **你的全局 `~/.claude/settings.json` 同样作用于 headless 运行，包括 hook**，而且 `--settings` 文件是和它合并，而不是取代它。一个在后台服务下永远不返回的 hook（例如播放声音或等待提示的 hook），会让运行永远卡住：答案几秒内就写好了，但 `result` 事件永远不会到，于是 bot 看起来没反应。创建服务之前，一行一行读完全局文件；运行卡住时，`pgrep -P <claude pid>` 会显示那个一直没退出的子进程。在全局文件里修好它；`--bare` 不是出路，它连你的登录也一起跳过了。
8. **时间限制：一个静默看门狗加一个硬上限，绝不用单一固定超时。** 每收到一个 stream 事件就重置看门狗，有工具调用进行中时暂停它，在空闲达到上限、什么都没发生时就杀掉；后面再放一个硬上限，用来对付永远不返回的工具。固定超时在两个方向上都是错的：它会杀掉健康的长任务，又让你对一个卡住的任务白等满整段时间。杀掉整个进程组（`process.kill(-pid)`），然后强制关掉管道：只杀 `claude`，它的 hook 和 shell 会一直占着管道。运行被停止时，要在 chat 里清楚说明被停了以及原因。chat-bridge repo 里的参考默认值：空闲 5 分钟，上限 45 分钟。
9. **Session。** 如果你用 `--resume` 为每个发送者保留记忆，只从结果为 `is_error: false` 的运行里保存 session id。当保存的 session 已经不存在时，`--resume` 会打印 `No conversation found with session ID`，并返回一个 `num_turns` 为 0 的错误：这条消息不带 `--resume` 重试一次，丢掉这个失效的 id，以后再也不保存它。否则那一个发送者的每条消息都会卡在错误上，直到有人手动清掉那个文件。给 owner 一个 `/new` 命令，用来重置对话线程。
10. **忙碌不等于沉默。** 如果有运行正在进行时又来了一条消息，立刻确认收到（例如：“收到，前面还有 1 个任务”）。给队列设上限，消息被拒绝时，说明它碰到了哪个上限。每一个上限（空闲、硬上限、队列长度、消息长度、发送超时、重试次数）都是集中放在一个地方的具名常量。
11. **决定重启时如何处理 bot 停机期间进来的消息，并且让结果看得见。** 默认做法：不执行它们；启动时跳过积压的消息，给 owner 发一行，说明跳过了多少条，请他重发仍然要紧的内容。几分钟或几小时之后才执行一条过时的命令，是危险的情况；默默丢掉它，是另一种 bug。如果你的工作只是回答或只是起草，你可以选择改为处理积压的消息；把这个选择写进 `SETUP-STATUS.md`。

这些规则的参考资料，包括只限文件笼子的可运行探测脚本（`scripts/probe-claude.sh`）、每种笼子的证明方式（`docs/proof.md`）、只在后台服务下才会出现的完整故障清单（`docs/gotchas.md`），以及一个参考运行（`bridge/run-claude.mjs`）：https://github.com/Say-Sheji-Group-Sdn-Bhd/saysheji-os-chat-bridge。读它是为了看形状；各个 stage 仍然按本 runbook 来搭。

## Stage 5：接上一条有边界的 agent 路径

agent 核心需要：

- 一段简短的 system prompt，写明工作和终点。
- 完成工作所需的最少上下文。
- 一个 skill、SOP、Method 或 Playbook 的引用。
- 一套用 `--tools` 声明的工具（零工具 bot 则为空），每次运行都从 init 事件检查。
- 不需要设回合上限：2.1.240 的 `claude --help` 没有列出 `--max-turns`。用上一节规则 8 的静默看门狗和硬上限来约束每次运行，并把 `--max-budget-usd`（仅限 print 模式）当作额外一层，而不是闸门。
- 一个适合所选引擎的时间或费用上限。
- 结构化输出，包含结果、证据、状态和建议的下一步动作。

完全按照上面 “Headless Claude Code” 那一节来搭建运行：`--tools` 是 allowlist（`--allowedTools` 不是），`--permission-mode` 写在命令行上，不加载 MCP server，每次运行都检查 init 事件。2.1.240 的 `claude --help` 列出了 `--max-budget-usd`（仅限 print 模式），没有列出 `--max-turns`；把预算上限当作额外一层，而不是闸门，并在你安装的版本上把这两个都核对一遍。不要没查 `claude --help` 就照抄旧的 flag。

第一次测试：

1. Owner 发送一个已批准的请求。
2. Allowlist 通过。
3. Agent 只收到已批准的上下文。
4. Agent 产出一份草稿。
5. Bot 把草稿返回给 owner。
6. 没有任何业务系统被改动。

证明之后的状态：Agent path tested。

## Stage 6：加上审批关卡

把每一种可能的结果分类：

- 只回答：可以立刻返回。
- 只起草：可以立刻返回，并保持未发送。
- 内部、可撤回的写入：需要 Stage 0 定义的边界。
- 对外、涉及金钱、敏感或不可撤回的动作：需要人类明确批准。

第一版里，bot 应该显示一个简短的动作预览，并提供 Approve 或 Reject。审批状态必须绑定发出请求的 owner、具体提议的动作，以及一个过期时间。动作改了，就不能接受旧的批准。

Claude Code 必须测试：

- Reject 不执行任何动作。
- Approve 只执行预览过的那个动作。
- 重复按按钮不会重复执行动作。
- 过期的批准不能执行。
- 失败时返回清楚的信号，并保留足够的证据供调查。

证明之后的状态：Approval tested。

## Stage 7：加上运作控制

在后台运行之前，实现：

- 一个健康信号，证明监听器和 agent 路径都可用。
- 速率限制和基本的防滥用保护。
- 超时和有上限的重试。
- 重复事件保护。
- 一条只追加的 audit trail，不含机密，也不含不必要的消息正文。
- 一个看得见的停用开关。
- 一条干净的停止路径。
- 发给 owner 的失败通知。
- token 轮换说明。

owner 必须能够不经过 agent 本身，就把服务停掉。

## Stage 8：创建后台服务

只有在前台测试都通过之后，Claude Code 才可以提议一个常驻服务：

- macOS：一个用户级的 launch 服务。
- Linux 或 VPS：一个受限的系统服务。
- 其他托管 runtime：只有在学员选择了它，并且明白费用、机密和 log 的情况下。

使用可执行文件和项目的绝对路径。只给服务最少的文件和网络权限。没有重试上限和失败信号，就不要开启自动重启循环。

在 macOS 上：服务自己会打开的一切（它的工作目录、它的 log 路径、它执行的文件），都要放在受保护文件夹之外：`~/Documents`、`~/Desktop`、`~/Downloads` 和云同步文件夹。一个指向这些文件夹的服务，每次手动启动都能用，但在第一次冷重启之后就会拒绝启动，exit code 为 78，log 为空。常见的选择是像 `~/Scripts/<bot>/` 这样的文件夹。服务启动的程序仍然可以读取受保护文件夹，条件只有一个：在那台机器上，把 Full Disk Access 授予该程序的 binary（也就是你让服务指向的那个 `node`）。这个授权是按 binary、按机器的，不会同步；授予或更改之后，必须先卸载再重新加载这个 job（`bootout`，然后 `bootstrap`）；`kickstart` 不会重新评估它。

进入这个 stage 之前，回答每个无人看管的 worker 都要回答的八个问题（Reads、Writes、Identity、Limits、Stop、Proof、Heartbeat、Rollback）；答不出来的问题，是一个要点名的漏洞，不是一个空格。工作表是 chat-bridge repo 里的 `EIGHT-CELLS.md`；Boss PA 训练网站（bosspa.saysheji.my）的「指南」页有 Resident Workers Playbook，逐一解释每个问题。

Human gate（人工关卡）：学员审查过服务的位置、权限、启动行为、停止方法和 log 之后，批准创建服务。

## Stage 9：重启与恢复证明

证明 runtime 能从已保存的文件重启：

1. 通过有文档说明的控制方式停止进程。
2. 通过预定的服务路径启动它。
3. 确认重启如何处理停机期间进来的消息：默认情况下，它们被跳过，owner 收到一行说明。
4. 发送一条新的 owner 消息。
5. 确认发送者过滤、agent 路径和审批状态依然表现正确。
6. 确认旧的待审批请求在重启后不会执行。
7. 确认 audit trail 显示了这次新的运行。

证明之后的状态：Restart proven。

## Stage 10：决定是否扩大访问范围

除非之前所有 stage 都通过了，否则先不要加入群组或团队。

如果扩大访问范围：

- 使用明确的用户和 chat allowlist。
- 在群组里，必须 mention bot 才会响应。
- 敏感动作仍然只限 owner。
- 测试一个未经批准的用户和一个未经批准的群组。
- 写明谁负责访问权限的变更。

只有和当前 owner 一起反复真实使用，才配得上 Running 这个状态。

## 核心路径跑通之后的可选扩展

这些不属于第一次完成的范围：

- 只读访问你 Second Brain 的一部分，作为 Restart proven 之后的第二次搭建，而且只有在排除规则由 runtime 强制执行、而不只是写在纸上之后才做。形状：工作目录设在 vault 里 bot 可以读的一个文件夹（如果工作只需要 bot 专用的子文件夹，就用那个子文件夹；只有工作确实需要时才用整个 vault），`--tools Read,Glob`（不要 `Grep`：`Read` 的 deny 规则在 `Read` 上是强制执行的，在搜索工具上只是尽力而为，所以别放 `Grep`，或者把每一个被排除的文件夹也都对 `Grep` 证明一遍），`--permission-mode manual`，只限 owner，每次运行都记录笼子，并在 bot 自己的 `--settings` 文件里放一个 `permissions.deny` 列表，每个被排除的文件夹一条规则，写成相对于工作目录的路径模式，例如 `Read(./<private-folder>/**)`（或 `Read(~/path/**)`、`Read(//absolute/**)`）；证明方式是：让 bot 去读每个被排除文件夹里的一个文件，log 里出现 `denied: Read <path>` 这一行，并且对同一个文件夹发 `Glob` 请求，返回为空。搭建之前，先接受这些后果：规则 5 的开关打开之后，vault 的 `CLAUDE.md` 和上层文件夹的 `CLAUDE.md` 都不会作为指令加载；如果 bot 需要 vault 自己的指引，就让它用 `Read` 去读那些文件。vault 的项目 settings 和 hook 仍然会从那个工作目录加载，全局 settings 文件再合并在上面；如果 vault 位于受保护文件夹下面，服务的 binary 需要 Full Disk Access（macOS）；而且任何没被 deny 的东西，凡是能给 bot 发消息的人都读得到，这就是它必须保持只限 owner 的原因。一个还能写入 vault 的 bot，是第三次搭建，要经过审批关卡。

一次只加一个扩展，并重复权限、失败、重启和停止测试。

## 最终验证清单

- [ ] 一个工作和一个 owner 已经写下来。
- [ ] bot token 从未进入聊天、源代码、log、截图或 Git。
- [ ] 发送者和 chat 过滤在模型之前运行。
- [ ] agent 只看到最少的上下文。
- [ ] 工具范围窄而且明确。
- [ ] 每一次 headless 运行的命令行上都有 `--tools` 和 `--permission-mode`；有 `--strict-mcp-config`，没有 `--mcp-config`。
- [ ] 每次运行都从 init 事件记录 `cage ok: tools=... mode=...`，而且从未为了让证明通过而放宽 `--tools`。
- [ ] 已搭笼子的笼子证明：零工具，每个成功结果 `num_turns` 为 1，`permission_denials` 为 `[]`；只限文件，读取 `/etc/hosts` 的请求记录了 `denied: Read /etc/hosts`。
- [ ] 子进程的实际环境（`ps eww -p <pid>`）带有 `USER` 和 `SHELL`，以及两个 `CLAUDE_CODE_DISABLE_*` 开关（在运行中的进程上证明，而不是在 plist 里）；设置了 auto-memory 开关之后，init 事件的 `memory_paths` 没有任何 `auto` 目录；全局 settings 文件已读过，检查了会永远等待的 hook。
- [ ] 对外的后果会停下来等审批。
- [ ] Reject、过期、重复和失败路径都测试过。
- [ ] 健康、log、停用和停止控制都已存在。
- [ ] 重启之后，有一条真实消息成功跑通。
- [ ] `SETUP-STATUS.md` 包含证据和诚实的当前状态。

## 完成报告

Claude Code 最后应该输出：

```text
Current status:
Host:
Agent engine:
Telegram identity:
Allowed users and chats:
Job boundary:
Tools allowed:
Cage (tools and mode from the init event, and which proof passed):
Approval boundary:
Proof completed:
Known limits:
How to disable:
How to stop:
Next safest expansion:
```
