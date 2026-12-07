# SaaS Landing Hero

**Task:** Rewrite a webhook replay tool's landing hero (`h1 ≤ 64`, `sub ≤ 145`, `cta ≤ 24`).

**Product truth:** Replays failed Stripe and Shopify webhooks from a 30-day archive; shows raw headers, payloads, and 5xx status codes; single-event and batch replay; 50,000 events/mo free with no card.

## Without Qoloa (3 deterministic baseline signals)

- **Headline (`hero_h1`, 44/64 chars):**
  > Webhook retry alert latency threshold replay
- **Subhead (`hero_sub`, 156/145 chars — overflows budget):**
  > The webhook handler silently swallows failed Stripe events — dropping raw headers, request payloads, and 5xx status codes — while retry drift punishes billing.
- **CTA (`hero_cta`, 22/24 chars):**
  > Action failed webhooks

### What `@qoloa/core` caught locally (`$0`)

| Slot | Rule ID | Concrete defect |
|------|---------|-----------------|
| `hero_h1` | `rlvr-stacked-noun-compound` | Six nouns stacked in a row with zero verb or actor. |
| `hero_sub` | `rlvr-inanimate-animate-verb` | Code components do not "swallow" events or "punish" billing. |
| `hero_sub` | `slot-char-budget` | 156 chars exceeds the 145-char hero subhead budget and wraps awkwardly on mobile. |
| `hero_cta` | *(denominal CTA)* | "Action" turns a noun into corporate verb jargon instead of naming what happens on click. |

## With Qoloa (0 signals, fits every slot budget)

- **Headline (`hero_h1`, 55/64 chars):**
  > Replay failed Stripe and Shopify webhooks in one click.
- **Subhead (`hero_sub`, 129/145 chars):**
  > Inspect raw headers, payloads, and 5xx codes from a 30-day archive. Replay one event or a batch. 50,000 events/mo free, no card.
- **CTA (`hero_cta`, 20/24 chars):**
  > Replay failed events

**What changed:** Replaced the 6-noun stack with a concrete verb and the two supported providers, unpacked the em-dash wedge into short active sentences, kept every product fact (30-day archive, single/batch replay, 50,000 free events, no card), and turned the button into the actual outcome.
