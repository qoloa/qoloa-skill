---
name: qoloa-voice
description: >
  Create, validate, export, and sync LANGUAGE.md — the single-source product
  voice, terminology, state-pattern, and locale contract for humans and AI
  agents. Use for /qoloa-voice, "create LANGUAGE.md", "validate LANGUAGE.md",
  "sync voice rules", or "export glossary".
license: MIT
---

# Qoloa Voice — `LANGUAGE.md` Contract Workflow

`LANGUAGE.md` lives at the repository root so every human writer, coding agent, and CI check shares one voice, one word per concept, and one set of non-negotiable copy boundaries. Everything in this workflow runs locally at `$0` under the MIT license.

## When to run

- Starting a new product or cleaning up copy across more than a few screens.
- Importing an existing `BRAND.md` or `VOICE.md` into structured `LANGUAGE.md` format.
- Locking terminology after noticing drift (`seat` vs `author`, `workspace` vs `project`, `Sign in` vs `Log in`).
- Wiring `LANGUAGE.md` into `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/` so every agent session reads it first.

## Local MIT Commands (`$0`)

1. **Seed from your repo** (reads `README.md`, `AGENTS.md`, `CLAUDE.md`, and locale files):
   ```bash
   npx -y @qoloa/cli init
   ```
   Or import existing voice docs:
   ```bash
   npx -y @qoloa/cli init --from BRAND.md
   npx -y @qoloa/cli init --from VOICE.md
   ```
   In MCP hosts, call `qoloa_init_language` with `write: false` to preview and `write: true` to write.

2. **Validate structure & tables**:
   ```bash
   npx -y @qoloa/cli validate-language
   ```
   Checks YAML frontmatter (`product`, `domain`, `default_locale`, `target_locales`, `register`), terminology tables, and locale profiles.

3. **Sync across agent rule files**:
   ```bash
   npx -y @qoloa/cli sync-agents
   ```
   Connects `@LANGUAGE.md` into `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/qoloa-copy.mdc` without overwriting unrelated project rules.

4. **Export for external tools**:
   ```bash
   npx -y @qoloa/cli export LANGUAGE.md --to brand-md
   npx -y @qoloa/cli export LANGUAGE.md --to voice-md
   npx -y @qoloa/cli export LANGUAGE.md --to lingo
   ```

## What makes a strong `LANGUAGE.md`

Keep it short, specific, and filled with real lines from the product — never generic adjectives like "friendly yet professional":

- **Frontmatter:** `product`, `domain`, `default_locale`, `target_locales`, `register` (`plain`, `conversational`, `formal`, or `technical`).
- **Voice (max 3 traits):** Each trait must be a decision someone could disagree with, written as `This` / `Not that` / `Applies to` / `Example from the product`.
- **Person:** Who speaks (`you` for instructions, `we` for policies/support, impersonal labels for buttons and tables).
- **Expression budget:** Where voice can carry personality (landing heroes, launch notes) and where it stays plain (billing, errors, store disclosures, CLI output).
- **Terminology table:** `Concept | Use | Avoid | Scope` — one canonical word per concept, enforced deterministically by `qoloa scan`.
- **Conventions:** Casing (e.g. sentence case on buttons), currency/number formatting, punctuation rules, device verbs.
- **State patterns:** Real templates for Error, Empty (first use / no results), Loading, Success, and Destructive confirmation.
- **Never-lines:** Explicit boundaries no growth metric may override (e.g. no guilt copy on cancel, no hidden auto-renewal terms, no synthetic percentage scores).
- **Locales (if multilingual):** Per-locale formality/pronoun register, English terms to preserve verbatim (`API`, `CLI`, `PR`, `Webhook`), and UI verb style — paired with `qoloa-cloud-mcp` when running non-English lints or localization.

## Verify after editing

Run `npx -y @qoloa/cli validate-language && npx -y @qoloa/cli scan .` to confirm `LANGUAGE.md` parses cleanly and catches real drift in the repo.
