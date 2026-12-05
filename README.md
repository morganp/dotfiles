dotfiles (Unix prefs)
=====================

MacOS/*nix config files in a central location.


ZSH
---

Portable Zsh setup lives in `config/shell/dot-zprofile`. Keep machine-local or
internal configuration in `~/.zprofile`, and source the tracked configuration
first:

    source "$HOME/dotfiles/config/shell/dot-zprofile"

The local file is intentionally not linked by `run_stow`; on this machine it
also contains the internal Codex updater and architecture-specific Codex path.
API keys remain in `~/.config/codex/env` and are never stored in this repository.

`~/.zshrc` delegates interactive non-login shells to the same configuration
without loading login shells twice, and sets the prompt:

    if [[ ! -o login ]]; then
      source "$HOME/.zprofile"
    fi

    source "$HOME/dotfiles/config/shell/dot-zprompt"

The prompt has to be initialised from `~/.zshrc`, not `~/.zprofile`. Zsh reads
`~/.zprofile`, then `/etc/zshrc`, then `~/.zshrc`, and the macOS `/etc/zshrc`
sets `PS1="%n@%m %1~ %# "`. A prompt configured in `~/.zprofile` is silently
discarded in every login shell, which is what a new terminal window opens.

Oh My Zsh was removed in favour of plain Zsh. Everything it provided that was
actually in use is now set explicitly: `compinit` and the completion styles,
the history settings (shared history, timestamps, file and sizes), the
word-motion and `edit-command-line` key bindings, and the window title
hooks, all in `config/shell/dot-zshrc` and `config/shell/dot-zhistory`. Its
`git` plugin aliases were already shadowed by the git aliases in
`config/shell/dot-profile`.
Two of its conveniences were kept: the `url-quote-magic` widget, in
`dot-zshrc`, and a `mkcd` function replacing its `take`, in `dot-profile` so
that Bash gets it too. Nothing outside this repository needs installing for the
shell; `~/.oh-my-zsh` can be deleted. Measured on macOS, login shell startup
went from about 140ms to about 90ms.

`config/shell/dot-zhistory` holds `HISTFILE`, `HISTSIZE`, and `SAVEHIST`. It is
sourced from `dot-zprompt`, so that it is read from `~/.zshrc`, for the same
ordering reason as the prompt: the macOS `/etc/zshrc` resets all three (to
`SAVEHIST=1000`) after `~/.zprofile`. The history *options* are not reset and
stay in `dot-zshrc`.

The Starship prompt, `zsh-autosuggestions`, and `zsh-syntax-highlighting` are
installed through the Brewfile below. Starship is configured in `config/starship/starship.toml`, which
`run_stow` links to `~/.config/starship.toml`; it keeps the minimal prompt order
(user, dir, git, line break, char) that the setup used previously. The right
left prompt opens with the OS and its major.minor version and the hostname, so
a shell on a remote RHEL box is distinguishable at a glance. Starship's own `os`
module reports a name but no version, so `dot-zprompt` builds the label once per
shell and exports it as `DOTFILES_OS` for the `env_var` module to read. It
parses `/etc/os-release` on Linux and `SystemVersion.plist` on macOS with zsh
builtins, costing about 1.4ms; `sw_vers` would cost 13ms per call, and a
starship `custom` module would pay that on every redraw. The right
prompt carries transient detail about the command that just ran: exit status,
backgrounded job count, duration once it exceeds 500ms, and the clock.
`dot-zprompt` sets `TRANSIENT_RPROMPT` so that detail is erased from earlier
lines, leaving scrollback with only commands and their output. The prompt is
initialised by `config/shell/dot-zprompt`, sourced from `~/.zshrc`.
The Brewfile also installs Victor Mono Nerd Font for the prompt glyphs.

Startup cost is kept down by not launching tools at every shell start. The
output of `brew shellenv` and `starship init` is cached under
`~/.cache/dotfiles/` and rebuilt when the tool's binary changes; remove that
directory to force a rebuild. `~/.zcompdump` is compiled and fully rechecked
once a day. Measured on macOS on 2026-12-05, a login interactive Zsh went from
about 150ms to about 80ms, and Bash with `dot-bashrc` from about 120ms to
about 45ms.

Layout
------

Everything lives under `config/`, one directory per tool. Submodules shared
between tools live under `config/shared/`.

`config/shell/dot-profile` points `XDG_CONFIG_HOME`, `XDG_DATA_HOME` and
`XDG_STATE_HOME` at `config/`, `data/` and `state/` in this repository. Tools
that honour XDG (tmux, Herdr, gh) read their config straight from here and also
write runtime state here, so `.gitignore` keeps only the hand-written files.

Secrets are never stored here. They stay in `~/.env`, `~/.config/codex/env`
and `config/codex/config.local.toml` (ignored).

Install
-------

Install Homebrew:

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Install the packages (includes Stow):

    brew bundle install --file=~/dotfiles/config/brew/Brewfile

Link the config:

    ~/dotfiles/config/run_stow

`run_stow` is idempotent. It:

- stows `input`, `screen` and `ctags` into `~` (`dot-x` becomes `.x`)
- stows `git`, `ghostty` and `karabiner` into `~/.config/<name>`, and
  `starship` into `~/.config`
- runs `config/tmux/install_plugins`
- updates the skillbook submodule and links it to `~/.claude/skills` and
  `~/.codex/skills`
- runs `config/codex/install_config.sh`
- stows `claude` into `~/.claude` and links `settings.json` (macOS or Linux
  variant)

Not linked by `run_stow`: the shell files (sourced from hand-written
`~/.zprofile` and `~/.zshrc`, see above), `vim` (sourced from `~/.vimrc`),
and `tmux` and `herdr` (read through XDG).

Vim
---

`~/.vimrc` sources the tracked config:

    so ~/dotfiles/config/vim/dot-vimrc_clean

Tmux
----

Tmux reads `$XDG_CONFIG_HOME/tmux/tmux.conf`. Plugins are installed by
`config/tmux/install_plugins`, which `run_stow` also runs.

AI tools
--------

Skills for Claude and Codex are one submodule, `config/shared/skillbook`,
tracking its `main` branch.

Claude: `config/claude` holds the global `CLAUDE.md`, the status line script
and the settings variants. See `config/claude/README.md`.

Codex: `config/codex/install_config.sh` builds `~/.codex/config.toml` from
`config.toml` plus the machine-local `config.local.toml`. It refuses to
overwrite a target with unmanaged edits.

Herdr
-----

`config/herdr/config.toml` configures the Herdr TUI. `config/herdr-app` holds
the desktop app's hand-written settings, keys, layouts and themes;
`~/.config/herdr-app` is a symlink to it. The app is the browser-pane fork,
installed by the `herdr-app-browser` cask from the `morganp/tools` tap.

Mods and the fork itself are developed in `~/code/herdr-app`, not here.

Shell aliases (Bash and Zsh)
----------------------------

    ls : file list with colour
    ll : file list with permissions, human readable sizes
    la : as ll, with hidden files
    lt : one-level tree
    .. : up a directory

Inputrc: tab completion ignores case and includes hidden files.

Structure borrowed from [ericsmacedo][em-dot].

[em-dot]: https://github.com/ericsmacedo/dotfiles/tree/master
