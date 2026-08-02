# Using API Platform Skills

**English** | [中文](README.zh-CN.md)

<p align="center">
  <strong>Standalone Agent Skill</strong> · <code>using-api-platform-skills</code>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT" /></a>
  <a href="https://github.com/agentskills/agentskills"><img src="https://img.shields.io/badge/format-Agent%20Skills-111827" alt="Agent Skills" /></a>
</p>

Route API work to the right API Platform skill. Use when the user mentions APIs, OpenAPI, versioning, breaking changes, deprecation, webhooks, idempotency, contract tests, ship-check, or is unsure which skill to load. Also when they say "/api-ship-check", "which API skill", "api platform", or in Chinese "接口审查", "兼容性", "破坏性变更", "弃用", "幂等", "Webhook", "变更日志", "该用哪个 skill". Do NOT use for pure REST naming/style (plural nouns only).

---

## Install (Claude Code)

```powershell
git clone https://github.com/Wanbinyu/skill-using-api-platform-skills.git
cd skill-using-api-platform-skills
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-using-api-platform-skills.git
cd skill-using-api-platform-skills
chmod +x scripts/install.sh
./scripts/install.sh --claude
```

Claude skill id remains **`using-api-platform-skills`** (no `skill-` prefix):

`~/.claude/skills/using-api-platform-skills/`

Restart Claude Code after install.

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-using-api-platform-skills
/plugin install using-api-platform-skills@using-api-platform-skills
/reload-plugins
```

---

## What this skill does

See [`SKILL.md`](SKILL.md) (same as `skills/using-api-platform-skills/SKILL.md`).

The YAML `description` at the top of `SKILL.md` holds triggers (often EN + ZH).

> **Note:** `SKILL.md` body is English so agents follow instructions reliably.  
> Human docs are bilingual: this file + [`README.zh-CN.md`](README.zh-CN.md).

---

## One skill = one project

This repo ships **only this skill**.  
Bulk install of related skills:

- Collection: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- Catalog: [`CATALOG.md`](../CATALOG.md) / [`CATALOG.zh-CN.md`](../CATALOG.zh-CN.md) (local `G:\\skill\\solo`)

---

## Layout

```text
skill-using-api-platform-skills/   (GitHub)  or  solo/using-api-platform-skills/  (local)
  README.md              # English
  README.zh-CN.md        # Chinese
  SKILL.md
  skills/using-api-platform-skills/SKILL.md
  scripts/install.ps1
  .claude-plugin/
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
