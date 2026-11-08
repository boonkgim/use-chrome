# use-chrome

Work in your **existing signed-in Chrome profile** using the harness's native
browser or computer-use tools when available. The skill falls back to the
[Playwright Agent CLI](https://playwright.dev/agent-cli/introduction) and
[Playwright Extension](https://github.com/microsoft/playwright/blob/main/packages/extension/README.md)
when native tools are unavailable or lack a required capability.

## Compatibility

Load `SKILL.md` in a harness with native browser/computer tools or local shell
access for the CLI fallback. Native APIs and permissions come from the harness's
own documentation. CLI-specific installation, tokens and cleanup are needed only
for that fallback. The bundled `scripts/setup_opencode.py` is a legacy OpenCode
MCP setup helper; it is not required for native tools or the CLI workflow.

## Install

Clone this repository into the skill directory used by your harness. For example:

```bash
# OpenCode
git clone https://github.com/boonkgim/use-chrome.git ~/.config/opencode/skills/use-chrome

# Claude Code
git clone https://github.com/boonkgim/use-chrome.git ~/.claude/skills/use-chrome

# Codex
git clone https://github.com/boonkgim/use-chrome.git ~/.agents/skills/use-chrome
```

Use the path for **one** harness, or clone once and link it into the others. Reload the skill in your harness after installing or updating it.

## First use

Ask your agent to use `use-chrome` to open a page in your signed-in Chrome profile. It will:

1. Discover and use the harness's native browser/computer tools when available.
2. Reuse the relevant signed-in browser and tab, following that tool's documentation.
3. Use the CLI fallback only when required, setting up its extension connection if needed.
4. Verify the requested result in the actual page; a connected tool alone is not proof of success.

For unattended work, the extension supports a profile-specific connection token. Enter it locally and keep it out of chat and Git. A fresh process must open the target page without a click before scheduling the task. The token does not give access to every Chrome tab.

The full agent instructions and troubleshooting boundaries are in [SKILL.md](SKILL.md). The OpenCode helper checks or updates only its Playwright MCP entry and makes a private backup before changing an existing config.

## License

MIT. See [LICENSE](LICENSE).
