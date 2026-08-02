# Using API Platform Skills

[English](README.md) | **中文**

<p align="center">
  <strong>独立 Agent Skill 项目</strong> · <code>using-api-platform-skills</code>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT" /></a>
  <a href="https://github.com/agentskills/agentskills"><img src="https://img.shields.io/badge/format-Agent%20Skills-111827" alt="Agent Skills" /></a>
</p>

Route API work to the right API Platform skill. Use when the user mentions APIs, OpenAPI, versioning, breaking changes, deprecation, webhooks, idempotency, contract tests, ship-check, or is unsure which skill to load. Also when they say "/api-ship-check", "which API skill", "api platform", or in Chinese "接口审查", "兼容性", "破坏性变更", "弃用", "幂等", "Webhook", "变更日志", "该用哪个 skill". Do NOT use for pure REST naming/style (plural nouns only).

---

## 安装（Claude Code）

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

安装到 Claude 时目录名是 **`using-api-platform-skills`**（不加 `skill-` 前缀）：

`~/.claude/skills/using-api-platform-skills/`

装完后请重启 Claude Code。

### 插件方式

```text
/plugin marketplace add Wanbinyu/skill-using-api-platform-skills
/plugin install using-api-platform-skills@using-api-platform-skills
/reload-plugins
```

---

## 这个 skill 做什么

正文说明见 [`SKILL.md`](SKILL.md)（与 `skills/using-api-platform-skills/SKILL.md` 相同）。

触发词在 `SKILL.md` 顶部 YAML 的 `description` 里（常含中英文）。

> **说明：** `SKILL.md` 正文以**英文**为主，方便 agent 稳定执行。  
> 给人看的文档提供双语：[`README.md`](README.md)（英文）+ 本文件（中文）。

---

## 一个 skill = 一个项目

本仓库**只包含这一个 skill**。  
若要一次安装整包相关技能：

- 合集：[api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- 目录：[`CATALOG.zh-CN.md`](../CATALOG.zh-CN.md) / [`CATALOG.md`](../CATALOG.md)

---

## 目录结构

```text
skill-using-api-platform-skills/   （GitHub）或  solo/using-api-platform-skills/  （本地）
  README.md              # 英文
  README.zh-CN.md        # 中文
  SKILL.md
  skills/using-api-platform-skills/SKILL.md
  scripts/install.ps1
  .claude-plugin/
```

## 许可证

MIT · [Wanbinyu](https://github.com/Wanbinyu)
