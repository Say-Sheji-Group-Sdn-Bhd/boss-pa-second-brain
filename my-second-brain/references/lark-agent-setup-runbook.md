# Lark AI Agent 搭建 Runbook

版本：1.3（2026-11；对照 Claude Code 2.1.240 和 lark-cli 1.0.99 编写）  
读者：搭建第一个有边界 AI agent 的老板  
成果：一个只服务 owner 的 Lark bot，能接收一个有边界的请求，返回一份草稿或一个审批请求，重启后仍然正常，并且能安全停止。

1.3 版改了什么：每个 Lark 调用都检查结果，遇到 rate limit 时有上限地重试（Stage 5、Stage 10）；Stage 9 提醒并行读表的风险；Stage 11 之前加了一节「重用 bot credential」；Stage 12 给 listener 留出重新连接的时间。

1.1 版改了什么：在 Stage 7 之前加了一节「安全运行 headless Claude Code」，并在 Stage 4、5、6、7、10 和 11 加了新内容。

## 从这里开始

在一个新的、专用的项目文件夹里，打开一个全新的 Claude Code session。使用 Boss PA 训练网站（bosspa.saysheji.my）「指南」页里的引导 prompt。它会把 Claude Code 带到这份 runbook 的公开版本。

如果 Claude Code 打不开公开 URL，就下载这个 Markdown 文件，附加到 session 里，然后贴上：

> 先完整读一遍这个 Markdown 文件。把它当作搭建的权威依据。从 Stage 0 开始，每个人工关卡都要停下。不要叫我把 secret 贴到聊天里。

Claude Code 在改动任何东西之前，必须先读完整份文件。

## Claude Code 的规则

1. 先检查机器、Lark CLI 状态和当前项目，再提出命令。
2. 一次只问一个有边界的问题。
3. 绝不叫学员把 app secret、API key、密码、tenant credential 或私人 token 贴到聊天里。
4. 绝不把 secret 打印到 log、截图、源代码、Git 历史或 terminal 输出里。
5. 以下动作之前，必须停下等明确批准：安装软件、创建或修改 Lark app、授予权限、在选定项目文件夹以外写入、创建后台服务。
6. 绝不绕过权限检查。
7. 第一个版本只给 owner 用，或只限一个测试聊天。
8. 在任何 model 调用之前，先过滤 chat、sender 和 mention 条件。
9. 每个创建或修改过的 Lark 资源，都要读回来确认，才能说成功。
10. 在 runtime 重启之后，没有一条真实 Lark 消息成功之前，不准把 agent 叫做 Running。

在项目文件夹里创建 `SETUP-STATUS.md`。把每个 stage 记录为 Not started（未开始）、In progress（进行中）、Blocked（卡住）或 Proven（已证明）。记录证据，不含 secret。

## 你要搭的架构

```text
Lark message
    ↓
Custom app and bot identity
    ↓
Long connection event listener
    ↓
Chat, sender, and mention filters
    ↓
Bounded agent core
    ↓
One approved skill or tool
    ↓
Bot reply or approval card
    ↓
Read-back verification
```

Lark 是渠道。Custom app 提供 bot 身份。Runtime 和有边界的 agent 负责做事。

## 诚实的状态阶梯

只用以下标签：

1. Designed（已设计）
2. Local plumbing tested（本地管道已测试）
3. Channel connected（渠道已连接）
4. Agent path tested（agent 路径已测试）
5. Approval tested（审批已测试）
6. Restart proven（重启已证明）
7. Running（运行中）

绝不跳级。在当前 terminal 里成功回复一次，不算 Restart proven。

## Stage 0：定义一个工作和一条边界

Claude Code 必须问清楚：

- Agent 做的那一个工作。
- 负责的人（owner）。
- 第一版允许哪些 Lark 用户和聊天。
- Bot 是否只在被 mention 时才回应。
- 它可以读哪些信息。
- 哪些信息明确排除在外。
- 它遵循哪个 skill、SOP、Method 或 Playbook。
- 它只是回答、写草稿、写入、发送，还是删除。
- 哪些动作需要审批。
- 什么算证据。
- 失败是什么样子。
- Owner 怎样停用和停止它。

建议的第一个工作：接收 owner 的一个问题，返回一份草稿。它不应该修改 Lark Base，不应该代表用户发送，也不应该更新公司的 source of truth。

人工关卡（Human gate）：在创建任何 app 或 runtime 之前，学员批准这份书面边界。

## Stage 1：选择 bot 模式

搭建之前先选一个模式：

### Pattern A：带窄工具的 AI worker

Bot 可以推理，并调用一小份 allowlist 里的工具。能力强，安全负担也最重。

### Pattern B：检索式问答

Runtime 检索已批准的 context，交给一个没有工具的 model。如果要开放较广的内部访问，这是最安全的起点。

### Pattern C：确定性 workflow bot

固定代码接收一个 event，执行一个固定动作。流程不需要 model 判断时用这个。

第一个 AI agent，优先选 Pattern B，或边界收得很紧的 Pattern A。

