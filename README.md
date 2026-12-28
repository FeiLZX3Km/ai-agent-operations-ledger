# Looking for existing tooling — or an implementer — for an AI-agent operations ledger

I run several AI coding agents on one personal Linux machine. Over months they have written scripts, edited dotfiles, added systemd units and timers, and patched configs for me. That work has become hard to keep track of, and I suspect I am not alone.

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

## 中文摘要

因为任务轻重与成本控制，同一台电脑上用了三个以上 AI，各写各的脚本、各自调整系统设置。日久成为安全隐患与管理压力，对不懂技术、审不了改动的新手更甚。期望一个本地工作台与台账，展示全部 AI 改动、详情与状态，多 AI 轮换时强制登记（改动前声明，改动后同轮登记，未登记不算完成并由对账标出），配 README 规范、对账脚本与迁移清单。已知开源工具无单一项目覆盖，若你有现成方案或愿意实现，欢迎讨论。
