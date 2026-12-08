# Sync brief: update a machine after `git pull`

For a machine that was set up with `SETUP.md`. The rules of `SETUP.md` apply here too:
plan first and wait for my OK, back up every file before changing it
(`<name>.before-terminal-setup`, or with `-<YYYYMMDD-HHMM>` when that exists), nothing
as admin, no security changes, UTF-8 without BOM and LF line endings.

## 1. See what changed in the repo

Read `~/.config/terminal-config/installed.md` (written by `SETUP.md` step 9): the
commit of the last setup or sync, the tools I declined, the files installed. If it is
missing, follow `SETUP.md` instead.

In a clone, pull the repo (`git pull --ff-only`), then list what changed since that
commit:

```
git log --oneline <commit>..HEAD
git diff --stat <commit>..HEAD
git diff <commit>..HEAD -- <file>
```

If the record has no commit (copied folder, raw files) or git does not know it, compare
every file below with the repo and treat each difference as "neither" in step 2. Even
with a commit, compare every file below: a file may have been changed on this machine.

If the repo has a new file that `SETUP.md` has no row for, stop and ask me.

## 2. Copied files

For each file of `SETUP.md` step 3 (Windows) or step 5 (Linux, macOS), compare the repo
file with the installed copy:

| Installed copy equals | Do |
|---|---|
| the repo file | nothing |
| the recorded version (`git show <commit>:<file>`) | back up, then copy the repo file over it |
| neither | the copy was edited on this machine: show me both diffs and ask |
| missing | copy it, as `SETUP.md` says |

Compare text with line endings normalised; a CRLF-only difference counts as a change
to make (back to LF).

`~/.bash_profile` and the Linux/macOS block in `~/.bashrc` / `~/.zshrc` are merged, not
copied: check only that the line or block from `SETUP.md` is still there and equal; fix
it if not.

After changing `git-prompt.sh`, nothing else is needed: it rebuilds the starship cache
(`~/.cache/starship/init.bash`) when the cache is older than the file.

## 3. Tools

Compare `tools.json` with the installed tools as in `SETUP.md` step 1.

- A tool that is new, or missing and not declined in the record: ask, and install it
  only after my OK, as in `SETUP.md` step 2 (work machine: only once I confirm it is
  allowed there).
- A tool the record says I declined: leave it; do not ask again.
- A tool removed from `tools.json`: do not uninstall it. Tell me it is no longer used.
- A changed `winget` id: tell me; install the new id only after my OK.

## 4. Windows Terminal

Apply only what differs. For each key of `windows-terminal.json`, compare with
`settings.json` using the rules of `SETUP.md` step 4:

- A key in `defaults` or `globals` with another value, or missing: set it.
- A scheme or theme (by `name`), an action or keybinding (by `id`) that is missing or
  differs: add or replace it.
- `default_profile_name` changed: set `defaultProfile` to that profile's guid.
- The Git Bash profile: check its `commandline` still ends in
  `--rcfile ~/.config/bash/lean.bashrc -i` and its `bash.exe` exists.

Removals: the merge never deletes. If the diff from step 1 shows a key, scheme, theme,
action or keybinding removed from `windows-terminal.json`, it is still in
`settings.json`. List each one and ask me whether to remove it; remove only what I
confirm.

If nothing differs, do not write the file.

## 5. Font

If `fonts.json` changed, tell me the new font and its link, as in `SETUP.md` step 6.

## 6. Verify, record and report

Run `SETUP.md` step 7 for the parts that changed. Update `installed.md`: the new commit
(`git rev-parse --short HEAD`) and date, and add the files changed, tools installed or
declined, and backups made in this sync. Report each file and setting changed, each
backup made, what failed, and what I must do by hand.
