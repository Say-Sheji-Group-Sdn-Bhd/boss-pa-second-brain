# Boss PA 主程序 · Boss PA Core
**把你的生活和生意放进一个属于你自己的知识库，每天用说话来管理它。**
**Puts your life and your business into one knowledge base you own, and lets you run it by talking.**

> Saysheji Boss PA · boss-pa-second-brain

## 中文
### 它帮你做什么
- 帮你搭好一个 vault：一边放个人生活，一边放生意（资产、在动的工作、SOP、你的方法论），第一天就有规则和 dashboard。
- 生成一个用你生意名字命名的专属助理 skill：早上说 "morning" 看今天的事，随口记决定、记跟进，下班说 "compile" 整理成当天日记。
- 每次跟 AI 的对话都能搜回来，一次工作结束时把学到的东西写下来，但每个字都要你点头才算数。
- 每周 10 分钟的整理：先检查，再提建议，由你拍板，方法论只从你认可的判断里长出来。
- 准备好之后，继续往公司系统走：第一份 SOP、公司的 Lark、Data Hub 表格。

### 适合谁 / 不适合谁
适合：一个人做生意的老板；开公司的老板（Chief）；公司里负责一块的主管（Lead），setup 会问你是哪一种。
不适合：想要 ERP 或 CRM 的人。发票、单据这种高频记录留在原本的系统里，vault 只放指针和例外。也不适合需要给员工分权限看笔记的情况，Obsidian 没有权限层。

### 装之前要有
- Claude Code
- Obsidian（免费，skill 可以帮你装）
- Python 3（macOS 自带）
- macOS、Windows 或 Linux 都可以；安全锁和对话记忆是为 macOS 做的，其他系统会先测试能不能用
- 走公司那一半时才需要：公司的 Lark 账号，以及 Node.js 和 npm；员工角色要 Lark Pro；跑自动机器要一台一直开着的 Mac

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打命令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-second-brain -a claude-code codex -y
```

`-g` 一定要有，不然会装进当前文件夹，skill 找不到自己的文件。

### 装好之后怎么开始
开一个新的 Claude Code session，说：

> set up my second brain

Setup 一站一站走，每一站结束都有东西给你看。前三站做完就是完整的个人版本，可以停在那里。想继续走公司那一半，说 "continue setup"。

### 它不会做的事
- 方法论层不会自己写东西进去，每一条都要你看过、说 yes。
- 检查员（inspector）只读，不会移动、改名或删除任何文件。
- 安全锁会挡住对 vault 和 skills 文件夹的整个删除。
- 对话记忆只读 Claude Code 的记录，只写自己的数据库，没有联网代码，你不问它不会开口。
- 更新只改 skill 文件，不会动你的 vault；旧 vault 缺的文件夹，会先问你才建。
- 同一件事只提醒一次，不会一直催。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

技术细节看 `my-second-brain/SKILL.md`

## English
### What it does for you
- Builds you a vault: one wing for your life, one for your business (assets, live work, SOPs, your methodology), with its rules and dashboard in place from day one.
- Generates a personal assistant skill named after your business: say "morning" for today's picture, log decisions and follow ups as they happen, say "compile" at the end of the day for one daily note.
- Makes every AI conversation searchable, and writes down what a working session taught when it closes, but only in words you approved.
- A 10 minute weekly tidy: it checks first, proposes, and you rule. Your methodology grows only from judgment you signed off.
- When you are ready, it takes you on to a company system: your first SOP, your company's Lark, your Data Hub tables.

### Who it is for
For: an owner working alone; an owner running a company (the Chief); someone running one part of a company (a Lead). Setup asks which one you are.
Not for: anyone who wants an ERP or a CRM. Invoices and other high frequency records stay in their own systems; the vault keeps pointers and exceptions. Also not for sharing notes with staff under permissions: Obsidian has no permission layer.

### Before you install
- Claude Code
- Obsidian (free; the skill can install it for you)
- Python 3 (macOS already has it)
- macOS, Windows or Linux; the safety lock and session memory are built for macOS, and on other systems a probe decides whether they work
- Only for the company half: a Lark account for your company, plus Node.js and npm; staff roles need Lark Pro; machines need a Mac that stays on

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/boss-pa-second-brain -a claude-code codex -y
```

Keep the `-g`: without it the install lands in the current folder and the skill cannot find its own files.

### Start using it
Open a new Claude Code session and say:

> set up my second brain

Setup runs station by station, and each one ends with something to look at. After the first three you have the complete personal version and can stop there. For the company half, say "continue setup".

### What it never does
- Never writes into your methodology layer on its own; every line needs your yes.
- The inspector is read only: it never moves, renames or deletes a file.
- The safety lock blocks recursive deletes aimed at your vault or your skills folder.
- Session memory only reads Claude Code's transcripts, writes only its own database, has no network code, and never speaks first.
- An update changes skill files only, never your vault; a folder an older vault lacks is created only after it asks you.
- It raises a reminder once, then drops it.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update.

Technical detail: `my-second-brain/SKILL.md`

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
