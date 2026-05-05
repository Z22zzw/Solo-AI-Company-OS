# Chinese Translation Design — Solo-AI-Company-OS

**Date:** 2026-05-05
**Status:** Approved

---

## 1. Approach

`zh/` subdirectory mirrors all pure-guidance files with Simplified Chinese translations. Half-functional files (AI ROLE.md, START_PROMPT.md) stay English-only.

## 2. Language Toggle

Each translated file gets a bilingual toggle at the top:

```markdown
> 🌐 Language: **简体中文** | [English](../path/to/original.md)
```

Each English original gets:

```markdown
> 🌐 Language: **English** | [简体中文](zh/path/to/file.md)
```

## 3. Wiki-Link Rules (zh/ files)

- **Pure guidance files** → link to `zh/` copy (e.g. `[[zh/01_Founder/FOUNDER_HOME|Founder Home]]`)
- **Half-functional files** → link to English original (e.g. `[[../03_Company/AI_Employees/AI-01_Founder_Office/START_PROMPT|AI-01 START PROMPT]]`)

## 4. Translation Scope

### Pure Guidance — translate all (mirror in zh/)

Root: README, OBSIDIAN_HOME, FOUNDER_START_HERE, FIRST_30_MINUTES, EXAMPLE_DAY_1, PROJECT_STATUS, LAUNCH_PLAYBOOK, PRODUCT_BOUNDARY, CONTRIBUTING, RELEASE_CHECKLIST, CODEX_RESTART_PROMPT

All subdirectories: README.md, MOC_*.md, DASHBOARD_*.md, System Brain files (*.md except templates), Learning Lab guides, Company operating docs, User Research guides

### Templates — translate labels/explanations, keep field structure

WORKLOG_TEMPLATE, Account templates, Demo templates, User Research templates, Homework templates, Learning submissions

### Half-Functional — stay English

AI-01 through AI-05 ROLE.md, AI-01 through AI-05 START_PROMPT.md, COORDINATION_PROTOCOL.md, scripts/README.md

### Never translated — LICENSE

## 5. Technical Terms Kept in English

Keep English for: AI, PMO, Markdown, Obsidian, wiki-link, MOC (Map of Content), dashboard, worklog, prompt, system prompt, vault, ZIP, GitHub, VS Code, Cursor, PowerShell, Pro Pack, Code Connect, builder, founder office, growth/sales, research/risk, learning tutor

Translate: everyday verbs, adjectives, navigation text, explanations, descriptions, field labels, instructions

## 6. File Count

~50 guidance files translated + ~12 template files translated. ~62 files created under `zh/`.