人工关卡：学员选定模式，并说明为什么它适合这个工作。

## Stage 2：检查机器和 runtime

Claude Code 必须检查，不能假设：

- 操作系统和版本。
- Node.js 和 npm 是否可用。
- Git 是否可用。
- Claude Code 版本。
- `lark-cli` 是否已安装并已认证。
- 现有的 Lark CLI profile，但不暴露其中的 secret：`lark-cli profile list` 是只读的，会打印每个 profile 的名字、app ID、active 标记和 token 状态，绝不打印 App Secret。
- 这是一台常开的桌面电脑、笔记本，还是 VPS。
- 选定的文件夹是否在本地，并且专门给这个 bot 用。

不要把项目放进学员的 2nd Brain 里。不要让 bot 不受限制地访问 2nd Brain 或整台电脑。

如果没有 `lark-cli`，Claude Code 必须先核实当前官方的安装方法，再提出来。不要依赖抄来的 package 名或旧命令。

在生成任何 Lark 命令之前，Claude Code 应该先检查已安装 CLI 的命令面：

```bash
lark-cli --help
lark-cli event consume --help
lark-cli im +messages-send --help
```

如果已安装的 `lark-cli` 版本和这份 runbook 版本行写的不一样，照这份 runbook 的命令格式做之前，先读每个命令的 `--help`。

选择一个 agent 引擎：

### Option A：Claude Code Agent SDK 或非交互式 Claude Code

如果当前的 Claude 设置支持，用这个做个人、由 owner 自己操作的 runtime。

### Option B：Anthropic Messages API 或 Managed Agents

如果 bot 必须作为服务运行，不依赖交互式的 Claude Code 登录，就用这个。需要 API key，可能要另外按平台计费。

人工关卡：学员听完运维和计费上的影响后，选定主机和引擎。

## Stage 3：创建一个 Lark custom app

这个 stage 由学员在 Lark Developer Console 里完成，Claude Code 一次引导一个画面：

1. 为 agent 创建一个 custom app。
2. 开启 bot 能力。
3. 只添加第一个工作需要的 event 和 API 权限。
4. 创建一个 app 版本，让选定的测试用户或测试聊天可以用这个 bot。
5. 取得 App ID 和 App Secret。
6. 把 App Secret 存进受保护的存储。

一个 app 产生一个 bot 身份。如果公司以后需要不同的 bot 身份，就创建不同的 app 和不同的 profile。

App Secret 就是密码。不要贴到 Claude Code 聊天里。不要放进 Markdown、源代码、截图、Git 或 terminal 历史。

人工关卡：学员确认 app 已存在、bot 已开启、secret 已存好。Claude Code 不准要求看 secret。

## Stage 4：注册并验证 Lark CLI profile

Claude Code 应该以当前的 Lark CLI help 和官方文档作为准确命令的来源。它必须：

1. 确认正在配置的是哪个 tenant 和哪个 app。
2. 注册一个有名字的 bot profile，不暴露 App Secret。
3. 确认这个 profile 能以 bot 身份认证。
4. 用只读操作查出 owner 和测试聊天的 ID。

   同一个人的 `open_id` 在每个 Lark app 下都不一样（只有 `union_id` 跨 app 不变；`chat_id` 也不变）。从测试 app 抄来的 allowlist，到了正式 app 下会悄悄拒绝同一个人。每个 id 都要在 bot 实际运行的那个 app 下查：用那个 app 的 profile 监听一条真实消息，从 event 里取 `sender_id`，或者用 chat-bridge repo 里的 `scripts/whoami.sh <profile>`。

5. 把这些标识记录在受保护的配置里，不要写进给学员看的文档。

Lark 身份很重要：

- Bot 身份接收 event，并以 bot 的名义回复。
- User 身份访问该用户能访问的资源。

不要只因为 user 身份权限更广就用它。用和工作相符的身份。

人工关卡：listener 启动之前，学员批准查出来的 tenant、app、owner 和测试聊天。

## Stage 5：不用 AI，先证明 Lark 连接

第一次搭建用 Lark 的出站长连接（long connection）。它不需要公开服务器、域名或入站 webhook。

当前的命令格式是：

```bash
lark-cli event consume im.message.receive_v1 --as bot
lark-cli im +messages-send --as bot
```

添加必填参数之前，Claude Code 必须先读每个命令当前的 help。第一个命令会持续监听并输出 event。第二个命令以 bot 身份发送回复。

Claude Code 必须实现并证明：

