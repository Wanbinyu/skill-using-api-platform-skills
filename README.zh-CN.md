# Using API Platform Skills

[English](README.md) | **中文**

<p align="center"><strong>一个 skill · 30 秒安装 · 用于 Claude / Codex / Cursor</strong></p>
<p align="center"><code>using-api-platform-skills</code> · MIT · Agent Skills 格式</p>

---

## 先从这里开始

### 安装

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

→ `~/.claude/skills/using-api-platform-skills/` · **请重启 Claude Code**

### 然后可以直接说

- 「用 `using-api-platform-skills` skill 处理我当前的改动」
- 或匹配 `SKILL.md` 顶部 `description` 里的中英文触发词

---

## 这个 skill 解决什么

Route API work to the right API Platform skill. Use when the user mentions APIs, OpenAPI, versioning, breaking changes, deprecation, webhooks, idempotency, contract tests, ship-check, or is unsure which skill to load. Also when they say "/api-ship-check", "which API skill", "api platform", or in Chinese "接口审查", "兼容性", "破坏性变更", "弃用", "幂等", "Webhook", "变更日志", "该用哪个 skill". Do NOT use for pure REST naming/style (plural nouns only).

完整流程（步骤、完成标准、报告模板）见：**[`SKILL.md`](SKILL.md)**

> 给人看的文档：本页中文 + [English](README.md)。  
> `SKILL.md` 正文以英文为主，方便 agent 稳定执行。

---

## 一个 skill = 一个项目

- 本仓库：**仅** `using-api-platform-skills`
- 整包装：[api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- 全部独立 skill：https://github.com/Wanbinyu?tab=repositories&q=skill-

### 插件

```text
/plugin marketplace add Wanbinyu/skill-using-api-platform-skills
/plugin install using-api-platform-skills@using-api-platform-skills
```

## 许可证

MIT · [Wanbinyu](https://github.com/Wanbinyu)
