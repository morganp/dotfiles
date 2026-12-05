# ~/.claude Configuration

## Directory Structure

```
~/.claude/
├── CLAUDE.md               # Global instructions (stowed from config/claude)
├── statusline.sh           # Status line script (stowed)
├── settings.json           # Linked by run_stow: settings.json on macOS, settings.linux.json elsewhere
├── settings-qwen*.json     # Linked by run_stow; used by the claude-qwen aliases
├── skills/                 # Symlink to config/shared/skillbook
├── hooks/                  # Hook scripts installed by plugins; not tracked here
├── settings.local.json     # Local overrides (not synced)
└── plugins/ projects/ ...  # Runtime state written by Claude Code
```

`config/claude` also holds `settings-dspark.json`, `settings-ornith.json` and
`settings-ornith-dspark.json`, settings for local-model aliases. `run_stow`
does not link those.

## Skills

Skills are not kept here. `~/.claude/skills` and `~/.codex/skills` both point at
the shared skillbook submodule, `config/shared/skillbook`. Add or change skills
there; see the repository `CLAUDE.md` for the rules.

## Plugins (settings.json)

Enabled under `enabledPlugins`. The LSP plugins need a language server
installed separately:

| Plugin | Needs |
|--------|-------|
| `clangd-lsp` | `brew install llvm` |
| `swift-lsp` | Xcode or the Swift toolchain |
| `pyright-lsp` | `npm install -g pyright` |
| `skill-creator` | Nothing |
| `frontend-design` | Nothing |
| `caveman` | Nothing; from the `JuliusBrussee/caveman` marketplace |

## Status Line (statusline.sh)

Custom two-line status bar displayed at the bottom of each session showing:
- Model name, current project directory, git branch
- Context window usage (%), 5-hour token usage (%), 7-day token usage (%), session cost, elapsed time

Usage bars are colour-coded: green < 70%, yellow 70-90%, red >= 90%.
Token usage is fetched from the Anthropic API and cached for 5 minutes in `${XDG_CACHE_HOME:-~/.cache}/claude-usage-cache.json`.