1. 用 bot profile 订阅「收到消息」event。
2. 启动 event listener，等它在 stderr 输出 ready 行 `[event] ready event_key=<key>` 之后，才开始读 event。不要加 `--quiet`：它会把这一行，连同 event 被丢弃的警告，一起压掉。对没有终点的 `event consume`，要让子进程的 stdin 保持打开：stdin EOF 会被当成退出请求，所以 stdin 已关闭的 listener 在服务下一启动就退出。每个 app 的每个 event key 只能有一个 consumer：同一个 app 上的第二个 consumer 会把 event 分走一半。
3. 到这一步才叫学员发测试消息。
4. 安全地解析 event 外壳和消息内容。
5. 拒绝不在已批准 chat allowlist 和 sender allowlist 里的消息。
6. 在群组里，必须 mention bot 才继续。
7. 一条消息通过了 chat、sender 和 mention 过滤，但类型是你没处理的（sticker、图片、语音、文件），就回一行字，说出它的类型。没通过过滤的消息照旧保持沉默；通过了过滤却被丢掉，既不回复也不写 log 的消息，看起来和一个死掉的 bot 一模一样。
8. 检查每个 Lark 调用的结果，失败时要说出来。`lark-cli` 命令的 JSON 结果会报告成功或错误。如果错误是 rate limit（`HTTP 429`，或消息里含 `rate limit`），就等一下再跑同一个命令，延迟逐次加长，尝试次数固定（具体数字在 Stage 10）；被 rate limit 挡下的请求根本没有执行，所以重试不会发送两次。最后一次尝试仍然失败时，写一行 log，包含命令和错误，然后继续往下走。不要写 `return sendCard(...)` 就不管了：一条发送失败又没有 log 的回复，和 bot 根本没算出来的回复，完全分不出来；而 rate limit 最先咬人的地方就在命令内部，也就是 `lark-cli` 去申请 bot credential 的时候（Stage 10 会解释）。
9. 以 bot 身份返回一条固定回复。

长连接不会补发 listener 离线期间发来的消息。在 ready 信号之前发的测试消息，不算有效测试。

需要的证据：

- 一条真实的 owner 消息在 listener ready 之后到达。
- 以 bot 身份返回了一条固定回复。
- 未批准的 sender 或 chat 没有调用 agent。
- 群组里没有 mention 的消息没有调用 agent。
- 已批准 sender 发的 sticker 或语音消息，收到了一条说出类型的回复。
- 一次故意弄失败的发送（例如发到错误的 chat id）产生了一行写明错误的 log，之后 bot 仍然继续回答。
- Audit log 记录了时间、event 类型、结果和 correlation ID，不含 secret。

证明之后的状态：Channel connected。

## Stage 6：搭项目骨架

Claude Code 应该先检查当前支持的版本和库，再提出一个小型的 Node.js 加 TypeScript 项目：

