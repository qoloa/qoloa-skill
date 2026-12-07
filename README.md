<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="220" alt="Qoloa">
  </picture>
</p>

<h1 align="center">Qoloa</h1>

<p align="center">
  <em>Your vibe-coded product reads like AI slop. Read the screen. Cut the machine voice. Ship words people trust.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-111111?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/MIT%20checks-256%2B%20regexes-111111?style=flat-square" alt="256+ MIT checks">
  <img src="https://img.shields.io/badge/local%20MCP-6%20tools%20%240-111111?style=flat-square" alt="6 local MIT MCP tools">
  <img src="https://img.shields.io/badge/works%20with-18%20agents-111111?style=flat-square" alt="Works with 18 agents">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <img src="assets/hero.svg" width="880" alt="Qoloa Skill overview: 77 MIT English prose and UI rule checks backed by 256+ recheck-verified regexes in @qoloa/core, and 6 local MIT stdio MCP tools.">
</p>

<p align="center">
  <strong>Open-core product copy &amp; voice skill for AI agents.</strong><br>
  <strong>77 MIT English prose &amp; UI rules (256+ recheck-verified checks) &middot; 6 local $0 stdio MCP tools &middot; lossless repo patching</strong><br>
  <strong>Catches dense AI spec-speak, slot overflows, placeholder breaks, and terminology drift offline before any model runs.</strong><br>
  <sub>Verified offline with <code>@qoloa/core</code>. <a href="#what-qoloa-catches">Details</a>.</sub>
</p>

<p align="center">
  <sub><a href="i18n/README.vi.md">Tiếng Việt</a> &middot; <a href="i18n/README.ja.md">日本語</a> &middot; <a href="i18n/README.ko.md">한국어</a> &middot; <a href="i18n/README.zh-CN.md">简体中文</a></sub>
</p>

---

You know how an AI-built product sounds. Six nouns stacked into a headline. An error banner that says *"Card-charge retry exhaustion paused workspace billing."* A button that says *"Operationalize Growth billing"* when the checkout page bills active authors.

Qoloa puts a disciplined product copy editor — backed by an MIT local linter, `LANGUAGE.md`, and lossless span patching — inside your AI agent.

<a id="what-qoloa-catches"></a>
## What Qoloa catches

Modern models rarely sound like outdated hype brochures anymore. They fail through **compressed AI spec-speak**: stacked noun compounds, inanimate subjects paired with animate verbs (`swallows`, `punishes`, `bites`), awkward noun-turned-verbs (`action`, `operationalize`, `calendar`, `backlog`), long em-dash wedges between subject and verb, and slash chains (`record/index/search/export`).

`@qoloa/core` runs **77 deterministic MIT English prose and UI rule checks (`256+` `recheck`-verified regexes)** locally at `$0`, covering:

- **Compressed AI spec-speak:** stacked 3+ noun compounds, inanimate subjects paired with animate verbs, noun-turned-verbs, wedged subject-verb dependencies, and over-compressed slash or em-dash clauses.
- **AI prose &amp; launch tells:** assistant residue, placeholder leaks, negative parallelism (`It's not just X — it's Y`), hollow adverbs, trailing `-ing` significance tails, unverified assurances, founder-launch and cold-email clichés.
- **UI copy &amp; trust breaks:** vague CTAs (`Continue`, `Get Started`), blaming or dead-end errors, raw backend/schema leaks, defensive hedging, and `LANGUAGE.md` terminology drift.
- **Integrity &amp; cross-file consistency:** placeholder/ICU/markup parity (`{{price}}`, `{count}`, `%s`, `<color=...>`), slot budgets, and price/trial mismatches across files.

On Qoloa's held-out `v2.0.0` evaluation suite (`6` screens, `23` copy slots), `checkSlots()` catches **34 deterministic baseline signals** locally before any model runs (**12 structural spec-speak signals** plus **22 slot-budget and `LANGUAGE.md` terminology signals**):

