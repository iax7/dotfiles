# AGENTS.md

This is a **chezmoi dotfiles repository** for managing personal system configuration
across macOS and Linux. It contains shell scripts (Bash/Zsh), Neovim config (Lua),
and tool configuration files (YAML/TOML/JSON/INI). Templating (`.tmpl` files) is used
for OS dispatching and for `.chezmoiignore`/`.chezmoi.yaml.tmpl`. Most cross-platform
logic is handled at runtime via bash/zsh conditionals.

## Project Structure

```
dot_local/bin/          # Maps to ~/.local/bin/, utility shell scripts
  dot_common            # Shared bash library sourced by all scripts
  executable_*          # Executable scripts (chezmoi prefix convention)
dot_config/             # Maps to ~/.config/, includes (non-exhaustive):
  git/                  # Git config (config, aliases, ignore via [include])
  nvim/                 # Neovim/LazyVim config (Lua) + stylua.toml
  zsh/                  # Zsh config (.zshrc, dot_zprofile, aliases, globalalias, os.tmpl)
  ghostty/              # Terminal emulator config
  lazygit/              # LazyGit TUI config
  mise/                 # mise tool version manager config
  oh-my-posh/           # Prompt theme (p10k.yaml; init commented in .zshrc)
  xh/                   # xh HTTP client config
  commands.yaml, pkgs.yaml  # Package/command manifests
  environment.d/        # systemd user environment variables
  atuin/, bat/, eza/, fish/, jj/, lazyrsync/, openlogi/, pgcli/, ripgrep/, sqlite3/, vivid/  # other tool configs
private_dot_ssh/        # Maps to ~/.ssh/ (chezmoi "private" = 0600 perms)
private_dot_gnupg/      # Maps to ~/.gnupg/ (chezmoi "private" = 0600 perms)
.chezmoidata/           # chezmoi template data (git.yaml: name, email, signingkey)
.chezmoiscripts/        # run_onchange_*.tmpl scripts, split into darwin/ and linux/, plus nvim/vim at root
.chezmoiignore          # OS-conditional ignores (templated)
.chezmoi.yaml.tmpl      # chezmoi config: age encryption, delta --side-by-side diff pager
.mise.toml              # mise tasks (brewfile, gpg export/import)
dot_hidden              # marker file (ignored on non-Linux via .chezmoiignore)
dot_vimrc               # Vim config (legacy)
docs/                   # macOS tips
symlink_dot_zshenv      # Symlinked to ~/.zshenv (XDG dirs, ZDOTDIR, PATH, LANG)
README.md, LICENSE, favicon.png  # repo metadata (ignored by chezmoi)
```

Chezmoi naming: `dot_` maps to `.` in target, `executable_` marks files executable,
`private_` sets 0600 perms, `symlink_` creates a symlink target, `run_onchange_` scripts
in `.chezmoiscripts/` re-run when their content changes. `.chezmoiexternal` and
`.chezmoiroot` are not used. Encrypted files use `age` (see `.chezmoi.yaml.tmpl`).

## Build / Apply / Lint Commands

There is no traditional build system. This repo is managed by **chezmoi**.

```bash
chezmoi apply                             # Apply dotfiles to home directory
chezmoi diff                              # Preview pending changes
chezmoi edit <target-path>                # Edit source file (applies on save)
shellcheck dot_local/bin/executable_*               # Lint all scripts
shellcheck dot_local/bin/dot_common                 # Lint common library
shellcheck dot_local/bin/executable_update          # Lint a single script
shfmt -w dot_local/bin/executable_* dot_local/bin/dot_common  # Format shell scripts
stylua dot_config/nvim/                   # Format Lua files
```

There are no tests, CI/CD, or pre-commit hooks. Linting and formatting are manual.

## Code Style Guidelines

### Shell Scripts (Bash)

#### File Structure

Every bash script must follow this exact order:
1. Shebang: `#!/usr/bin/env bash`
2. Header block with `=` borders containing script name, description, usage
3. Strict mode: `set -euo pipefail`
4. Source common library: `source "$(dirname "$0")/.common" || exit 1`
5. Constants/globals, then script-local helper functions, then main logic

```bash
#!/usr/bin/env bash
# =============================================================================
# script-name: Short description
# =============================================================================
# Description: Detailed explanation
# Usage: script-name [options]
# =============================================================================
set -euo pipefail
source "$(dirname "$0")/.common" || exit 1
```

When a script intentionally needs lenient error handling (e.g., must continue
past individual failures), comment out the line as `# set -euo pipefail` to signal
the omission was deliberate.

#### Naming Conventions

