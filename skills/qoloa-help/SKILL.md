---
name: qoloa-help
description: >
  Quick reference for Qoloa copy modes, skills, commands, local MIT vs Cloud
  MCP boundary, and LANGUAGE.md workflow. One-shot display. Use for /qoloa-help,
  "qoloa help", or "how do I use qoloa".
license: MIT
---

# Qoloa Help

Display this reference card when invoked. One-shot — do not edit project files or run paid Cloud calls.

## Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Lite** | `/qoloa lite` | Apply the requested edit and flag dense AI phrasing, `LANGUAGE.md` drift, or missing disclosures in one line. |
| **Full** | `/qoloa` | Full copy-check ladder: read `LANGUAGE.md` and code truth, unpack dense AI phrasing, verify with `qoloa_scan` / `qoloa_verify_rewrite`, patch losslessly. Default. |
| **Strict** | `/qoloa strict` | Also push back on ungrounded claims, missing product bounds, or cross-file price/term contradictions before rewriting. |
| **Off** | `/qoloa off` | Pause Qoloa mode for the rest of the session. Resume anytime with `/qoloa`. |

## Skills & Commands

| Skill | Trigger | What it does |
|-------|---------|--------------|
| **qoloa** | `/qoloa [lite\|full\|strict\|off]` | Always-on product copy & voice mode grounded in `LANGUAGE.md` and `@qoloa/core`. |
| **qoloa-lint** | `/qoloa-lint` | Free MIT local English copy lint + 6-tool stdio MCP loop (`npx -y @qoloa/cli@1 mcp`). |
| **qoloa-review** | `/qoloa-review` | Review a diff or PR for truth, disclosures, placeholders, terminology drift, and dense phrasing. Name `uncommitted`, `staged`, `branch`, or a PR link. |
| **qoloa-audit** | `/qoloa-audit` | Whole-repo product copy & localization readiness audit ranked by buyer/trust impact (`Fix 1 first`). |
| **qoloa-voice** | `/qoloa-voice` | Seed, validate, export, and sync `LANGUAGE.md` across repo docs and agent rules. |
| **qoloa-cloud-mcp** | `/qoloa-cloud-mcp` | Remote Qoloa Cloud MCP (`https://api.qoloa.ai/mcp`) for 10-language checks, store rules, and curated references (Pro/Team). |
| **qoloa-help** | `/qoloa-help` | This reference card. |

In Codex CLI and IDE extensions, invoke skills with `$qoloa:qoloa`, `$qoloa:qoloa-review`, or `$qoloa:qoloa-help`. In Claude Code, OpenCode, Gemini CLI, and Antigravity CLI, use the `/qoloa-*` slash forms above.

## Local MIT (`$0`) vs Qoloa Cloud MCP

| Layer | License / Cost | Endpoint / Tool | What runs here |
|-------|----------------|-----------------|----------------|
| **Local MIT** | MIT (`$0` forever, offline) | `npx -y @qoloa/cli@1 mcp` (`6` stdio tools) + `npx -y @qoloa/cli scan .` | Deterministic MIT English copy checks (`256+` linear-time regexes in `@qoloa/core`), `LANGUAGE.md` init/validate/export/sync, placeholder/ICU/markup parity, cross-file price/trial checks, lossless character-offset patching. |
| **Qoloa Cloud MCP** | Paid Pro / Team (0 free cloud credits) | `https://api.qoloa.ai/mcp` | 10-language native checks (`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`), Apple/Google Play/Steam store checks, curated human copywriting reference archive, async rewrite/localization jobs. |

## Quickstart

```bash
# 1. Seed LANGUAGE.md from your repo
npx -y @qoloa/cli init

# 2. Scan English copy & cross-file consistency locally ($0)
npx -y @qoloa/cli scan .

# 3. Wire local stdio MCP into Claude Code, Cursor, and Codex
npx -y @qoloa/cli setup --client all

# 4. Optional (Pro / Team): sign in & connect remote Cloud MCP for 10-language + references
npx -y @qoloa/cli login && npx -y @qoloa/cli setup --cloud
```

Full docs + real copy diffs: https://github.com/qoloa/qoloa-skill · https://qoloa.ai