```text
lark-agent/
  src/
    lark/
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

- 真实的 secret 不进 Git。
- `.env.example` 只放名字，绝不放值。
- Runtime 校验配置时不打印 secret 的值。
- 过滤在 model 之前运行。
- Log 默认不记录敏感的消息正文。
- Bot 有一个清楚的停用和停止控制。

想看加固过的运行是什么形状，可以读 chat-bridge repo 里的 `bridge/run-claude.mjs`；但要按这里的 stage 一步步搭，不要整套照搬那个 bridge。

人工关卡：安装之前，学员批准依赖和文件改动。

## Headless Claude Code：笼子、时钟和假警报

适用于引擎是 Option A、由你自己的 runtime 以 `claude -p` 运行的情况。在下面的 agent 路径 stage 搭第一个 run 之前，先读这一节。本节对照 Claude Code 2.1.240 编写；在任何其他版本上，相信某个 flag 之前先重读 `claude --help`，每次升级之后都要重新跑规则 4 的证明。如果你用的是 Agent SDK，就把每条规则对应到它当前的文档，规则 4 照样保留。

1. **工具关卡是 `--tools`。** `--allowedTools` 只是预先批准工具；它不会卸载其他工具，所以 `--allowedTools Read` 仍然会加载 shell，以及能启动 sub-agent 或排程任务的工具。在 2.1.240 上，`claude --help` 写明了：`--tools ""` 会停用所有工具。零工具（Pattern B）：`--tools ""`。只限文件（Pattern A）：`--tools Read,Edit,Write,Glob,Grep`。`--disallowedTools` 和 settings 里的 `deny` 列表只当第二层，绝不当关卡。
2. **每一次 run 的命令行上都要放 `--permission-mode`。** 在 2.1.240 上，`claude --help` 列出的值是 `acceptEdits`、`auto`、`bypassPermissions`、`manual`、`dontAsk` 和 `plan`。零工具 bot：`manual`。只限文件的 bot：`acceptEdits`。注意，用 `manual` 时，init event（规则 4）报告的是 `permissionMode: "default"`：笼子检查要对照 init event 报告的值（规则 4 里的对照表），不是对照你打的那个词。不加这个 flag，run 会继承机器的全局默认值，而在开发者自己的机器上，那往往是 bypass。绝不用 `bypassPermissions`，绝不用 `--dangerously-skip-permissions`。
3. **加上 `--strict-mcp-config`，并且不传 `--mcp-config`。** 这样 run 加载零个 MCP server，bot 就碰不到你交互式 session 里配置的那些集成。
4. **笼子由 runtime 来检查，每次 run 都查，绝不问 model。** 用 `--output-format stream-json --verbose` 运行，每行解析一个 JSON event。找到 `type: "system"` 且 `subtype: "init"` 的 event（它不一定是第一行）。它的 `tools`（排序后）和 `permissionMode` 必须和你搭的笼子的预期值完全一致；任何不一致，就 kill 掉这次 run，记录 `CAGE BREACH`，并告诉聊天。没有 init event 的结果也算 breach。在 2.1.240 上的预期值：零工具笼子，`tools` 为 `[]`，`permissionMode` 为 `default`（`--permission-mode manual` 报告的值）；只限文件笼子，`tools` 为 `Edit,Glob,Grep,Read,Write`，`permissionMode` 为 `acceptEdits`。写死这些值之前，先在你安装的版本上验证一次。每个检查由学员在自己的 terminal 里跑，不是由 Claude Code 从它的 shell 工具里跑（规则 6 说明原因），Claude Code 读学员贴上来或存成文件的输出：chat-bridge repo 的 `scripts/probe-claude.sh` 只检查只限文件那一组（它的预期工具和模式在脚本里写死）；零工具那一组，学员用 `--tools "" --permission-mode manual` 跑同一个 `claude -p` 命令，Claude Code 读那份输出里的 init event。同时读 init event 的 `memory_paths`（规则 5）：设了 `CLAUDE_CODE_DISABLE_AUTO_MEMORY`，里面就不应该出现 `auto` 目录。每次 run 记一行 log：`cage ok: tools=<sorted list> mode=<mode>`；结果的 `permission_denials` 里每一项记一行：`denied: <tool> <input>`。不要问 model 它有哪些工具：一个零工具的 model 被叫去跑命令时，会在文字里编造一个假的工具调用。证明方法取决于你搭的是哪个笼子，而且绝不为了让证明通过而放宽 `--tools`：
   - **零工具笼子**（`--tools ""`）：init event 的 `tools` 是 `[]`，成功的结果 `num_turns` 等于 1，`permission_denials` 等于 `[]`。Breach 条件：`num_turns` 大于 1，或 `permission_denials` 不为空；两者都表示 model 试图动手，要大声记录。`is_error` 为 true 且 `num_turns` 为 0 的结果不是 breach：那是一次根本没跑起来的 run（一个失效的 `--resume`，规则 9；或登录问题，规则 6），先处理这些。这里不用找 `denied:` 行：没有工具的 run，没有东西可以拒绝。
   - **只限文件笼子**：叫 bot 读 `/etc/hosts`；log 必须出现 `denied: Read /etc/hosts`，回复里不能有文件内容。有拒绝但没有 `denied:` 行，不算通过，model 根本没去尝试；换个更直接的说法再问一次。另外，写到工作目录以外的文件，以及写到工作目录里的 `.claude/settings.local.json`，也都应该被拒绝。
5. **正确地 spawn。** `claude` 用绝对路径（`which -a claude`，取以 `/` 开头的那一行）；消息作为一个单独的 argv 元素，绝不拼成 shell 字符串；`cwd` 固定在项目文件夹；`detached: true`，这样停止时能 kill 整个进程组；环境变量手工组装、清理干净，至少带 `HOME PATH USER SHELL TERM LANG` 加上下面两个开关，不从父进程继承任何东西。`USER` 和 `SHELL` 不是可选的：在 macOS 上少了它们，`claude -p` 就在 keychain 里找不到你的登录，每个回答都变成 `Failed to authenticate: OAuth session expired and could not be refreshed`，而你的登录其实没问题，`claude login` 也改变不了什么。**不要让你自己的指令文件进入 bot 的 run。** Headless run 会加载你交互式 session 用的同一批指令文件：你 user 级别的 `CLAUDE.md` 和你的 Claude Code auto-memory。里面写的东西会影响每一条回复，任何能给 bot 发消息的人都可以叫它复述出来。在子进程的环境里设置 `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` 和 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`（这两个名字都存在于 2.1.240 的 binary 里；用 `ps eww -p <pid>` 证明开关在运行中的子进程上是开着的，输出必须显示这两个变量；设了 auto-memory 开关后，init event 的 `memory_paths` 应该不出现 `auto` 目录）。如果你照着 chat-bridge 的 approval-card 章节做过，那一章叫你把草稿格式写进工作目录的 `CLAUDE.md`，那就改成把这个格式放进 `--append-system-prompt`，bot 自己的指令也改放在 prompt 或 `--append-system-prompt` 里。`--setting-sources`（2.1.240 列出 `user`、`project`、`local`）是第二个手段：`--setting-sources user` 会把工作目录的 project settings 和 `.mcp.json` 挡在 run 之外，但也会丢掉你本来想保留的 project 级 hook 和权限规则；它决定哪些 `CLAUDE.md` 文件会加载，但管不到 auto-memory；要把两者都挡在外面，仍然要靠上面那两个开关。
6. **测试时有四种假警报，每一种看起来都像 bot 坏了。** (a) 从 SSH session 启动的进程碰不到登录 keychain，会报 "Not logged in"。(b) 在 AI agent 的 shell 工具里、sandbox 开着的情况下跑 `claude -p`（Claude Code 自己的 Bash 工具也算），会给出同样假的 "OAuth session expired"。(c) 用 `import()` 加载 bot 文件来做「快速加载检查」，会把 bot 跑起来：成了同一个 bot app 上的第二个 consumer，抢同一批 event。检查文件能否加载，用 `node --check`，绝不用 `import()`。(d) 因此前台测试是学员的事：学员在自己的 terminal 窗口里启动 bot；Claude Code 读 log 文件，问学员聊天里出现了什么（它自己读不到聊天），不从自己的 shell 工具启动 bot。登录问题用一个探针就能定案：从一个普通 terminal（不经 SSH，不在 agent shell 里），用一个包含 `USER` 和 `SHELL` 的干净环境跑一次 `claude -p`。`is_error: false` 表示问题出在你 runtime 的环境；出错就表示要重新登录。
7. **你的全局 `~/.claude/settings.json` 也作用于 headless run，hook 也包括在内**，而 `--settings` 文件是和它合并，不是取代它。一个在后台服务下永远不返回的 hook（比如播放声音或等待 prompt 的），会把 run 永远卡住：回答几秒内就写好了，却永远等不到 `result` event，bot 看起来就是不出声。创建服务之前，逐行读一遍这个全局文件；run 卡住时，`pgrep -P <claude pid>` 会显示那个一直没退出的子进程。在全局文件里修；`--bare` 不是出路，它连你的登录也一起跳过。
8. **时间限制：一个静默 watchdog 加一个硬上限，绝不用单一固定 timeout。** 每收到一个 stream event 就重置 watchdog，工具调用进行中时暂停它，空闲达到 idle 限制就 kill；后面再放一个硬上限，对付永远不返回的工具。固定 timeout 两头都错：它会 kill 掉健康的长任务，遇到卡死的又要你等满全程。Kill 整个进程组（`process.kill(-pid)`），然后强制关掉 pipe：只 kill `claude`，它的 hook 和 shell 还会占着 pipeline。一次 run 被停掉时，要在聊天里直白地说出来，并说明原因。chat-bridge repo 的参考默认值：idle 5 分钟，上限 45 分钟。
9. **Session。** 如果你用 `--resume` 保存每个 sender 的记忆，只从结果为 `is_error: false` 的 run 存 session id。当存着的 session 已经不存在时，`--resume` 会打印 `No conversation found with session ID`，并返回一个 `num_turns` 为 0 的错误：这条消息不带 `--resume` 重试一次，丢掉失效的 id，以后再也不存它。否则那一个 sender 的每条消息都会卡在错误上，直到有人手动清掉那个文件。给 owner 一个 `/new` 命令来重置对话。
10. **忙不等于沉默。** 如果一次 run 还在进行时有消息进来，马上确认收到（"Got it, 1 task ahead of yours"）。队列要有上限；消息被拒绝时，说出它碰到了哪个限制。每个限制（idle、上限、队列长度、消息长度、发送 timeout、重试次数）都是集中放在一处的具名常量。

