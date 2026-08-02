# Using API Platform Skills

**English** | [中文](README.zh-CN.md)

<p align="center"><strong>One skill. Install in 30 seconds. Use in Claude / Codex / Cursor.</strong></p>
<p align="center"><code>using-api-platform-skills</code> · MIT · Agent Skills format</p>

---

## Start here

### Install

```powershell
git clone https://github.com/Wanbinyu/skill-using-api-platform-skills.git
cd skill-using-api-platform-skills
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-using-api-platform-skills.git
cd skill-using-api-platform-skills
chmod +x scripts/install.sh && ./scripts/install.sh --claude
```

→ `~/.claude/skills/using-api-platform-skills/` · **Restart Claude Code**

### Then say (examples)

- *Use the `using-api-platform-skills` skill on my current change.*
- Or any phrase matching the triggers in `SKILL.md` frontmatter (EN + ZH).

---

## What this skill is for

Route API work to the right API Platform skill. Use when the user mentions APIs, OpenAPI, versioning, breaking changes, deprecation, webhooks, idempotency, contract tests, ship-check, or is unsure which skill to load. Also when they say "/api-ship-check", "which API skill", "api platform", or in Chinese "接口审查", "兼容性", "破坏性变更", "弃用", "幂等", "Webhook", "变更日志", "该用哪个 skill". Do NOT use for pure REST naming/style (plural nouns only).

Full workflow (steps, exit criteria, report template): **[`SKILL.md`](SKILL.md)**

> Human docs: EN + [中文](README.zh-CN.md).  
> `SKILL.md` body is English so agents execute consistently.

---

## One skill = one project

- This repo: **only** `using-api-platform-skills`
- Bulk packs: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- All solo skills: https://github.com/Wanbinyu?tab=repositories&q=skill-

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-using-api-platform-skills
/plugin install using-api-platform-skills@using-api-platform-skills
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
