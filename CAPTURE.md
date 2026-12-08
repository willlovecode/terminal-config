# Capture brief: bring changes from the home PC back into this repo

For an agent on my home PC (Windows, Git Bash in Windows Terminal), after I changed my
terminal setup there. It reads the machine's files, splits each into a common part (this
repo, for every machine) and a home part (private repo `workspace`, folder
`terminal-home/`), and leaves out anything that may be a secret.

Rules:

- Only read the machine's files; write only into this repo and `terminal-home/`.
- Show me the full diff of both repos and the list of notes (step 5) before you write.
  Commit or push only when I say so.
- Never print a secret, not even in the notes: name it by file and line only.

## 1. Prepare

1. `git pull` in this repo and in `~/Code/workspace`.
2. Collect the filter terms. Keep them in memory only; never write them to a file.

| Term | Where from | Note reason |
|---|---|---|
| Home folder | `%USERPROFILE%`, in every spelling: `C:\Users\<user>`, `C:/Users/<user>`, `/c/Users/<user>` (Git Bash), `C:\\Users\\<user>` (inside JSON) | home folder |
| User name | last part of the home folder, as a whole word, case-insensitive; skip if under 3 letters | user name |
| E-mail addresses | any text matching `[\w.+-]+@[\w-]+\.[\w.-]+` | e-mail address |
| Git identity | `git config --global user.name` and `user.email` | git identity |
| SSH hosts | `Host` lines in `~/.ssh/config`, each alias without `*`, `?` or `!`, as whole words; skip under 3 letters | ssh host |
| Project names | first column of every table in `~/Code/workspace/projects.md`, as whole words; skip under 3 letters (`vs` would match ordinary text). If the file is missing, say that project names were not filtered. | project name |
| Home-only rules | each regexp in `home-only.txt` (blank lines and `#` comments skipped) | marker `<regexp>` |

Text that may hold a secret: it matches this regexp (case-insensitive for the first part):

```
(passw\w*|secret|token|api[_-]?key|credential|private[_-]?key)\w*["']?\s*[:=]
|\bgh[pousr]_[A-Za-z0-9]{20,}|\bsk-[A-Za-z0-9_-]{20,}|\bxox[abp]-[A-Za-z0-9-]{10,}
```

## 2. Sources

| Machine file | Common part in this repo | Home part in `terminal-home/` | How |
|---|---|---|---|
| `~/.config/bash/lean.bashrc` | `bash/lean.bashrc` | `bash/lean.bashrc.home` | script, bash |
| `~/.config/git/git-prompt.sh` | `bash/git-prompt.sh` | `bash/git-prompt.sh.home` | script, bash |
| `~/.config/starship/bash.toml` | `starship/bash.toml` | `starship/bash.toml.home` | script, bash |
| `~/.bash_profile` | `bash/.bash_profile` | `bash/.bash_profile.home` | script, bash |
| `~/.bashrc` | `bash/.bashrc` | `bash/.bashrc.home` | script, bash |
| `~/.inputrc` | `bash/.inputrc` | `bash/.inputrc.home` | script, bash |
| PowerShell profiles: `Microsoft.PowerShell_profile.ps1` and `profile.ps1` in `<Documents>\WindowsPowerShell\` (5.1) and `<Documents>\PowerShell\` (7) | `powershell/<WindowsPowerShell or PowerShell>/<file>` | same path + `.home` | script, PowerShell |
| `~/.gitconfig` | `git/.gitconfig` | `git/.gitconfig.home` | git config |
| Windows Terminal `settings.json` (path as in `SETUP.md` step 1) | `windows-terminal.json` | `windows-terminal.home.json` | Windows Terminal |
| Font in use in Windows Terminal | `fonts.json` | none | font |
| none | `tools.json` | none | hand-written; capture leaves it alone |

`<Documents>` is where Windows says Documents is
(`[Environment]::GetFolderPath('MyDocuments')`), often under OneDrive.

Skip a machine file that does not exist. A common or home part that comes out empty is
not written; if an earlier capture wrote that file, list it and ask before deleting it.

State today: the PowerShell profile and `~/.gitconfig` have only home parts, `~/.bashrc`
holds only the PATH line for agtk (retired: leave it out), and there is no `~/.inputrc`.
So the repo has no `bash/.bashrc`, `bash/.inputrc`, `powershell/` or `git/` files. When a
capture produces a common part for a file that `SETUP.md` has no row for, propose the
row for `SETUP.md` step 3 and `SYNC.md` (usually: append the missing blocks to the
machine's own file, after a backup) and ask me.

## 3. Split rules

### Scripts (bash, PowerShell, starship TOML)

1. Cut the file into top-level blocks, in order. A block is one statement with the
   comment lines right above it. These stay whole: a function, `if ... fi`,
   `case ... esac`, a loop `do ... done`, anything in `{ }` (in PowerShell also in
   `( )`), and a command continued with `\` (bash) or `` ` `` (PowerShell). An opening
   `{` on its own line belongs to the statement above it. Blank lines are blocks of
   their own.