| Held-out screen | Slots | Baseline signals (structural) | Deterministic checks fired on source draft |
|---|---:|---:|---|
| SaaS landing hero (`saas_landing_en`) | 3 | 3 (2) | Stacked noun compound, inanimate-subject verb, slot budget |
| Pricing tier card (`pricing_en`) | 4 | 11 (3) | Noun-turned-verb, avoided terminology, slot budget |
| Mobile paywall (`mobile_paywall_ja`) | 4 | 6 (2) | Over-compressed slash clause, noun-turned-verb, slot budget |
| Fitness onboarding (`onboarding_en`) | 5 | 7 (2) | Wedged dependency clause, noun-turned-verb, slot budget |
| Game HUD &amp; Steam (`game_hud_vi`) | 4 | 4 (1) | Over-compressed slash clause, slot budget |
| Show HN launch (`social_launch_en`) | 3 | 3 (2) | Wedged dependency clause, noun-turned-verb, slot budget |

**The rule was never "shortest copy."** It is: say what the code actually does, unpack compressed spec-speak into plain English, and never cut consent disclosures, auto-renewal and cancellation terms, error recovery, placeholders, or real product limits. Tighter screens happen because every line earns its place.

## Before / after

<p align="center">
  <img src="assets/beforeafter.svg" width="880" alt="SaaS landing hero before and after Qoloa. Without Qoloa: 6-noun stack headline, inanimate-subject animate verbs, 156/145 char overflow, awkward CTA verb. With Qoloa: 0 signals, fits every slot budget.">
</p>

You ask an agent to write the hero for a webhook replay tool. Left on its own, it stacks six nouns into the headline (*"Webhook retry alert latency threshold replay"*), lets the handler *"silently swallow"* events while retry drift *"punishes"* billing, overflows the subhead budget, and labels the button *"Action failed webhooks"*.

Qoloa reads the product facts first, unpacks the compression, and verifies every slot locally with `qoloa_verify_rewrite` before patching.

More survivors in [examples/](examples/).

## The review

`/qoloa-review` reviews a diff or PR like the product editor who answers support tickets and App Store rejections when bad copy ships.

It reads `LANGUAGE.md`, the diff, surrounding screens, sibling locale files, and the backing code paths before reporting. Findings are numbered across **Must fix**, **Should fix**, and **Nice to have**. Each one gives four short lines: **What this is**, **Problem**, **Fix** (with exact replacement text), and **If we skip it** — ending with a clear **Verdict**.

Name any target in plain words: `uncommitted`, `staged`, `branch`, a file path, or a PR link. Lists findings; changes no code.

## The audit

`/qoloa-audit` runs the same discipline across the whole repository. It maps `LANGUAGE.md`, buyer-facing screens (landing, pricing, paywall, onboarding, billing, errors), locale folders, and **runtime copy producers** (LLM system prompts, error serializers, notification templates, enum mappers).

Then it runs `qoloa scan .`, ranks up to 20 findings by buyer and trust impact, and closes with what to fix first (`Verdict: Fix 1 first.`).

## How it works

<p align="center">
  <img src="assets/ladder.svg" width="880" alt="The Qoloa copy-check ladder: 1 truth and LANGUAGE.md first, 2 delete wrapper and filler, 3 unpack compressed spec-speak, 4 name actor and outcome, 5 lock tokens and sibling files, 6 verify deterministically and patch losslessly.">
</p>

The ladder runs *after* reading the screen and backing code, not instead of it: verify what gets saved, charged, retried, or deleted before rewriting a word.

Qoloa draws a clean open-core line between local MIT tooling and remote Cloud workflows:

| Layer | License / Cost | Interface | What runs here |
|-------|----------------|-----------|----------------|
| **Local MIT** | MIT (`$0` forever, offline) | `npx -y @qoloa/cli@1 mcp` (`6` stdio tools) + `npx -y @qoloa/cli scan .` | `77` MIT English prose &amp; UI rules (`256+` `recheck`-verified checks), `LANGUAGE.md` init/validate/export/sync, placeholder/ICU/markup parity, cross-file price/trial checks, lossless character-offset patching. |
| **Qoloa Cloud MCP** | Paid Pro / Team (`0` free cloud credits) | `https://api.qoloa.ai/mcp` (`14` tools) | Native 10-language checks (`vi`, `ja`, `de`, `ko`, `fr`, `zh-Hans`, `es`, `pt-BR`, `ar`), Apple/Google Play/Steam store checks, curated copywriting reference archive, async rewrite and localization jobs. |

When `qoloa_scan` detects non-English files or store copy, the skill escalates cleanly to `/qoloa-cloud-mcp` instead of guessing foreign idioms or inventing rules locally.

## The prompt

