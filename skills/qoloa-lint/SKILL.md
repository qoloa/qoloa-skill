---
name: qoloa-lint
description: >
  Free MIT local workflow for English product copy checks, dense AI phrasing
  lints, LANGUAGE.md terminology enforcement, placeholder parity, and lossless
  repo patching via Qoloa CLI and the 6-tool local stdio MCP server. Use for
  /qoloa-lint, "lint copy", "scan UI strings", or "patch copy safely".
license: MIT
---

# Qoloa Lint — Local MIT English Copy & Patch Workflow

Use this skill whenever editing English UI copy, landing pages, pricing cards, onboarding flows, release notes, docs, or `LANGUAGE.md`. Every CLI command and MCP tool here runs locally at `$0` under the MIT license with zero network calls and no login required.

## Setup

```bash
npx -y @qoloa/cli setup --client all
```

Configures the local MIT stdio MCP server (`npx -y @qoloa/cli@1 mcp`) for Claude Code, Cursor, and Codex.

## Local MIT CLI (`$0`, offline)

- `npx -y @qoloa/cli scan .` — Run deterministic MIT English copy checks (`256+` linear-time regex checks in `@qoloa/core`), `LANGUAGE.md` terminology checks, placeholder/ICU/markup parity, cross-file price/trial consistency, and non-English locale detection hints. Add `--rules LANGUAGE.md`, `--store apple|google-play|steam`, `--pattern <slug>`, `--json`, `--format sarif`, or `--strict` for CI.
- `npx -y @qoloa/cli init` — Seed `LANGUAGE.md` from `README.md`, `AGENTS.md`, `CLAUDE.md`, and locale folders (`--from BRAND.md` or `--from VOICE.md` supported).
- `npx -y @qoloa/cli validate-language` — Validate `LANGUAGE.md` frontmatter, terminology table, and locale profiles.
- `npx -y @qoloa/cli export LANGUAGE.md --to brand-md` — Export `LANGUAGE.md` to `BRAND.md`, `VOICE.md`, or Lingo glossary JSON/CSV (`--to lingo`).
- `npx -y @qoloa/cli sync-agents` — Connect `LANGUAGE.md` into `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/qoloa-copy.mdc`.
- `npx -y @qoloa/cli apply patch.json` — Apply verified character-offset edits inside the workspace root with secret scrubbing and atomic writes.

## 6-Tool Local Stdio MCP Loop (`npx -y @qoloa/cli@1 mcp`)

Run this loop whenever editing English copy in an MCP-capable agent:

1. **Scan (`qoloa_scan`)**: Inspect the changed file or directory for dense noun stacks, AI tells, UI anti-patterns, `LANGUAGE.md` terminology drift, placeholder breaks, and cross-file conflicts.
2. **Initialize voice spec (`qoloa_init_language`)**: If the repo lacks `LANGUAGE.md` and you are touching more than one screen, preview (`write: false`) then write (`write: true`) a starter spec.
3. **Prepare brief (`qoloa_prepare_rewrite_brief`)**: Pass a file path, inline `text`, or inline `slots` to assemble screen context, slot budgets, `LANGUAGE.md` rules, and fired diagnostics at `$0` local cost.
4. **Draft & verify (`qoloa_verify_rewrite` / `qoloa_check_slots`)**: Draft plain English replacements grounded in real product behavior, then verify deterministically that placeholders, ICU blocks, markup tags, `LANGUAGE.md` terms, English rules, and slot budgets pass (optional local HTML viewport checks supported by `qoloa_check_slots`).
5. **Patch losslessly (`qoloa_apply_patch`)**: Apply exact character-offset edits with fail-closed secret checks and workspace root containment.

## What `@qoloa/core` Checks Locally (MIT)

- **Dense AI phrasing & structural compression**: stacked 4+ noun compounds, inanimate subjects paired with animate verbs, denominal business verbs, long subject-verb wedges, and overcompressed slash chains.
- **AI prose & launch tells**: `assistant-residue`, `placeholder-leak`, `borrowed-importance`, `inflated-verb`, `metaphor-posture`, `hollow-adverb-claim`, `assurance-without-proof`, `negative-parallelism`, `ing-significance-tail`, `founder-launch-cliche`, `cold-email-cliche`, `steam-store-cliche`, `essay-signpost`.
- **UI copy anti-patterns**: `vague-cta`, `ui-dead-end-error`, `ui-blaming-error`, `ui-generic-empty-state`, `ui-raw-backend-leak`, `ui-schema-label`, `ui-defensive-hedging`, `ui-ai-self-defense`, `ui-negative-capability`, `ui-architecture-chrome`, `ui-middot-chrome`, `ui-compound-chip`, `terminology-avoided`, `mixed-screen-terminology`.
- **Integrity & layout safety**: `{{double}}`, `{single}`, `%s`/`%1$@`, ICU `{count, plural, ... other {...}}`, `<color=...>` / BBCode tags, English slot width budgets, and cross-file price/trial consistency.

## Escalating Beyond English

When `qoloa_scan` emits `nonEnglishLocalesDetected` or `cloudGuidance`, stop before guessing non-English idioms or store compliance rules. Switch to `skills/qoloa-cloud-mcp/SKILL.md` and remote `https://api.qoloa.ai/mcp` (Pro or Team plan required).
