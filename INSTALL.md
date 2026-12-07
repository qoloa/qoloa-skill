# Install

Pick your agent below. Not listed? Most agents read [`AGENTS.md`](AGENTS.md): copy it into your project root, or install [`skills/qoloa/SKILL.md`](skills/qoloa/SKILL.md) as a skill. Full adapter map: [Agent portability](docs/agent-portability.md).

This skill package has zero runtime dependencies and runs cleanly on its own. To unlock deterministic local verification (`qoloa_scan`, `qoloa_verify_rewrite`) and lossless patching (`qoloa_apply_patch`) at `$0`, also wire the MIT local stdio MCP server:

```bash
npx -y @qoloa/cli setup --client all
```

Optional: sign in and connect remote Qoloa Cloud MCP (`https://api.qoloa.ai/mcp`) for 10-language checks, store policies, and curated references:

```bash
npx -y @qoloa/cli login && npx -y @qoloa/cli setup --cloud
```

## Claude Code

Send as two separate prompts:

```
/plugin marketplace add qoloa/qoloa-skill
```
```
/plugin install qoloa@qoloa
```

Loads all 7 Qoloa skills and slash commands (`/qoloa`, `/qoloa-lint`, `/qoloa-review`, `/qoloa-audit`, `/qoloa-voice`, `/qoloa-cloud-mcp`, `/qoloa-help`). The same two commands work inside the Claude Code Desktop app.

## Codex

```bash
codex plugin marketplace add qoloa/qoloa-skill
codex plugin add qoloa@qoloa
```

Installs the 7 skills under the `qoloa` namespace (`$qoloa:qoloa`, `$qoloa:qoloa-review`, `$qoloa:qoloa-audit`, etc.). Codex also reads `AGENTS.md` automatically at the repo root (or `~/.codex/AGENTS.md` globally).

## GitHub Copilot CLI

```bash
copilot plugin marketplace add qoloa/qoloa-skill
copilot plugin install qoloa@qoloa
```

Or in an interactive Copilot CLI session:

```
/plugin marketplace add qoloa/qoloa-skill
/plugin install qoloa@qoloa
```

Copilot CLI namespaces plugin commands by plugin name: `/qoloa:qoloa-review`, `/qoloa:qoloa-audit`, and so on. For instruction-only fallback (including Copilot Chat in VS Code, JetBrains, and Visual Studio), copy [`.github/copilot-instructions.md`](.github/copilot-instructions.md) into your repository.

## Gemini CLI

```bash
gemini extensions install https://github.com/qoloa/qoloa-skill
```

Loads [`AGENTS.md`](AGENTS.md) as always-on context through [`gemini-extension.json`](gemini-extension.json), registers all 7 `/qoloa*` commands from [`commands/`](commands/), and ships [`skills/`](skills/).

## Antigravity CLI

```bash
agy plugin install https://github.com/qoloa/qoloa-skill
```

Installs all 7 skills and converts [`commands/`](commands/) into slash commands (`/qoloa-review`, `/qoloa-audit`, etc.). For always-on workspace rules, copy [`AGENTS.md`](AGENTS.md) or [`.agents/rules/qoloa.md`](.agents/rules/qoloa.md) into your project.

## Hermes Agent

```bash
hermes plugins install qoloa/qoloa-skill --enable
```

If your Hermes version requires a manual clone, place the repo in `~/.hermes/plugins/qoloa` and run `hermes plugins enable qoloa`. Hermes reads [`plugin.yaml`](plugin.yaml) to expose all 7 bundled skills and slash commands.

## OpenCode

```bash
opencode plugin add @qoloa/skill
```

Or copy [`.opencode/command/`](.opencode/command/) into your project's `.opencode/command/` folder alongside [`AGENTS.md`](AGENTS.md) to load always-on rules and all 7 `/qoloa*` slash commands.

## Kimi Code

In Kimi Code, run:

```
/plugins install https://github.com/qoloa/qoloa-skill
```

