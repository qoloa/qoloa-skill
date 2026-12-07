# Billing Error & Cancel Recovery

**Task:** Rewrite two high-stakes billing surfaces: a failed-card banner written in RLVR spec-speak, and a SaaS cancel modal (`Dockline Billing`) that conflates voluntary cancellation with failed-payment suspension.

## 1. Failed-card banner (`LANGUAGE.md` English rewrite)

### Without Qoloa
> Card-charge retry exhaustion paused workspace billing. Update payment method to resume webhook ingestion.

**What failed:** Stacked noun compound (`Card-charge retry exhaustion`), vague retry count, and internal system phrasing (`workspace billing`, `webhook ingestion`).

### With Qoloa
> We couldn't charge your card after 3 tries, so webhook delivery is paused. Update your card in Billing to restart it.

**What changed:** Named what failed (`couldn't charge your card after 3 tries`), what paused (`webhook delivery`), and the exact recovery path (`Update your card in Billing`).

---

## 2. SaaS cancel modal (`Dockline Billing`)

### Without Qoloa

- **Title:** `Cancel Dockline Pro?`
- **Body:**
  > If you cancel, your workspace stays active until the end of the current billing period, then access ends and webhook flows stop sending. If a payment fails and retries are exhausted, the same thing happens immediately: the workspace is suspended and webhook flows stop until you update payment and reactivate.
- **Actions:** `Cancel subscription` · `Keep subscription`

**What failed:**
- Conflates voluntary cancellation with failed-card dunning policy in one cold paragraph.
- Threatens shutoff without naming the customer's actual saved endpoints, retry rules, or exact end date.
- Gives seasonal teams between launches no pause option.

### With Qoloa

- **Title:** `Taking a break between launches?`
- **Summary:**
  > Your 6 webhook endpoints, custom retry rules, and 30-day replay logs stay intact if you pause. If a card failed after 3 tries, update your card in Billing to restart delivery.
- **Options:**
  - `Pause billing for 60 days ($0)` — `Keep every endpoint and replay rule saved. Billing resumes only when you press Resume.`
  - `Switch to Free ($0/mo)` — `Keep 50,000 events/mo and read-only access to past replay logs.`
- **Primary action:** `Pause for 60 days`
- **Honest exit:** `Cancel subscription on May 31`

**What changed:** Listed the customer's real saved assets, offered a zero-cost pause and Free tier fallback, separated failed-card recovery cleanly, and kept an honest date-stamped cancel button with zero guilt copy.
