# Agent Portability

`@qoloa/skill` is an agent-portable MIT skill distribution. The seven skills in `skills/` hold Qoloa's core copy-editing, linting, review, audit, `LANGUAGE.md`, and Cloud MCP workflows; host-specific files are thin adapters that load those workflows cleanly into each agent.

## Supported Adapters

| Host | Files | Notes |
|------|-------|-------|
| Claude Code | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `commands/`, `skills/` | Plugin marketplace install exposing all 7 skills and `/qoloa*` slash commands. |
| Codex | `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, `skills/`, `AGENTS.md` | Plugin install under `$qoloa:*` namespace plus root `AGENTS.md` always-on context. |
| GitHub Copilot CLI | `.github/plugin/plugin.json`, `.github/plugin/marketplace.json`, `commands/`, `skills/`, `.github/copilot-instructions.md` | Plugin install (`/qoloa:qoloa-review`, etc.) plus instruction-only fallback via `.github/copilot-instructions.md` or `AGENTS.md`. |
| GitHub Copilot Chat (IDE) | `.github/copilot-instructions.md` | Repository instruction file byte-synced with `AGENTS.md`. |
| Gemini CLI | `gemini-extension.json`, `AGENTS.md`, `commands/`, `skills/` | Extension manifest sets `contextFileName` to `AGENTS.md` and auto-discovers `commands/*.toml` and `skills/`. |
| Antigravity CLI & IDE | `plugin.json`, `skills/`, `commands/`, `AGENTS.md`, `.agents/rules/qoloa.md` | `agy plugin install` installs all 7 skills and converts `commands/*.toml` to slash commands; `AGENTS.md` / `.agents/rules/qoloa.md` provide always-on rules. |
| Hermes Agent | `plugin.yaml`, `skills/` | Declares all 7 bundled skills and commands for Hermes Agent. |
| OpenCode | `opencode.json`, `.opencode/command/`, `AGENTS.md`, `skills/` | Auto-loads `AGENTS.md` and exposes all 7 `/qoloa*` slash commands via `.opencode/command/*.md`. |
| Kimi Code | `.kimi-plugin/plugin.json`, `AGENTS.md`, `skills/` | `systemPromptPath` loads `AGENTS.md` every turn and exposes all 7 skills as slash commands. |
| Qoder | `.qoder-plugin/plugin.json`, `.qoder/rules/qoloa.md`, `skills/`, `AGENTS.md` | Loads `AGENTS.md` / `.qoder/rules/qoloa.md` plus all 7 skills via plugin manifest. |
| Devin CLI | `.devin-plugin/plugin.json`, `skills/` | Plugin install exposing all 7 skills under `/qoloa:<skill>`. |
| Grok Build | `plugin.json`, `.grok-plugin/marketplace.json`, `skills/`, `commands/` | Plugin marketplace pointing at `./skills` for all 7 Qoloa workflows. |
| Goose | `plugin.json`, `skills/`, `AGENTS.md` | Imports all 7 skills as `qoloa:<skill>` and reads `AGENTS.md` for always-on guidance. |
| Cursor | `.cursor/rules/qoloa.mdc` | Always-on `.mdc` rule (`alwaysApply: true`), byte-synced with `AGENTS.md`. |
| Windsurf | `.windsurf/rules/qoloa.md` | Project rule byte-synced with `AGENTS.md`. |
| Cline | `.clinerules/qoloa.md`, `skills/`, `AGENTS.md` | Project rule byte-synced with `AGENTS.md` plus `skills/` support. |
| Kiro | `.kiro/steering/qoloa.md` | Steering rule (`inclusion: always`), byte-synced with `AGENTS.md`. |
| Zed | `AGENTS.md` | Auto-includes `AGENTS.md` from the worktree root for the Agent Panel. |
| Skills CLI (`skills.sh`) | `skills/`, `skills/plugin.json` | Installs all 7 `SKILL.md` directories cleanly across skill-compatible agents. |
| Generic agents | `AGENTS.md` or `skills/*/SKILL.md` | Copy the compact rule file or load any individual skill directly. |

## Adapter Rule

Keep adapters thin and drift-free:
- When a host supports skills or file-based commands, point it at `skills/` and `commands/` (or `.opencode/command/`).
- When a host loads a rules file, keep its body byte-identical to `AGENTS.md` (host-specific YAML frontmatter stripped) — enforced by `node scripts/check-rule-copies.js`.
- Keep every version-bearing manifest pinned to the same `X.Y.Z` semver — enforced by `node scripts/check-versions.js`.
- Keep this package 100% MIT open-core clean with zero closed-cloud datasets, private locale rule internals, or backend model IDs — enforced by `node scripts/check-open-core-boundary.js`.

## Portable Behavior

- `skills/qoloa/SKILL.md`: always-on product copy & voice mode (`lite`, `full`, `strict`, `off`)
- `skills/qoloa-lint/SKILL.md`: free MIT local English copy lint & 6-tool stdio MCP loop (`npx -y @qoloa/cli@1 mcp`)
- `skills/qoloa-review/SKILL.md`: structured diff/PR product copy review (`Must fix` / `Should fix` / `Nice to have`)
- `skills/qoloa-audit/SKILL.md`: whole-repo product copy & localization readiness audit (`Fix 1 first`)
- `skills/qoloa-voice/SKILL.md`: create, validate, export, and sync `LANGUAGE.md`
- `skills/qoloa-cloud-mcp/SKILL.md`: metered remote Qoloa Cloud MCP playbook (`https://api.qoloa.ai/mcp`)
- `skills/qoloa-help/SKILL.md`: one-shot command and open-core boundary reference card
- `AGENTS.md`: compact always-on instruction set for agents without skill support
