# Looking for existing tooling — or an implementer — for an AI-agent operations ledger

I moved from Windows 11 to Arch Linux and have used multiple AI agents side by side for nearly a year. During that migration, and in everyday use on Arch since, the same problems kept surfacing.

The agents' work is excellent. But I am still the actual user of this machine, and the one who bears the consequences — all of them, including outcomes I could not have foreseen. An AI has deleted data by mistake on my machine. That is why I need stronger management of what the agents do — and the current state gives me very little of it. Their work is hard for me to trace: they write scripts, edit dotfiles, add systemd units and timers, patch configs, and reach into layers of the system I cannot picture, let alone audit. I suspect I am not the only person in this position.

The agents can do things I cannot. But at a minimum I need to see and know what they did, and what state each result is in — abandoned or still running, and whether handing over to the next agent can reliably preserve the previous agent's work. That visibility is the part of safety I can actually grasp.

## The problem

I chose to run three or more AI agents on the same machine to match task weight and control cost: each agent takes a different job, writes its own scripts, or adjusts system-level settings. Over time this turns into a security risk and a management burden, and it is worse for people who are not technical experts and cannot audit what was changed. Three things worry me specifically:

1. I forget what the agents have done. Scripts, config edits, services, timers, one-off changes — they are scattered and undocumented.
2. The agents do not know what the other changed. When they alternate, they can step on each other's work.
3. When I migrate to a new machine, I have no reliable list of what to bring, what to rebuild, and what to drop.

Concrete scale on my machine today: about 32 automation directories, 31 systemd services and 18 timers under my user account, changes under `/etc`, and tens of thousands of files in config directories. None of it is in version control.

## What already exists and why it is not enough

- chezmoi / dotfile managers: good for dotfiles and cross-machine setup, but no per-change ledger or AI handoff.
- etckeeper: excellent for tracking `/etc` in git, but `/etc` only.
- home-manager / NixOS: strong declarative rebuild, but rewriting all existing scripts and state is a large cost.
- Claude Code hooks / agent governance toolkits: audit session events and config changes, but do not produce an asset inventory or migration checklist.
- Session handoff notes (e.g. NEXT.md): good for "where were we", not for long-lived inventory.

No single project I found covers all three needs: forgetting, multi-agent coordination, and migration.

## What I want

A local-first workbench and operations ledger for a machine touched by AI agents:

1. Workbench. A local workbench showing every change AI agents made to the machine: full change list, per-change detail (the manifest fields below), and status (pending / active / rolled back / failed), operator, timestamp, and link to the related README. Searchable and filterable.
2. Manifest. One entry per change or asset: name, purpose, path, type (script / config / service / timer / one-off change / system-level change), trigger, dependencies, owner (which agent or human), last change time and operator, README link, migration class (must-bring / rebuildable / disposable), status.
3. Forced registration for multi-agent rotation. When several agents rotate on the same machine, each must register through one shared ledger: declare what it is about to change before acting (claim), and register the result in the same turn after acting. An agent's task is not considered done until its change is registered; the workbench and reconciliation flag any system change that was never registered, so rotation cannot silently bypass it.
4. Per-automation README convention. What it does, how to run it, dependencies and credentials (references, never secrets), triggers and recovery steps, change history and known pitfalls.
5. Reconciliation script. Scan actual systemd units and timers, automation directories, and key config mtimes; diff against the ledger; report unregistered or missing assets. Run monthly or before a migration.
6. Versioning and migration. Configs and ledger in git (secrets excluded); generate a migration checklist by class; dry-run a restore on a fresh machine.

## Non-goals

- No cloud sync, no third-party data upload; local-first only.
- No credential storage in the ledger, READMEs, or git.
- Not a SaaS, not multi-tenant; a single user's personal machine is the target.

## Acceptance criteria

- The workbench lists every AI change with its detail and status; a new systemd unit added by an agent appears as a change entry.
- A fresh session of any agent can read the ledger and answer "what did the other agents change?" without asking me.
- A system change made without registration is flagged as unregistered in one reconciliation run, and that agent's task is not treated as done.
- Following the migration checklist on a clean machine restores all must-bring assets, and every rebuildable asset has a script or step.
- Secrets appear in none of the ledger, READMEs, or git history.

## Ask

If you know an existing open-source tool that does this — or a combination that covers the three needs — please tell me. If you have the same problem and want to implement it, this is a specification you can build against. Comments welcome.

---

## 中文对照（与英文逐节对应）

### 寻找现成工具，或愿意实现的人：AI 代理运维台账

我从 Windows 11 转到 Arch Linux，带着近一年同时使用多个 AI 代理的经验。在那次系统迁移中，以及此后在 Arch 上的日常使用中，同一批问题反复出现。

