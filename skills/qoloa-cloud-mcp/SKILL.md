---
name: qoloa-cloud-mcp
description: >
  Playbook for remote Qoloa Cloud MCP (https://api.qoloa.ai/mcp): checking
  credits, matching curated human copywriting references, running native
  10-language scans and store policy checks, and starting async rewrite or
  localization flow jobs. Use for /qoloa-cloud-mcp, non-English localization,
  store compliance checks, or curated reference matching.
license: MIT
---

# Qoloa Cloud MCP (`https://api.qoloa.ai/mcp`) — Metered Remote Playbook

Use this skill when your task goes beyond free local MIT English linting and needs:
- native 10-language lint packs (`en`, `vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`) covering natural idioms, formality register, CJK/RTL line breaks, and diacritic layout safety
- Apple App Store, Google Play, and Steam store policy checks
- curated human copywriting reference blueprints matched to your surface and locale
- timed video script briefs or managed rewrite/transcreation jobs

This open-source skill ships zero datasets and zero non-English rule packs. All curated references and non-English rule engines live on remote Qoloa Cloud MCP.

**Plan boundary (hard paywall):** Free accounts include `$0` local MIT English linting (`npx -y @qoloa/cli scan .` and local stdio MCP) and zero cloud credits. A paid **Pro** or **Team** plan is required for all Cloud MCP tools, private archive lookups, 10-language scans, and cloud rewrite or localization runs (`https://qoloa.ai/pricing`).

## Connect Remote Cloud MCP

1. Sign in once via CLI:
   ```bash
   npx -y @qoloa/cli login
   ```
2. Configure both local MIT stdio MCP and remote Cloud MCP:
   ```bash
   npx -y @qoloa/cli setup --cloud
   ```
   Remote endpoint: `https://api.qoloa.ai/mcp` (paid Pro or Team plan required; Free accounts have zero cloud credits — see `https://qoloa.ai/pricing`).

## Standard Metered Call Order

Follow this exact sequence to avoid wasted credits:

1. **`qoloa_get_credits` (0 credits)**
   - Call first in a new session to check `tier`, `remainingCredits`, and rate limits.
   - Free accounts have `0` cloud credits and no Cloud MCP access. If `tier === "free"` or `remainingCredits <= 0`, stop immediately and inform the user clearly with `https://qoloa.ai/pricing` instead of calling paid tools.
2. **`qoloa_match_references` (1 credit, Pro/Team)**
   - Pass focused context (`query`, `intent`, `draft`, `diagnosticRuleIds`, `locale`, `surface`, `channel`, `limit <= 5`) to retrieve ranked human copywriting blueprints for your exact surface and language.
   - Keep `limit` tight (3 to 5); never paginate repeatedly or request broad archive dumps.
3. **`qoloa_get_reference` (1 credit, Pro/Team)**
   - Fetch the full craft breakdown and contrast notes only for the 1 or 2 slugs you actually intend to apply.
4. **`qoloa_scan_multilingual` (Pro/Team — 1 credit for non-English or store checks)**
   - Run native 10-language idiom, formality register, script/RTL layout, and Apple/Google Play/Steam store policy checks. (For `$0` offline English checks, use local MIT `qoloa-lint` instead.)
5. **`qoloa_start_flow_job` + `qoloa_get_flow_job` (Pro/Team metered / 0 credits to poll)**
   - Start idempotent async jobs (`flow_rewrite`, `flow_localize`, `render_url`, `card_export`) with an `idempotencyKey`, then poll `qoloa_get_flow_job` (0 credits) until `completed` or `failed`.

## Cloud CLI Equivalents

- `npx -y @qoloa/cli localize --to vi,ja,de .` — Transcreate screens in full context via Qoloa Cloud.
- `npx -y @qoloa/cli references "pricing card"` — Search the Qoloa Cloud copywriting reference archive.
- `npx -y @qoloa/cli script . --runtime 15 --to ja,vi` — Draft and adapt timed video scripts via Qoloa Cloud.
- `npx -y @qoloa/cli pull <reviewId> --apply` — Pull and apply verified edits from a Cloud review.

## Hard Error & Credit-Stop Rule

Whenever any remote tool returns `isError: true` (for example `UPGRADE_REQUIRED`, `BUDGET_EXCEEDED`, `RATE_LIMITED`, or expired auth):

- **Stop calling remote Cloud MCP tools immediately.** Do NOT retry in a loop and do NOT fabricate copywriting references or invent non-English localization rules locally.
- Surface the exact server message and upgrade link (`https://qoloa.ai/pricing`) or sign-in command (`npx -y @qoloa/cli login`) directly to the user so they can decide how to proceed.
- Fall back to local MIT `qoloa-lint` only for English copy checks, `LANGUAGE.md` checks, and lossless patching.
