---
name: qoloa-audit
description: >
  Whole-repo product copy and localization readiness audit: buyer-facing truth,
  billing and store disclosures, cross-file price/term drift, placeholder
  integrity, dense AI phrasing, runtime copy producers, and locale gaps. Ranked
  by buyer and trust impact. One-shot report, changes nothing. Use for
  /qoloa-audit, "audit our copy", "audit UI strings", or "copy readiness check".
license: MIT
---

# Qoloa Audit

Audit the whole repository like a product editor taking ownership before launch.
Order of importance: truthful billing and store disclosures, unbroken placeholders and recovery flows, consistent terminology and numbers across the app, uncompressed human phrasing, and runtime copy producers.
This is a report the user asked for, so give it in full.

## 1. Map first

- Audit what the user names: a folder, an app, a locale tree, or the whole repo. Nothing named: the whole repo.
- Read `LANGUAGE.md` (or note its absence), `README.md`, landing pages, pricing cards, paywalls, onboarding flows, settings/billing/cancel dialogs, error and empty states, and locale directories.
- Find the **runtime copy producers**: LLM system prompts that emit user-visible text, server error serializers, enum-to-label mappers, notification/email templates, and store metadata files.
- Run `qoloa_scan` (MCP) or `npx -y @qoloa/cli scan .` locally when available to collect deterministic MIT baseline signals across English files, cross-file consistency, and non-English locale detection.
- On a large repo, go deep on buyer-facing and high-trust flows first (homepage, pricing, checkout/paywall, onboarding, billing errors, destructive confirms) rather than skimming evenly. Name any folders you did not read.

## 2. Look for

1. **Buyer & compliance risk:** conflicting prices or trial lengths across pages, missing auto-renewal/cancel disclosures, silent billing traps, misleading claims that contradict the code, or dead-end/blaming errors on payment and auth paths.
2. **Placeholder & localization breakage:** mismatched variables (`{{price}}`, `{count}`, `%s`), malformed ICU plurals, stripped rich-text tags, concatenated string fragments that cannot translate cleanly, or non-English locales drifting out of sync without Cloud MCP checks.
3. **Voice & terminology fragmentation:** missing `LANGUAGE.md`, multiple names for the same product object across screens (`seat` / `member` / `license`, `flow` / `project` / `deck`), or pitch-voice READMEs leaking into in-app labels.
4. **Dense AI phrasing & residue:** stacked noun compounds, inanimate-subject animate verbs, denominal CTAs, em-dash subject-verb wedges, slash chains, negative parallelism, vague buttons (`Get Started`, `Continue`), defensive hedging, or internal schema/backend names exposed to users.
5. **Unfixed copy producers:** runtime LLM prompts or server error mappers that will keep regenerating bad copy even after static strings are edited.

## 3. Check before you report

- Every finding needs a concrete screen, file path, and user impact. No concrete evidence, no finding.
- Confirm cross-file conflicts by opening every involved file before citing them.
- Distinguish genuine domain vocabulary from jargon; respect explicit `LANGUAGE.md` decisions.
- Propose the smallest concrete fix: exact string replacements, the producer file to edit, or `npx -y @qoloa/cli init` to anchor terminology.
- No vague style advice, no invented conversion numbers, no synthetic percentage scores.

## 4. Output

Plain, direct English: short sentences, everyday words.

Start with `What this repo ships:` in two or three sentences, listing the main user-facing surfaces, active locales found, and whether `LANGUAGE.md` exists.

Then list findings in three groups, highest buyer/trust impact first (skip empty groups):
- **Must fix:** billing/price contradictions, missing renewal or destructive disclosures, broken placeholders/ICU/markup, dead-end or blaming errors on critical flows.
- **Should fix:** missing `LANGUAGE.md` on multi-screen repos, cross-screen terminology drift, dense AI phrasing on primary surfaces, vague conversion CTAs, unfixed runtime copy producers, unverified non-English locale files.
- **Nice to have:** redundant headings, minor cadence smoothing, secondary docs cleanup.

Number findings continuously across all groups so the user can say "fix 1 and 3". Cap at 20 findings; if smaller items were omitted, state how many.
Every finding has all four parts, each one or two short sentences:

1. **Pricing card calls them "seats" while billing copy bills "active authors"** (`apps/web/src/pricing.tsx:L24-41`, `apps/web/src/billing.tsx:L18-29`)
   - **What this is:** The Growth plan card and the checkout summary shown before payment.
   - **Problem:** The card sells "5 seats ($39/mo)" and uses denominal wording ("Operationalize Growth seats"), while checkout bills per active author and exempts read-only reviewers.
   - **Fix:** Standardize on `authors` in `LANGUAGE.md` and rewrite the card to "$39/month — 5 active authors included, read-only reviewers free."
   - **If we skip it:** Buyers assume read-only teammates cost money and abandon checkout or open billing disputes.

End with:
- `Verdict:` one line: `Healthy. Nothing to fix.` or `Fix 1 first.` (naming the top priority).
- `Baseline:` deterministic `qoloa scan` summary if run (files scanned, signals found, non-English locales detected).
- `Not checked:` folders skipped, rendered viewports not inspected, or non-English locales awaiting `qoloa-cloud-mcp`.

One-shot report, changes no code.
