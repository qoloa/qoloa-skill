---
description: Run metered remote Qoloa Cloud MCP (10-language checks, store rules, curated references)
---

Run the remote Qoloa Cloud MCP playbook (https://api.qoloa.ai/mcp) for $ARGUMENTS. Follow the exact metered order: (1) qoloa_get_credits (0 credits), (2) qoloa_match_references (1 credit, limit <= 5), (3) qoloa_get_reference (1 credit, 1-2 slugs), (4) qoloa_scan_multilingual (0 credits English / 1 credit non-English or Apple/Google Play/Steam store checks), (5) qoloa_start_flow_job + qoloa_get_flow_job (0 credits to poll). Hard stop rule: on any isError: true response, stop calling remote tools immediately, never retry in a loop or fabricate references/non-English rules locally, and surface the exact error message plus https://qoloa.ai/pricing or `npx -y @qoloa/cli login`.