代理的工作非常出色。但我仍是这台电脑的实际使用者，也是后果的承担者——所有后果都由我承担，包括我无法预料的那些。曾有 AI 在我的电脑上误删资料。因此我必须加强对代理工作的管理，而现状几乎给不了我这种管理：它们的工作我已难以追踪——它们写脚本、改 dotfiles、添加 systemd 单元与定时器、修改配置，深入到系统层面，我既无法有效想象，更无从审计。想来不止我一人身处这种境地。

代理能做到我做不到的事。但至少，我必须能看到、知道它们做了什么，以及每项成果处于什么状态——已废弃还是仍在运行，转交给下一个代理时能否可靠地保住上一个代理的工作成果。这种可见性，是我能实实在在握住的那一部分安全。

### 问题

为匹配任务轻重与控制成本，我在同一台电脑上使用了三个以上 AI 代理：每个代理接不同的活，写各自的脚本，或调整系统层面的设置。日久，这成为安全隐患与管理压力，对无法审阅改了什么、非技术出身的人更甚。具体有三忧：

1. 我忘了代理做过什么。脚本、配置修改、服务、定时器、一次性改动，散乱且无文档。
2. 代理不知道彼此改了什么。轮换使用时，可能互相踩到对方的工作。
3. 迁移到新机器时，没有一份可靠清单说清该带什么、该重建什么、该丢什么。

我目前机器的具体规模：用户名下约 32 个自动化目录、31 个 systemd 服务与 18 个定时器，`/etc` 下也有改动，配置目录下数万文件。无一在版本控制中。

### 已有工具及其不足

- chezmoi 等 dotfile 管理工具：擅长 dotfile 与跨机配置，但没有逐条改动的台账，也不管 AI 交接。
- etckeeper：极好，能把 `/etc` 纳入 git，但只管 `/etc`。
- home-manager / NixOS：声明式重建很强，但要重写现有全部脚本与状态，成本大。
- Claude Code hooks 等代理治理工具：审计会话事件与配置变化，但不产出资产清单或迁移清单。
- 会话交接笔记（如 NEXT.md）：适合回答“我们做到哪了”，不适合长期资产盘点。

我未找到能同时覆盖三个需求——遗忘、多代理协同、迁移——的单一项目。

### 我所期望的

面向被 AI 代理改动过的机器的本地优先工作台与运维台账：

1. 工作台。一个本地工作台，展示 AI 代理对机器所做的一切改动：完整改动列表、每条改动的详情（见下方台账字段）与状态（待执行、已生效、已回滚、失败）、操作者、时间戳，以及相关 README 的链接。可搜索、可筛选。
2. 台账。每条改动或资产一条记录：名称、用途、路径、类型（脚本、配置、服务、定时器、一次性改动、系统级改动）、触发方式、依赖、归属（哪个代理或人）、最后改动时间与操作者、README 链接、迁移级别（必带、可重建、可丢弃）、状态。
3. 多代理轮换时的强制登记。多个代理在同一台机器上轮换时，各自须通过同一份共享台账登记：动手前声明将要改什么（claim），动手后同轮登记结果。改动未登记，代理任务不算完成；工作台与对账会标出任何从未登记的系统改动，轮换不能悄悄绕开。
4. 每个自动化一份 README 的规范。做什么、怎么运行、依赖与凭据（只写引用，绝不写密钥）、触发与恢复步骤、改动历史与已知坑。
5. 对账脚本。扫描实际的 systemd 单元与定时器、自动化目录、关键配置的修改时间，与台账比对，报告未登记或缺失的资产。每月或迁移前运行。
6. 版本化与迁移。配置与台账入 git（排除密钥）；按迁移级别生成迁移清单；在新机器上演练恢复。

### 非目标

- 无云同步，无第三方数据上传；只做本地。
- 台账、README 与 git 中不存凭据。
- 不做 SaaS，不做多租户；目标就是单个用户的个人机器。

### 验收标准

- 工作台列出每条 AI 改动及其详情与状态；代理新加一个 systemd 单元会作为一条改动出现。
- 任一代理的新会话读台账即可回答“其他代理改了什么”，无需问我。
- 未登记的系统改动，跑一次对账即被标为未登记，且该代理任务不算完成。
- 在干净机器上按迁移清单可恢复全部必带资产，每个可重建资产都有脚本或步骤。
- 台账、README、git 历史中都不出现密钥。

### 呼吁

若你知道有现成开源工具能做到这些，或有能覆盖这三项需求的组合，请告诉我。若你有同样的问题并愿意实现，这份规格可供你动手。欢迎评论。
