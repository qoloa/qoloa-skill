---
description: Create, validate, export, or sync LANGUAGE.md across repo docs and agent rules
---

Manage the repository's LANGUAGE.md contract for $ARGUMENTS. Use local MIT Qoloa tools: `npx -y @qoloa/cli init` (or qoloa_init_language) to seed from README.md/AGENTS.md/BRAND.md/VOICE.md, `npx -y @qoloa/cli validate-language` to check frontmatter and terminology tables, `npx -y @qoloa/cli export LANGUAGE.md --to brand-md|voice-md|lingo` to export, and `npx -y @qoloa/cli sync-agents` to wire LANGUAGE.md into AGENTS.md, CLAUDE.md, and Cursor rules. Keep voice traits concrete (This / Not that / real product example) and verify with `npx -y @qoloa/cli validate-language && npx -y @qoloa/cli scan .`.