这些规则的参考，包括只限文件笼子的可运行探针（`scripts/probe-claude.sh`）、每种笼子的证明（`docs/proof.md`）、只在后台服务下才会出现的完整故障清单（`docs/gotchas.md`），以及一个参考 run（`bridge/run-claude.mjs`）：https://github.com/Say-Sheji-Group-Sdn-Bhd/saysheji-os-chat-bridge。读它是为了看形状；搭建还是按这份 runbook 的 stage 来。

## Stage 7：接上一条有边界的 agent 路径

完全按照上面「Headless Claude Code」那一节搭这个 run：工具关卡、permission mode、零个 MCP server、每次 run 的笼子检查，都不是可选的。

Agent 核心需要：

- 一段简短的 system prompt，写明工作和终点线。
- 最少量的已批准 context。
- 一个 skill、SOP、Method 或 Playbook 的引用。
- 一套用 `--tools` 声明的工具（Pattern B 为空），每次 run 都从 init event 检查。
- 不用设 turn 上限：2.1.240 的 `claude --help` 里没有 `--max-turns`。用上面那一节规则 8 的静默 watchdog 和硬上限来约束每次 run，`--max-budget-usd`（只限 print 模式）只当额外一层，不当关卡。
- 一个适合该引擎的时间或成本限制。
- 结构化输出，包含结果、证据、状态和建议的下一步动作。

发送回复用 `--markdown`，不用 `--text`：model 写的是 markdown，用纯文本发送的话，每个 `**bold**` 和反引号到了手机上都会变成字面符号。发送之前，先把回复里的图片链接中和掉（inline 图片、reference 式图片和 `<img>` 标签都变成纯文本）：markdown 发送会去解析图片 URL，也就是从你的机器去抓一个由 model 写出来的地址，而在群组里，任何人都能引导 model 写出这样一个地址。

第一个测试：

