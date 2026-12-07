# SaaS Pricing Tier Card

**Task:** Rewrite a Growth plan pricing card (`tier_title ≤ 30`, `tier_desc ≤ 135`, `tier_cta ≤ 24`, `tier_note ≤ 95`) against `LANGUAGE.md` (use `authors`, avoid `seat` and `license`).

**Product truth:** Growth plan is `$39/month` (`$390/year`), includes 5 active authors, `$8/month` per extra author, read-only reviewers are free, includes custom domain, search, and GitHub release sync, cancel anytime.

## Without Qoloa (11 deterministic baseline signals)

- **Title (`tier_title`, 31/30 chars):**
  > Growth — Usage-tiered seat plan
- **Description (`tier_desc`, 144/135 chars):**
  > PR authorship metering — excluding Dependabot, Renovate, and zero-copy commits across bursty CI pipelines — operationalizes active seat billing.
- **CTA (`tier_cta`, 27/24 chars):**
  > Operationalize Growth seats
- **Note (`tier_note`, 90/95 chars):**
  > Overage license billing applies per active seat; footnote it on checkout or contact sales.

### What `@qoloa/core` caught locally (`$0`)

| Slot | Rule IDs | Concrete defect |
|------|----------|-----------------|
| `tier_title` | `terminology-avoided`, `slot-char-budget` | Uses banned `seat` (`LANGUAGE.md` requires `authors`) and exceeds 30 chars. |
| `tier_desc` | `rlvr-denominal-verb`, `terminology-avoided`, `slot-char-budget` | Long em-dash wedge plus denominal `operationalizes`, banned `seat`, and overflow. |
| `tier_cta` | `rlvr-denominal-verb`, `terminology-avoided`, `slot-char-budget` | "Operationalize Growth seats" is jargon, breaks terminology, and wraps on a card button. |
| `tier_note` | `rlvr-denominal-verb`, `terminology-avoided` (×2) | Uses `license`, `seat`, denominal `footnote it`, and invents `contact sales` drift. |

## With Qoloa (0 signals, matches `LANGUAGE.md` and budgets)

- **Title (`tier_title`, 20/30 chars):**
  > Growth — $39/month
- **Description (`tier_desc`, 118/135 chars):**
  > Includes 5 active authors, custom domain, search, and GitHub release sync. Bots and read-only reviewers are free.
- **CTA (`tier_cta`, 18/24 chars):**
  > Start Growth plan
- **Note (`tier_note`, 73/95 chars):**
  > $8/month per extra active author. Billed monthly or $390/yr. Cancel anytime.

**What changed:** Aligned every slot to `authors` from `LANGUAGE.md`, cut denominal verbs (`operationalizes`, `footnote it`), removed the ungrounded `contact sales` drift, and put the real price, included limits, and free-reviewer rule where buyers scan first.
