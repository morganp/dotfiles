# Dotfiles Repo Instructions

## Layout

- All config lives under `config/`; `config/run_stow` (bash, idempotent) links it into place.
- `XDG_CONFIG_HOME` is `config/`, so tools write runtime state there. Ignore it in `.gitignore`; track hand-written settings only.
- App development does not belong here. Herdr mods and the fork live in `~/code/apps/herdr-app`; this repo keeps Herdr config only.
- The `model` line in `config/claude/settings.json` changes often and is hidden from git by a clean filter (`.gitattributes`, set up by `run_stow`). Do not commit or report it. If `git status` still lists the file with an empty diff, run `git refresh-filtered`.
- Secrets stay out of the repo: `~/.env`, `~/.config/codex/env`, `config.local.toml`.

## Skills

- `config/shared/skillbook` is a submodule tracking `main`, shared by Claude and Codex.
- `run_stow` updates it and links it to `~/.claude/skills` and `~/.codex/skills`. Never create separate copies.
- Shared skills go in the skillbook, not in a tool-specific directory.
- Local-only skills: `arm-*` or `morgan-*` inside the skillbook (ignored there).
- `.system` in the skillbook holds Codex system skills. Tool-generated changes there are submodule changes; do not discard or copy them out.
- Commit in the skillbook first, then the submodule pointer here.
- Layout changes: update `README.md`, `config/claude/README.md` and this file.

## Stow

- Keep `run_stow` idempotent.
- Preserve existing local or tool-managed files unless asked to replace them; back up before linking over a non-symlink.

## Codex

- After editing `config/codex/config.toml` or `config.local.toml`, run `config/codex/install_config.sh`, then restart Codex if needed.
- The script refuses to overwrite unmanaged edits. Do not force it without checking what `~/.codex/config.toml` is.