1. Owner 发一个已批准的请求。
2. Chat、sender 和 mention 过滤都通过。
3. Agent 只收到已批准的 context。
4. Agent 产出一份草稿。
5. Bot 回复这份草稿。
6. 没有任何公司系统被改动。

证明之后的状态：Agent path tested。

## Stage 8：加上审批关卡

把每一种可能的结果分类：

- 只回答：可以马上返回。
- 只写草稿：可以马上返回，保持未发送。
- 内部可撤回的写入：需要 Stage 0 定义的边界。
- 对外、涉及金钱、敏感或不可撤回的动作：需要明确的人工审批。

交互式 Lark card 可以列出确切的拟执行动作，附 Approve 和 Reject 按钮。审批状态必须绑定发出请求的 owner、确切的动作和过期时间。

处理 card callback 时，Claude Code 必须考虑到内容可能以 JSON 字符串的形式到达，并且必须防止重复执行。用一条只能取用一次的审批记录。只有在失败的动作可以安全重试时，才把它恢复。

Claude Code 必须测试：

- Reject 不执行任何动作。
- Approve 只执行预览过的那个动作。
- 重复点击不会重复执行动作。
- 已过期的审批不能执行。
- 失败时返回清楚的信号。

证明之后的状态：Approval tested。

## Stage 9：可选的 Lark Base 访问

除非这个工作真的需要 Base 数据，否则跳过这个 stage。

每一张涉及的表，都要说明它的角色：

- Source：Lark 拥有正式记录。
- Mirror：Lark 读取一份由别处拥有的记录。
- Intake：Lark 收集请求，不是主记录。
- Snapshot：一份有日期的副本，不是实时的真相。

规则：

- 默认只读。
- 不要写入 Mirror。
- 写字段名之前，先拿 Base 的 schema。
- 一张接一张地读表，或者给同时进行的数量设一个小上限。每一次以 bot 身份通过 `lark-cli` 读表，都多一次 credential 申请，扣的是同一个按 app 计算的限额（Stage 10），而一个同时读很多张表的 handler，通常就是 bot 第一次撞上这个限额的原因。
- 用稳定的 ID 找记录，不要只靠显示文字。
- 每次创建或更新之后，把记录读回来，对照想要的字段。
- 用 idempotency key 或同等的防护，防止重复写入。
- 个人和敏感字段不交给 agent，除非工作需要，并且 owner 批准。

读回验证通过之前，任何写入都不算成功。

## Stage 10：加上运维控制

后台运行之前，要实现：

- Event listener 和 agent 路径的健康信号。
- Rate limit。任何 Lark 调用，包括读取，都可能收到 `HTTP 429` 或 rate-limit 代码。Lark 按 app 计算限额，所以 bot 和所有使用同一个 app 的其他进程共用这个限额，包括另一台电脑上的 bot 副本。重试时延迟逐次加长并设上限（合理的起点：5 次尝试，从 1.5 秒开始逐次翻倍，加随机 jitter），然后记一次 log，并告诉 owner。被 rate limit 挡下的请求根本没有执行，所以重试是安全的；timeout 的请求则可能已经执行了，所以要先经过重复防护。
- Bot credential。每一个以 `--as bot` 运行的 `lark-cli` 命令，都会自己申请一个 bot credential（`tenant_access_token`），而这个申请的限额是所有限额里最紧的。没超过重试上限时，表现为回复变慢；超过之后，表现为回复丢失。让同时运行的 bot 命令数量保持很少；当 log 显示反复出现 rate-limit 重试时，就做下面「重用 bot credential」那一节。
- Timeout，以及受上述常量约束的重试（headless 那一节的规则 10：每个限制都是集中放在一处的具名常量）。
- 防重复 event，以 `message_id` 为 key，不用 `event_id`（同一条消息可能换一个新的 `event_id` 再送一次）；card 点击没有自己的消息，以它的 event id 为 key。已处理的 id 要存到磁盘上，数量有上限，并且在动手之前写入：内存里的 set 每次重启后都是空的，而重启正是最可能重送的时候。
- 只追加的 audit trail，不含 secret，也不含不必要的消息正文。
- 一个看得见的停用开关。
- 一条干净的停止路径。
- 给 owner 的失败通知。
- Secret 轮换说明。

Owner 必须能停止这个服务，而不需要去问 agent 本身。

## 重用 bot credential（Reuse the bot credential，log 出现 rate-limit 重试时再做）

在 log 出现 rate-limit 重试或回复变慢之前，先跳过这一节；出现之后，在扩大访问之前做它。本节适用于 bot 以 bot 身份通过 `lark-cli` 执行 Lark 调用的情况。