| Element          | Convention                        | Examples                              |
|------------------|-----------------------------------|---------------------------------------|
| File names       | lowercase, hyphen-separated       | `git-up`, `rm-ansi`, `update`         |
| Functions        | `snake_case`, grouped by prefix   | `msg_ok`, `err_exit`, `upgrade_brew`  |
| Constants        | `SCREAMING_SNAKE_CASE`            | `DRY_RUN`, `CACHE_FILE`, `DISTRO`    |
| Local variables  | `local lowercase_snake_case`      | `local msg`, `local fill_len`         |
| Color constants  | 3-letter uppercase abbreviations  | `BLK`, `RED`, `GRE`, `YEL`, `RST`    |

Function prefix groups: `msg_*` (output), `err_*` (errors), `upgrade_*` (updaters),
`is_*`/`in_*` (boolean checks), `only_*` (guard clauses that exit on failure).

#### Error Handling

Use the layered error handling system from `dot_common`:

```bash
require_cmd "fzf"                                    # exit if command missing
only_git 2 1                                         # exit if not in git repo
[[ ! -d "$DIRECTORY" ]] && err_exit "Not found"      # single-line guard
err_exit "File not found"                             # exit with code 1
err_return "Skipping item"                            # return from function
err_do "Bad input" exit 2                             # exit with custom code
cmd_exist brew && upgrade_brew                        # soft feature detection
source "$(dirname "$0")/.common" || exit 1            # hard fail on source
```

#### Common Patterns

- **Argument parsing**: `while [[ $# -gt 0 ]]; do case "$1" in ... esac; done`
- **Booleans**: String values (`DRY_RUN=false`), used as `$DRY_RUN && ...`
- **OS dispatch**: `case $OSTYPE in darwin*) ... ;; linux*) ... ;; esac`
- **Trap for cleanup**: `trap 'cd - >/dev/null' EXIT`
- **Safe arrays**: `mapfile -t arr < <(command)`
- **Script-local helpers**: Short wrappers defined after sourcing `.common`

#### Formatting

- **Indentation**: 2 spaces (never tabs); **Line width**: 120 characters max
- **Quoting**: Always double-quote variable expansions (`"$var"`, `"${arr[@]}"`)
- **Parameter expansion**: Use defaults via `${var:-default}`
- **File headers**: `# ===...===` borders; **Section dividers**: `######################################`
- **Function docs**: `# Description`, `# Usage:`, `# Parameters:` block above function
- **Inline comments**: End of line, aligned when in a group

### Lua (Neovim Config)

- Follows **LazyVim** conventions: `init.lua` -> `config/lazy.lua` -> `config/*.lua` -> `plugins/*.lua`
- **Indentation**: 2 spaces; **Line width**: 120 chars (configured in `stylua.toml`)
- **Formatter**: StyLua (`indent_type = "Spaces"`, `indent_width = 2`, `column_width = 120`)
- Use `---@param`, `---@class`, `---@type` LuaDoc annotations for type hints
- Plugin specs return tables from `plugins/*.lua` files
- Use `-- stylua: ignore` pragma to suppress formatting on specific lines

### Zsh Configuration

- **Loading order**: `dot_zshenv` (all shells) -> `dot_zprofile` (login) -> `dot_zshrc` (interactive)
- **Plugin manager**: [Zap](https://www.zapzsh.com/) (auto-installs)
- **Prompt**: Starship via the `wintermi/zsh-starship` plugin (default config; no `starship.toml`)
- Zsh redefines helpers (`cmd_exist`, `eval_if`) since `.common` is bash-only
- **Section headers**: `# ----------[ Section Name ]------------------------------------------------`
- **Alias naming**: 1-2 char mnemonics; lowercase for safe ops (`ml`, `mi`),
  uppercase for destructive/info ops (`mD`, `mO`)
- **Global aliases**: UPPERCASE mnemonics (`G`, `C`, `NE`, `NIL`, `V`)
- Tool-specific alias blocks wrapped in `if cmd_exist <tool>; then ... fi`

### Other Config Files

- **Git config**: Split into `config`, `aliases`, `ignore` (via `[include]`).
  Modeline: `# vim: set ft=gitconfig ts=2 sw=2:`. Git config uses `########` section borders;
  aliases file uses emoji section headers (`### 📝 Cambios`). GPG signing enabled.
- **YAML**: Schema reference as first line: `# yaml-language-server: $schema=<url>`
- **TOML**: Schema reference (may be commented): `#schema = "<url>"`
- **All config files**: 2-space indent

## Cross-Platform Support

Scripts must handle both macOS and Linux. Use the helpers from `dot_common`:

```bash
in_linux && ...    # true on Linux
in_mac && ...      # true on macOS
only_linux         # exits if not Linux
only_mac           # exits if not macOS
get_distro         # returns: ubuntu, debian, fedora, arch, rhel, macos
```

## Git Conventions

- Default branch: `master`
- Commit messages: lowercase, imperative, concise
- Pull strategy: rebase (`pull.rebase = true`)
- Push: `autoSetupRemote = true`, prefer `--force-with-lease` over `--force`
- Fetch: `prune = true`
- Merge conflict style: `diff3`
- Rerere: enabled
- LazyGit branch prefix: `iax7/`
