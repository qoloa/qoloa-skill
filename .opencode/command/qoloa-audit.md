---
description: Audit whole-repo product copy and localization readiness ranked by buyer impact
---

Audit the repository copy in $ARGUMENTS (default: whole repo) ranked by buyer and trust impact. Map LANGUAGE.md, landing, pricing, paywall, onboarding, billing, error/empty states, runtime copy producers (system prompts, error serializers, notification templates), and locale directories. Run qoloa_scan or `npx -y @qoloa/cli scan .` locally as baseline radar. Start with 'What this repo ships:', then up to 20 numbered findings grouped Must fix / Should fix / Nice to have with four bullets each (What this is, Problem, Fix, If we skip it). End with Verdict (for example 'Fix 1 first.'), Baseline, and Not checked. One-shot report, change no code.