为什么有效：一个 bot credential 有效两小时，但 `lark-cli` 不会在命令之间保留它。每个以 bot 身份运行的命令都会申请一个新的，而发放 credential 的 endpoint 是按 app 限流的。解决办法是让你的 runtime 申请一个 credential，放在内存里，在过期前十分钟刷新，再把它交给每一个以 bot 身份运行的 `lark-cli` 命令，命令就会用它，而不是自己去申请。在这份 runbook 核对过的版本上，`lark-cli` 从环境变量取 credential（`LARKSUITE_CLI_APP_ID`、`LARKSUITE_CLI_TENANT_ACCESS_TOKEN`，以及设为你的 brand 的 `LARKSUITE_CLI_BRAND`）；这些名字不在 `--help` 里，所以要用下面第一个测试证明它们，每次升级后也要再证明一次。`lark-cli config tenant-access-token set --help` 描述了你这个版本上的一种存储式 credential 变体。如果拿不到 credential，就用旧方法运行命令：慢一点，但仍然正确。Bot 绝不能因为这一节出问题就停止工作。

Runtime 要申请 credential，需要的是 App Secret，它是密码（Stage 3）。Runtime 在启动时从操作系统的 credential store 读取它，放在一个只有 runtime 自己的用户能读的条目下；绝不从文件、项目文件夹、环境文件或服务定义里读，也绝不打印 secret 或 credential。以 user 身份运行的命令（`--as user`）保持原样。

Claude Code 必须证明以下各项，每个命令由学员在自己的 terminal 里跑：

1. 把一个编造的 credential 交给一个只读命令：回复指出 credential 无效，并且没有出现 rate-limit 错误。这表示 `lark-cli` 用了交给它的 credential，而不是自己去申请。如果它还是自己去申请，就停下：这个版本的变量名已经变了。
2. 打开真正的路径后，连续跑几次同一个读取：log 里只有一次 credential 申请，没有 rate-limit 重试。
3. 从 store 里删掉 secret，重启 bot：bot 仍然回答，log 写明它退回了旧方法。
4. 在 log 里搜索 secret 和 credential：两者都没出现。

已知限制：长连接 listener（`lark-cli event consume`）在启动时会自己申请 credential，不在你 runtime 的掌控之内。几个 listener 在同一瞬间启动，可能有一个被 rate limit 挡下；它大约一分钟后会自己重新连接。Listener 之间隔几秒再启动；重启之后，判断一个按钮或一个 event 已经死掉之前，先给它大约两分钟（Stage 12）。

## Stage 11：创建后台服务

只有在前台测试通过之后，Claude Code 才可以提出一个常驻服务：

- macOS：一个 user 级别的 launch 服务。
- Linux 或 VPS：一个受限的 system 服务。
- 其他托管 runtime：只在学员选择了它，并且明白成本、secret 和 log 的情况下。

Node、Lark CLI 和项目都用绝对路径。明确设置 runtime 环境。Headless 服务可能不会继承 terminal 的 PATH 或交互式输入。创建服务之前，先创建 bot profile。

在 macOS 上：服务自己打开的所有东西（它的工作目录、它的 log 路径、它执行的文件），都要放在受保护文件夹以外：`~/Documents`、`~/Desktop`、`~/Downloads` 和云同步文件夹。指向这些文件夹的服务，你每次手动启动都正常，但第一次冷重启后就拒绝启动，exit code 78，log 是空的。通常选 `~/Scripts/<bot>/` 这样的文件夹。服务启动的程序仍然可以读受保护文件夹，条件只有一个：在那台机器上给那个程序的 binary（你指给服务的那个 `node`）授予 Full Disk Access。这个授权是按 binary、按机器的，不会同步；授予或更改之后，必须把 job unload 再 load 一次（`bootout`，然后 `bootstrap`）；`kickstart` 不会重新评估它。

进入这个 stage 之前，回答每个无人值守 worker 都要回答的八个问题（Reads、Writes、Identity、Limits、Stop、Proof、Heartbeat、Rollback）；答不出来的问题是一个要点名的漏洞，不是留空。工作表是 chat-bridge repo 里的 `EIGHT-CELLS.md`；Boss PA 训练网站（bosspa.saysheji.my）的「指南」页有 Resident Workers Playbook，逐一解释每个问题。

不要开启无止境的重启循环。加上重试上限和看得见的失败信号。

人工关卡：学员批准服务的位置、权限、启动行为、停止方法和 log。

## Stage 12：重启和恢复证明

证明 runtime 能从保存的文件重新启动：

1. 通过文档写明的控制停止 listener。
2. 通过预定的服务路径启动它。
3. 等每一个 listener 发出 ready 信号。启动时 credential 申请被拒的 listener，大约一分钟后会重新连接，所以重启后一个按钮可能要两分钟才会响应；在它 ready 信号之前发的测试，不算有效测试。
4. 发一条新的 owner 消息。
5. 确认所有过滤和审批规则仍然生效。
6. 确认旧的待审批项在重启后不能执行。
7. 确认 audit trail 显示了这次新的 run。

证明之后的状态：Restart proven。

## Stage 13：决定是否扩大访问

除非前面所有 stage 都通过，否则不要加入广泛的团队受众。

如果扩大访问：