2. For each block:
   - matches the secret regexp: left out everywhere. Note `<file>:<line>  left out: may hold a secret`.
   - matches a filter term: goes to the home part. Note `<file>:<line>  moved to the home part (<reason>)`.
   - else: stays in the common part.
3. Keep the order. Drop blank lines left at the end of either part.

Leave out the block `SETUP.md` step 5 adds (it starts with `# terminal-config:`), so it
does not come round again.

### `~/.gitconfig`

Keep only these sections (the name before a space, quote or dot, case-insensitive):
`advice alias branch color column commit core diff difftool fetch format grep help init
interactive log merge mergetool pager pull push rebase rerere status tag`.

Every other section (`[user]`, `[credential]`, `[include]`, `[includeIf]`, `[safe]`,
unknown ones) is left out. Note `git/.gitconfig:<line>  left out: machine-specific (section [<name>])`.

Inside a kept section, line by line (blank lines dropped):

- matches the secret regexp: left out, noted as above.
- matches a filter term, or its key is `sshCommand`, `hooksPath` or `askpass` (they
  name a file or program on this machine): to the home part, under the same section
  header.
- else: to the common part, under the section header.

### Windows Terminal `settings.json`

The file may have `//` comments and trailing commas. Build `windows-terminal.json` in
this format (the same keys `SETUP.md` step 4 reads):

| Key | Value |
|---|---|
| `default_profile_name` | the `name` of the profile in `profiles.list` whose `guid` (case-insensitive) or `name` equals `defaultProfile` |
| `font` | `profiles.defaults.font.face`; if empty, the default profile's `font.face` (or older `fontFace`) |
| `defaults` | `profiles.defaults` without `elevate` |
| `schemes`, `themes` | the top-level lists, whole |
| `actions`, `keybindings` | the top-level lists, entry by entry |
| `globals` | every other top-level key, each as is |

Never in the common part, noted as `left out: machine-specific (<key>)` when present:
`$schema`, `$help`, `profiles.list` and every guid, `defaultProfile` (stored as the name
above), `startupActions`, `newTabMenu`, `initialPosition`. They name this machine's
folders, profiles or screen.

Home part, `windows-terminal.home.json`:

- `defaults`: keys taken out of `profiles.defaults`. Now only `elevate`: it runs every
  tab, and every agent started in one, as admin; a work machine must not get it.
- `moved`: values with personal text, as lists by where they came from
  (`"profiles.defaults"`, `"schemes"`, `"themes"`, `"actions"`, `"keybindings"`, or the
  global key). `defaults`, `schemes`, `themes` and each global move whole; `actions`
  and `keybindings` move entry by entry.

A value that matches the secret regexp is left out of both parts and noted by where
only. Write `windows-terminal.home.json` only when it has `defaults` or `moved`.

Write JSON with two-space indent and keys in the order above.

### Font

Write `fonts.json` as `[{"name": "<font>", "source": "<url>"}]` with the `font` found
above. The source, by a part of the name:

| Name contains | Source |
|---|---|
| `MesloLGS NF` | `https://github.com/romkatv/powerlevel10k-media` |
| `Nerd Font` | `https://github.com/ryanoasis/nerd-fonts` |
| `Cascadia` | `https://github.com/microsoft/cascadia-code` |

Else ask me for the source. No font files go into the repo.

## 4. Never in this repo

- Secrets of any kind: passwords, tokens, API keys, private keys, credential helpers.
- Anything that matches a filter term from step 1.
- Machine paths with my user name, guids of profiles, screen positions.
- `elevate`, the PowerShell `sudo` function, and whatever else `home-only.txt` lists.
- Lines that only load a retired tool (agtk's `~/.agtk/...` lines).

## 5. Check, show, report

1. Search both changed folders for every filter term and the secret regexp. This repo
   must have no hit; `terminal-home/` may have filter terms but no secret.
2. Check the files still work: `bash -n` on every bash file, and the JSON files parse.
3. Show me `git diff` of this repo and of `workspace` (only `terminal-home/`), and the
   notes from the split, one per line:

   ```
   bash/lean.bashrc:12          moved to the home part (marker \bfunction\s+sudo\b)
   git/.gitconfig:3             left out: machine-specific (section [user])
   windows-terminal.json        left out: may hold a secret (actions)
   ```

4. If a new kind of file or setting showed up, say what `SETUP.md` and `SYNC.md` need.

Then wait. I review, commit and push.
