# ML4W with Tweaks

This repo is a fork of [ML4W OS](https://github.com/mylinuxforwork/dotfiles), the Hyprland dotfiles, with custom settings on top. It's used on three Linux machines: the home desktop, the home laptop, and the work laptop.

## Repos

| Repo | Path | Role |
|---|---|---|
| [mylinuxforwork/dotfiles](https://github.com/mylinuxforwork/dotfiles) | | The original ML4W, git remote `upstream` |
| [splinter89/ml4w](https://github.com/splinter89/ml4w) | `~/.local/share/ml4w` | This fork, git remote `origin` |
| [splinter89/dotfiles](https://github.com/splinter89/dotfiles) | `~/.local/share/chezmoi` | The chezmoi repo |

The `main` branch is based on a stable ML4W tag, with the custom settings committed on top. To upgrade to a new version, follow [UPGRADE.md](UPGRADE.md).

> [!WARNING]
> Don't click "Sync fork" on GitHub, because it would add unreleased ML4W changes to `main`.

## Boundary

ML4W and chezmoi never manage the same path. The tables of [BOUNDARY.md](https://github.com/splinter89/dotfiles/blob/main/docs/BOUNDARY.md) list what ML4W owns, and chezmoi sets up everything else. BOUNDARY.md also explains how ML4W writes its files. A setting for a path in those tables belongs in this repo. A file that neither side covers can go into either repo.

## How it works

1. The ML4W installer copies `dotfiles/` into `~/.mydotfiles/com.ml4w.dotfiles.stable/` (the live folder). Then it creates symlinks to the live folder in `~/` and `~/.config/`.
2. `ml4w-apply` copies `dotfiles/` from this repo into the live folder with `rsync`, and overwrites the files there. The symlinks stay the same.

To manage the custom settings, you may run these fish commands from any folder:

- `ml4w-cd` goes to this repo, `~/.local/share/ml4w`
- `ml4w-edit <file>` opens this repo's copy of a file in `EDITOR`
   - For example, `ml4w-edit ~/.config/kitty/kitty.conf` opens `~/.local/share/ml4w/dotfiles/.config/kitty/kitty.conf`
- `ml4w-diff` lists the files that differ between this repo and the live folder, it changes nothing
- `ml4w-apply` overwrites those live files with the files from this repo
   - It adds and updates files, but never removes them: to remove a file, delete it both in this repo and in the live folder
   - It doesn't install packages or create symlinks for new entries
   - You may need to log out and log in again for the changes to take effect

## First install

1. Follow the [dotfiles README](https://github.com/splinter89/dotfiles#fresh-linux-machine) to set up the machine and install ML4W.
2. Clone this repo into `~/.local/share/ml4w`, add the `upstream` remote, and fetch its tags.
3. Check that these three ML4W versions are the same:
   - The version that the installer installed, which is always the latest stable one
   - The version that `main` of this repo is based on
   - The version at the top of [BOUNDARY.md](https://github.com/splinter89/dotfiles/blob/main/docs/BOUNDARY.md) in the chezmoi repo

   ```bash
   grep Version ~/.config/ml4w/version.json dotfiles/.config/ml4w/version.json
   grep 'Generated for' ~/.local/share/chezmoi/docs/BOUNDARY.md
   ```
   If this repo or BOUNDARY.md is behind, do steps 1, 3, and 4 of [UPGRADE.md](UPGRADE.md) first.
4. Copy the `ml4w-*` fish functions into the live folder, then restart the shell:
   ```bash
   mkdir -p ~/.config/fish/functions
   cp ~/.local/share/ml4w/dotfiles/.config/fish/functions/ml4w-*.fish ~/.config/fish/functions/
   ```
5. Apply the settings.

## Applying the settings

1. Run `ml4w-diff` to see which live files need to be added or edited.
2. The live files can also change outside this repo: the ML4W Settings app and other apps save their settings there, and you may edit a live file directly. To keep such a change, copy it into `dotfiles/`.
3. Once you are happy with the pending changes, run `ml4w-apply`.

## Changing settings

- **To change something that ML4W ships**, edit that file in `dotfiles/`. You may use `ml4w-edit` for that. ML4W upgrades change the same files, so a merge can have conflicts there.
- **To add something new**, create a new file in `dotfiles/`. A merge conflicts there only if ML4W later adds a file with the same name, or moves the parent folder.

To list all custom changes on top of ML4W:

```bash
git diff --stat "$(git describe --tags --abbrev=0)" -- dotfiles
```

## Troubleshooting

### No picture on any display

The config turns on only the external displays. To turn all displays on:

1. Switch to a TTY with `Ctrl+Alt+F3`, and log in.
2. In `~/.config/hypr/conf/monitors/default.lua`, uncomment the "all displays on" fallback next to the display settings.

This changes only the live file, so the next `ml4w-apply` restores the normal display settings.

## License

This is a modified version of ML4W OS by Stephan Raabe, changed since December 2026. The commit history lists each change with its date. Like the original, it's released under the [GNU GPL v3](LICENSE).
