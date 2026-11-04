# Dotfiles

Config is symlinked from this repo into `$HOME`, so edits are live immediately
and reconciliation is `git status` / `git diff`.

## Install

```sh
./install.sh             # link config into $HOME
./install.sh --dry-run   # preview
```

- `--adopt` converts existing real config, snapshotting it to
  `~/.dotfiles-backups/` first.
- `--force` lets the repo win when tracked files differ.
- `./bootstrap.sh` also installs CLI tooling and pi packages.

Managed paths: `.config/{fish,nvim,ghostty,lazygit,flashspace}`, `.pi/agent`,
`.gitignore_global`, `.tmux.conf`. `~/.gitconfig` is intentionally not linked.
