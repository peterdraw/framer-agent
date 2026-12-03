# Peterdraw plugins for Codex

Contains two plugins:
- **framer-agent-template**: converts an existing Framer template into a Framer Agent Template.
- **figma-to-framer-template**: two skills. `figma-to-framer-template` builds an agent-ready Framer template from a Figma design, then continues with framer-agent-template. `figma-to-framer-component` builds a standalone interactive Framer component from a Figma frame and its annotations. Both need the Figma MCP as well as the Framer MCP.

## Requirement

The official Framer MCP server must be connected in Codex (the tools `open_project`, `exec`, `read_docs`).

## Install

### Codex in the ChatGPT desktop app
1. Unzip this folder somewhere permanent, for example `~/peterdraw-plugins`.
2. Copy `.agents/plugins/marketplace.json` to `~/.agents/plugins/marketplace.json` (personal), and copy `plugins/framer-agent-template` to `~/plugins/framer-agent-template` so the path `./plugins/framer-agent-template` resolves from your home folder. Alternatively open this folder as a project, so the repo marketplace in `.agents/plugins/` is picked up.
3. Restart the app.
4. Open the Plugins Directory, choose "Peterdraw Studio", install Framer Agent Template.

### Codex CLI
```
codex plugin marketplace add ~/peterdraw-plugins
codex plugin marketplace list
```
Then enable it in `~/.codex/config.toml` (or a project's `.codex/config.toml`):
```toml
[plugins."framer-agent-template@peterdraw"]
enabled = true
```

### Quick option (skill only, no plugin)
Copy `plugins/framer-agent-template/skills/framer-agent-template` to `~/.agents/skills/framer-agent-template`, then restart Codex.

## Use
> $figma-to-framer-template Build a Framer template from this Figma design: <figma link>. Framer project: <framer project link>

> $figma-to-framer-component Build this component in Framer, the animation notes are in the Figma frame: <figma link>. Framer project: <framer project link>

In Codex, type `$framer-agent-template` (or just describe the task) and paste the Framer project link:

> $framer-agent-template Convert this template into an Agent Template: <framer project link>

## Update
Edit `skills/framer-agent-template/SKILL.md`, bump `version` in both `plugin.json` files, then run `codex plugin marketplace upgrade` (CLI) or restart the app.