Then run `/reload` or open a new session. [`.kimi-plugin/plugin.json`](.kimi-plugin/plugin.json) puts [`AGENTS.md`](AGENTS.md) into the system prompt and exposes all 7 skills as slash commands.

## Qoder

Qoder auto-loads `AGENTS.md` from the repository root. For per-project rules, copy [`.qoder/rules/qoloa.md`](.qoder/rules/qoloa.md) into `.qoder/rules/`. To install all 7 skills as a plugin via [`.qoder-plugin/plugin.json`](.qoder-plugin/plugin.json):

```bash
qodercli plugins install https://github.com/qoloa/qoloa-skill
```

## Devin CLI

```bash
devin plugins install qoloa/qoloa-skill
```

Installs via [`.devin-plugin/plugin.json`](.devin-plugin/plugin.json); skills are available as `/qoloa:qoloa`, `/qoloa:qoloa-review`, `/qoloa:qoloa-audit`, and so on.

## Grok Build

```bash
grok plugin install qoloa/qoloa-skill --trust
```

Enable `qoloa` in `/plugins` or `~/.grok/config.toml`:

```toml
[plugins]
enabled = ["qoloa"]
```

Start a new session to use all 7 `/qoloa*` skills.

## Goose

```bash
goose plugin install https://github.com/qoloa/qoloa-skill.git
```

Imports all 7 skills as `qoloa:<skill>`. For always-on rules, copy [`AGENTS.md`](AGENTS.md) to your project root or `~/.agents/AGENTS.md`.

## Cursor

Copy [`.cursor/rules/qoloa.mdc`](.cursor/rules/qoloa.mdc) into your project's `.cursor/rules/` directory. Cursor loads it automatically on every session (`alwaysApply: true`). Pair it with `npx -y @qoloa/cli setup --client cursor` to connect the local MIT stdio MCP server.

## Windsurf

Copy [`.windsurf/rules/qoloa.md`](.windsurf/rules/qoloa.md) into your project's `.windsurf/rules/` directory.

## Cline

Copy [`.clinerules/qoloa.md`](.clinerules/qoloa.md) into your project's `.clinerules/` directory (or `~/.cline/rules/` globally). You can also add the 7 skills with `cline skill add qoloa/qoloa-skill`.

## Kiro

Copy [`.kiro/steering/qoloa.md`](.kiro/steering/qoloa.md) into your project's `.kiro/steering/` directory (or `~/.kiro/steering/` globally).

## Zed

Copy [`AGENTS.md`](AGENTS.md) to the worktree root. Zed auto-includes `AGENTS.md` as a default rule file for the Agent Panel.

## Skills CLI

The [skills CLI](https://skills.sh) installs all 7 Qoloa skills across supported agents:

```bash
npx skills add qoloa/qoloa-skill
```

Use `--agent <name>` to target a specific host, `--skill '*'` to install all 7 without prompts, and `--global` for user-wide setup. Add [`AGENTS.md`](AGENTS.md) to your project for always-on rule guidance.

## Uninstall

| Host | Command |
|------|---------|
| Claude Code | `/plugin remove qoloa` |
| Codex | `codex plugin remove qoloa` |
| GitHub Copilot CLI | `copilot plugin remove qoloa` |
| Gemini CLI | `gemini extensions uninstall qoloa` |
| Antigravity CLI | `agy plugin remove qoloa` |
| Hermes Agent | `hermes plugins remove qoloa` |
| OpenCode | `opencode plugin remove @qoloa/skill` |
| Kimi Code | `/plugins` in Kimi Code, then remove `qoloa` |
| Qoder | `qodercli plugins uninstall qoloa` and delete `.qoder/rules/qoloa.md` |
| Devin CLI | `devin plugins remove qoloa` |
| Grok Build | `grok plugin uninstall qoloa` |
| Goose | `goose plugin uninstall qoloa` |
| Skills CLI | `npx skills remove qoloa qoloa-lint qoloa-review qoloa-audit qoloa-voice qoloa-cloud-mcp qoloa-help` |
| Cursor / Windsurf / Cline / Kiro / Zed | Delete the copied rule file or `AGENTS.md` |
