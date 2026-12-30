# Upgrading ML4W

Run the commands from the root of this repo. Use one bash session for all steps, because later steps use the variables from [step 3](#3-merge-the-new-version).

## 1. Refresh the boundary

Follow [Refreshing the boundary](https://github.com/splinter89/dotfiles/blob/main/docs/BOUNDARY.md#refreshing-the-boundary) in the dotfiles repo. Write down the `.tag` that step 2 there prints. This is the version that the ML4W installer installs. Then apply the result with chezmoi.

## 2. Save the live changes

List the changes in the live folder with `ml4w-diff`. If you want to keep a change, copy it into `dotfiles/` and commit it.

## 3. Merge the new version

1. Set the variables, and read what changed:
   ```bash
   OLD=$(git describe --tags --abbrev=0)
   # The .tag from "Refresh the boundary"
   NEW=2.17.1

   git fetch upstream --tags
   git log --oneline "$OLD..$NEW"
   git diff "$OLD" "$NEW" -- CHANGELOG.md setup
   ```
2. Merge the `$NEW` tag into `main`. Don't merge `upstream/main`, because it also contains unreleased changes. If there are conflicts:
   - `README.md`: keep the version from this repo. ML4W often changes this file, so expect a conflict in most upgrades.
   - Files in `dotfiles/`: keep the new ML4W lines, and apply the custom change to them again.

## 4. Check the result

1. Review the custom changes on top of the new version. The diff must contain nothing else.
   ```bash
   git diff "$NEW" -- dotfiles
   ```
2. Find new files that ML4W generates at runtime inside its own folders. If git tracks such a file, add it to [rsync_exclude.txt](rsync_exclude.txt). [Refresh the boundary](#1-refresh-the-boundary) covers the paths outside these folders.
   ```bash
   git diff "$OLD" "$NEW" -- dotfiles/.config/matugen/config.toml
   ```

## 5. Run the ML4W installer

> [!WARNING]
> Do not run `bash <(curl -s https://ml4w.com/os/stable)` suggested by the ML4W docs without a review.

This repo has a reviewed copy of that script, `ml4w_stable.sh`:

1. Download the current script over the copy in this repo, and review what changed:
   ```bash
   curl -fsSL https://ml4w.com/os/stable -o ml4w_stable.sh
   git diff -- ml4w_stable.sh
   ```
   The script downloads the ML4W installer. `TAG` in the script is the installer version. The installer downloads more scripts, which you checked in [Refresh the boundary](#1-refresh-the-boundary).
2. If the changes are safe, commit them and run the copy:
   ```bash
   bash ml4w_stable.sh
   ```

The installer backs up the live folder to `~/.mydotfiles/backups/`, then updates the files, packages, helper apps, and symlinks. When it asks what to restore, keep everything selected.

Check that the installer installed the `$NEW` version:

```bash
grep Version ~/.config/ml4w/version.json
```

## 6. Apply the custom settings

1. Run `ml4w-diff`, then `ml4w-apply`. Log out and log in again if needed.
2. List the files that ML4W removed in this version. The installer and `ml4w-apply` don't delete these files. Delete the ones that are still in the live folder.
   ```bash
   git diff --no-renames --diff-filter=D --name-only "$OLD" "$NEW" -- dotfiles
   ```

## 7. Check and push

1. Do a quick smoke test after the login:
   - `hyprctl configerrors` prints nothing, so Hyprland loaded its whole config
   - The status bar is on the screen, so quickshell loaded its config
   - kitty opens with a fish prompt and no error messages
2. If the merge had conflicts in `dotfiles/`, test the custom settings in those files. For example, press the shortcut that you had to merge.
3. Push `main`.

## Rolling back

1. Check out the last commit before the merge.
2. Run `ml4w-apply`. Log out and log in again if needed.
3. If ML4W itself is still broken, restore the live folder from the backup that the installer made. This command lists the backups:
   ```bash
   ls ~/.mydotfiles/backups/profile-updates/com.ml4w.dotfiles.stable/
   ```

The installer doesn't downgrade packages.