Qoloa's skill core lives in [`skills/qoloa/SKILL.md`](skills/qoloa/SKILL.md), paired with six focused workflow skills in [`skills/`](skills/). The compact always-on version, for agents that load a single rules file, is [`AGENTS.md`](AGENTS.md). Every other manifest and command file in this repository adapts those exact instructions to a specific agent host.

## Install

**Claude Code**, as two separate prompts:

```
/plugin marketplace add qoloa/qoloa-skill
```
```
/plugin install qoloa@qoloa
```

**Codex:**

```bash
codex plugin marketplace add qoloa/qoloa-skill
codex plugin add qoloa@qoloa
```

**Skills CLI** (copies all 7 skills into your agent's skills folder):

```bash
npx skills add qoloa/qoloa-skill
```

**Local MIT CLI &amp; 6-tool stdio MCP (`$0`, optional but recommended for deterministic verify + lossless patch):**

```bash
npx -y @qoloa/cli setup --client all
```

**Any other agent:** copy [`AGENTS.md`](AGENTS.md) into your project root, or follow the host-by-host steps for Copilot CLI, Gemini CLI, Antigravity CLI, Hermes Agent, OpenCode, Kimi Code, Qoder, Devin CLI, Grok Build, Goose, Cursor, Windsurf, Cline, Kiro, and Zed in **[INSTALL.md](INSTALL.md)**.

## Commands

| Command | What it does |
|---------|--------------|
| `/qoloa [lite \| full \| strict \| off]` | Set copy-editing intensity or pause Qoloa mode. Default is `full`. |
| `/qoloa-lint` | Run the free MIT local English copy lint and 6-tool stdio MCP loop (`npx -y @qoloa/cli@1 mcp`). |
| `/qoloa-review` | Review uncommitted changes, staged diffs, a branch, or a PR for copy truth, disclosures, placeholders, terminology drift, and compressed spec-speak. |
| `/qoloa-audit` | Whole-repo product copy and localization readiness audit ranked by buyer and trust impact (`Fix 1 first`). |
| `/qoloa-voice` | Seed, validate, export, and sync `LANGUAGE.md` across repo docs and agent rules. |
| `/qoloa-cloud-mcp` | Run the metered remote Cloud MCP (`https://api.qoloa.ai/mcp`, Pro/Team) for 10-language checks, store rules, curated references, and localization jobs. |
| `/qoloa-help` | One-shot reference card for modes, skills, local MIT vs Cloud MCP boundary, and quickstart commands. |

Commands work in skill-capable hosts (Claude Code, Codex, Copilot CLI, Gemini CLI, Antigravity CLI, Hermes Agent, OpenCode, Kimi Code, Qoder, Devin CLI, Grok Build, Goose). In Codex CLI and IDE extensions, invoke them under the plugin namespace (`$qoloa:qoloa-review`). Instruction-only hosts (Cursor rules, Windsurf, Cline, Kiro, Zed) load the always-on ruleset from `AGENTS.md` or their matching rule file.

## FAQ

**Does this require a Qoloa account or API key?**
No. This skill package, `LANGUAGE.md`, the `qoloa` CLI, all `77` English prose &amp; UI rules (`256+` `recheck`-verified checks), and the 6-tool local stdio MCP server are MIT-licensed and run offline at `$0`. Qoloa Cloud MCP (`https://api.qoloa.ai/mcp`) requires an active paid Pro or Team plan when you opt into 10-language checks, store policy scans, or curated reference matching.

**Do I need `LANGUAGE.md` before installing?**
No. Qoloa works immediately on any repo. When your product spans more than a few screens, run `/qoloa-voice` or `npx -y @qoloa/cli init` to generate `LANGUAGE.md` from your existing README, docs, and locale files.

**Does Qoloa print an "AI percentage score"?**
Never. Composite percentage scores tell you nothing actionable. Qoloa reports exact deterministic rule hits, missing buyer disclosures, placeholder breaks, and concrete before/after replacements.

**What about Vietnamese, Japanese, German, Korean, or App Store compliance checks?**
Local `qoloa scan .` detects non-English files and points you to `/qoloa-cloud-mcp`. The skill never fabricates non-English rules or invents store guidelines locally.

**Will it flatten a product that already has a strong voice?**
Plain is the default register, not a rule to erase personality. Put up to three concrete voice traits and real shipped examples in `LANGUAGE.md`, and Qoloa keeps lines that already work.

## License

[MIT](LICENSE). Free forever locally.