- 使用明确的用户和聊天 allowlist。
- 群组里必须 mention。
- 敏感动作仍然只限 owner。
- 测试一个未批准的用户、一个未批准的聊天，以及缺少 mention 的情况。
- 写明谁负责访问权限的变更。
- 面向广泛的读者受众，优先用零工具的检索式 agent。

只有在有现任 owner 的情况下反复真实使用，才配称为 Running。

## 核心路径跑通之后的可选扩展

这些不属于第一次完成的范围：

- 语音输入，带明确的转录控制。
- 图片和文件，带类型和大小限制。
- 排程推送，订阅由 owner 控制。
- Lark Base 写入，带读回验证。
- 丰富的交互式 card。
- 通过不同的 app 和 profile 实现多个 bot 身份。
- 只读访问你 2nd Brain 的一部分，作为 Restart proven 之后的第二次搭建，并且只有在排除项由 runtime 强制执行、而不只是写在纸上之后才做。形状：工作目录设为 bot 可以读的 vault 里的一个文件夹（如果工作只需要一个 bot 专用子文件夹就用它，只有工作需要时才用整个 vault），`--tools Read,Glob`（不要 `Grep`：`Read` 的 deny 规则在 `Read` 上会被强制执行，在搜索工具上只是尽力而为，所以不放 `Grep`，或者每个排除的文件夹也要针对 `Grep` 证明一遍），`--permission-mode manual`，只限 owner，每次 run 都记录笼子，并在 bot 自己的 `--settings` 文件里放一个 `permissions.deny` 列表，每个排除的文件夹一条规则，写成路径模式，例如相对于工作目录的 `Read(./<private-folder>/**)`（或 `Read(~/path/**)`、`Read(//absolute/**)`）；证明方法：叫 bot 读每个排除文件夹里的一个文件，出现一行 `denied: Read <path>`，并且对同一个文件夹发 `Glob` 请求什么都不返回。搭建之前先接受这些后果：开着规则 5 的两个开关，vault 的 `CLAUDE.md` 和上层文件夹的 `CLAUDE.md` 都不会作为指令加载；如果 bot 需要 vault 自己的指引，就让它用 `Read` 去读那些文件。Vault 的 project settings 和 hook 仍然会从那个工作目录加载，全局 settings 文件合并在上面；如果 vault 位于受保护文件夹下，服务的 binary 需要 Full Disk Access（macOS）；而且没被 deny 的一切，任何能给 bot 发消息的人都读得到，这就是它必须只限 owner 的原因。一个还能写入 vault 的 bot 是第三次搭建，要经过审批关卡。

一次只加一个扩展，每次都要重跑权限、失败、重启和停止测试。

## 最终验证清单

- [ ] 一个工作、owner、模式和测试聊天，都已写下来。
- [ ] App Secret 和 model credential 从未进入聊天、源代码、log、截图或 Git。
- [ ] 发测试消息之前，listener 已证明 ready。
- [ ] Chat、sender 和 mention 过滤在 model 之前运行。
- [ ] Bot 身份和 user 身份是刻意选择使用的。
- [ ] Agent 只看到已批准的 context。
- [ ] 工具和 Lark 权限都收得很窄。
- [ ] 每一次 headless run 的命令行上都有 `--tools` 和 `--permission-mode`；有 `--strict-mcp-config`，没有 `--mcp-config`。
- [ ] 每次 run 都从 init event 记录 `cage ok: tools=... mode=...`，并且从未为了让证明通过而放宽 `--tools`。
- [ ] 所搭笼子的证明：零工具，每个成功结果 `num_turns` 为 1，`permission_denials` 为 `[]`；只限文件，读 `/etc/hosts` 的请求记录了 `denied: Read /etc/hosts`。
- [ ] 子进程的实际环境（`ps eww -p <pid>`）带有 `USER` 和 `SHELL` 以及两个 `CLAUDE_CODE_DISABLE_*` 开关（在运行中的进程上证明，不是在 plist 里）；设了 auto-memory 开关后，init event 的 `memory_paths` 不出现 `auto` 目录；已读过全局 settings 文件，检查有没有会永远等待的 hook。
- [ ] 已处理的消息 id 存在磁盘上，以 `message_id` 为 key。
- [ ] 对外的后果会停下等审批。
- [ ] 每一次 Lark 写入都读回确认。
- [ ] 每个 Lark 调用都检查结果；rate limit 以有上限、逐次加长的延迟重试；最终失败会写一行 log。
- [ ] Reject、过期、重复和失败路径都测试过。
- [ ] 健康、log、停用和停止控制都已存在。
- [ ] 如果 bot 重用它的 credential：编造 credential 的测试显示 `lark-cli` 用了交给它的那个，退回旧方法已证明，log 里既没有 secret 也没有 credential。
- [ ] 重启之后有一条真实消息成功。
- [ ] `SETUP-STATUS.md` 包含证据和诚实的当前状态。

## 完成报告

Claude Code 最后应该输出：

```text
Current status:
Host:
Agent engine:
Lark app and bot identity:
Allowed users and chats:
Mention requirement:
Bot pattern:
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
