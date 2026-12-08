# Setup brief: a new machine

For an AI agent (often GitHub Copilot CLI on a Windows work laptop). Follow the steps in
order. All paths in this repo are relative to the repo root. `~` is the user's home
folder (`%USERPROFILE%` on Windows).

## Rules

- First collect facts (step 1) and write the plan: every file you will create or change,
  every install, every setting. Then stop and wait for my OK.
- Before changing an existing file, copy it next to itself as
  `<name>.before-terminal-setup`. If that backup already exists, keep it and use
  `<name>.before-terminal-setup-<YYYYMMDD-HHMM>` instead. Never overwrite a backup.
- Write only under my user profile. Nothing runs as admin or with `sudo` unless I say
  yes to that one command (step 2). Do not change security settings, Defender,
  AppLocker, execution policy, proxy or certificates. Do not download or run any `.exe`
  yourself; the optional tools of step 2 are the only programs added, and only after
  my OK.
- No company data goes into this repo or leaves the machine.
- Write text files as UTF-8 without BOM and with LF line endings. In Windows
  PowerShell 5.1, `Set-Content` and `Out-File` add a BOM or use the ANSI codepage: use
  your file-write tool, or
  `[IO.File]::WriteAllText($path, $text, [Text.UTF8Encoding]::new($false))`.
- If a step fails, note it and go on with the next step that does not depend on it.
- At the end, write the record and report (step 9).

## 1. Collect facts

| Fact | How to find it |
|---|---|
| OS | Windows, Linux or macOS |
| Machine | My own device, or a work/company machine. Ask me if you cannot tell. |
| Repo source | A git clone: `git -C <repo> rev-parse --short HEAD` is the commit. Else a copied folder or raw files: no commit. |
| Shell you run in | PowerShell, bash, zsh |
| Git for Windows (Windows only) | `bin\bash.exe` under `%ProgramFiles%\Git`, then `%LOCALAPPDATA%\Programs\Git`. The first that exists is `<Git folder>`. |
| Git for Windows environment | `<Git folder>\ucrt64` exists: UCRT64 (newer Git for Windows). Else `<Git folder>\mingw64`: MINGW64. The shell files read `$MSYSTEM` themselves; this only picks the icon path. |
| Windows Terminal settings | The first that exists of `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`, `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe\LocalState\settings.json`, `%LOCALAPPDATA%\Microsoft\Windows Terminal\settings.json` |
| winget | `winget --version` works |
| Tools already there | For each entry of `tools.json`: `name` is on PATH, or (Windows) `%LOCALAPPDATA%\Microsoft\WinGet\Packages\<winget>_*\<name>.exe` exists (a new install sits there before a new shell has the changed PATH) |
| Files already there | Each destination in the tables below |

Then decide:

- Windows without Git for Windows: skip steps 3 and 4 (the Git Bash part) and tell me.
  MSYS2's or WSL's bash does not work: the prompt file is loaded through Git for
  Windows' own `/etc/bash.bashrc`, and the lean start relies on its `bin\bash.exe`
  setting `MSYSTEM`, `TERM` and `PATH`.
- Windows without a Terminal settings file: Windows Terminal is missing or was never
  started. Skip step 4 and tell me to install it (or start it once), then run step 4.
- Linux or macOS: skip steps 3 and 4 and follow step 5 instead.

## 2. Tools (optional, ask first)

`tools.json` lists each tool: `name` (the program), `winget` (its winget id), `for`
(what the shell files use it for). They are optional. Without them the shell files
still work: `git-prompt.sh` sets a plain prompt (the folder, then `$` on the next
line), `lean.bashrc` skips the fzf keys (Ctrl+R stays bash's own history search), and
Tab completion works as before.

Install nothing in this step without asking:

- In the plan, list the missing tools with their `for` and ask which to install.
  Install only the ones I confirm, one at a time.
- On a work or company machine, also say that both are programs downloaded from the
  internet, that IT may not allow them there, and that Defender may block them. Install
  them only after I confirm they are allowed on this machine. Without that, skip this
  step: the setup is complete without the tools.
- If a tool installs but does not start (blocked by Defender, AppLocker or similar),
  do not try to unblock it. Tell me.

Windows, for this user only (no admin; for starship winget then takes the portable zip,
not the machine-wide MSI):

```
winget install --id <winget> -e --source winget --scope user --accept-source-agreements --accept-package-agreements --disable-interactivity
```

`--source winget` matters: the shell files look for the programs in the winget package
folder `..._Microsoft.Winget.Source_8wekyb3d8bbwe` first, before a PATH search.

Linux and macOS: use the system's package manager; the package names equal `name`.
`brew install` needs no sudo. `apt`, `dnf` and `pacman` do: show me the exact command
(`sudo apt install <name>`, `sudo dnf install <name>`, `sudo pacman -S <name>`) and run
it only after I say yes to it. On a machine where I have no sudo, or where the package
is missing (starship is not in older Debian and Ubuntu releases), do not run an install
script from the internet: tell me instead.

If winget is missing, blocked, or an install fails: report its last line and go on.

Note for the record (step 9) which tools you installed, which I declined, and which
failed.

## 3. Copy the Git Bash files (Windows)

Create folders as needed. If a destination exists and differs, back it up first.

| Repo file | Destination | How |
|---|---|---|
| `bash/lean.bashrc` | `~/.config/bash/lean.bashrc` | copy |
| `bash/git-prompt.sh` | `~/.config/git/git-prompt.sh` | copy |
| `starship/bash.toml` | `~/.config/starship/bash.toml` | copy; `git-prompt.sh` finds it at `../starship/bash.toml` from its own folder |
| `bash/.bash_profile` | `~/.bash_profile` | copy only if missing. If it exists and has no line that loads `~/.bashrc`, append the repo file's line. Else leave it. |

Do not touch `~/.bashrc`: `lean.bashrc` loads it at its end, so the machine's own
settings stay.

If the repo has a file that is not in this table, stop and ask me: CAPTURE.md adds rows
here when it adds a new kind of file.

## 4. Merge the Windows Terminal settings (Windows)

`windows-terminal.json` is not a settings.json; it is the look in its own format. Merge
it into the settings file found in step 1. Never replace the file: the machine's own
profiles and settings stay.

The settings file may contain `//` comments and trailing commas. Keep the comments where
you can (the backup has them in any case).

If `profiles` is a list instead of an object (`"profiles": [...]`), the file uses the
old format: stop step 4 and tell me to open the Terminal settings once so it updates.

| Key in `windows-terminal.json` | Rule |
|---|---|
| `defaults` | Set each key in `profiles.defaults`, key by key. A key that is an object (e.g. `font`) replaces the whole value under that key. Other keys in `profiles.defaults` stay. |
| `schemes` | Add each to the top-level `schemes` list; an entry with the same `name` is replaced. |
| `themes` | Same as `schemes`, by `name`. |
| `actions` | Add each to the top-level `actions` list; an entry with the same `id` is replaced. An entry without `id` is added unless an identical one is already there. |
| `keybindings` | Same as `actions`, in the top-level `keybindings` list, by `id`. |
| `globals` | Set each as a top-level key, replacing its value. |
| `default_profile_name` | After the Git Bash profile below: set top-level `defaultProfile` to the `guid` of the profile with this `name`. If no profile has that name, leave `defaultProfile` as it is and tell me. |
| `font` | Not merged (the font is set through `defaults.font`). Only used for the font note in step 6. |

An empty list (`"schemes": []`) adds nothing.

Git Bash profile, in `profiles.list`:

- A profile named `Git Bash` exists: change only its `commandline`. Keep the `bash.exe`
  it already starts if that is a `...\bin\bash.exe` (not `...\usr\bin\bash.exe`, which
  sets no `MSYSTEM` or `PATH`); else use `<Git folder>\bin\bash.exe`. Set
  `commandline` to `"<bash.exe>" --rcfile ~/.config/bash/lean.bashrc -i`.
- No such profile: add this one (in JSON, backslashes doubled):

  ```json
  {
    "guid": "{5b1c3d2e-7a41-4f0e-9c6d-2e8f1a7b4c10}",
    "name": "Git Bash",
    "commandline": "\"<Git folder>\\bin\\bash.exe\" --rcfile ~/.config/bash/lean.bashrc -i",
    "icon": "<Git folder>\\ucrt64\\share\\git\\git-for-windows.ico",
    "startingDirectory": "%USERPROFILE%"
  }
  ```

  Use `mingw64` instead of `ucrt64` in the icon path when that is the folder that exists
  (step 1). The guid is fixed so that a rerun finds the profile again.

Known gap: if Windows Terminal has not been started since Git for Windows was installed,
Git's own `Git Bash` profile is not in the file yet, and Terminal later shows two. Tell
me if you added the profile; I can hide the second one in Terminal's settings.

Check the result is valid JSON (comments allowed) before you save. Windows Terminal
shows an error banner on its next start if not.

## 5. Linux and macOS

Windows Terminal and the lean Git Bash files are for Windows only: `lean.bashrc` and
`git-prompt.sh` depend on Git for Windows. Do this instead, after step 2:

1. Copy `starship/bash.toml` to `~/.config/starship/bash.toml`.
2. Append this block to `~/.bashrc` (or, when my login shell is zsh, to `~/.zshrc` with
   `bash` replaced by `zsh` in both init commands), unless the marker line is already
   there:

   ```bash
   # terminal-config: starship prompt and fzf keys
   if command -v starship >/dev/null; then
     export STARSHIP_CONFIG=~/.config/starship/bash.toml
     eval "$(starship init bash)"
   fi
   command -v fzf >/dev/null && eval "$(fzf --bash 2>/dev/null)"
   ```

   fzf before 0.48 has no `--bash`. Then source the distro's key bindings file instead,
   if it exists: `/usr/share/doc/fzf/examples/key-bindings.bash` (Debian, Ubuntu),
   `/usr/share/fzf/key-bindings.bash` (Fedora, Arch), or under `$(brew --prefix)/opt/fzf/shell/`.

## 6. Font

`fonts.json` names the font (`name`) and where to get it (`source`). Do not download or
install it yourself. Tell me the link, and that Windows installs it for my user only when
I right-click each `.ttf` and choose "Install" (not "Install for all users"). On macOS:
double-click the `.ttf` and click "Install". On Linux: copy the `.ttf` files to
`~/.local/share/fonts` and run `fc-cache -f`.

Until the font is there, Windows Terminal falls back to its default font and some prompt
symbols show as boxes.

## 7. Verify

Windows:

1. Syntax: `"<Git folder>\bin\bash.exe" -n ~/.config/bash/lean.bashrc` and the same for
   `~/.config/git/git-prompt.sh`; no output means fine.
2. Start time: `"<Git folder>\bin\bash.exe" --rcfile ~/.config/bash/lean.bashrc -i -c exit`
   should finish in well under a second (the first run builds the caches and is slower).
   "no job control in this shell" is expected when run from another program.
3. Ask me to open a new Windows Terminal tab and confirm: Git Bash opens by default, the
   prompt shows the folder (with starship also the git branch inside a repo), `Ctrl+R`
   searches the history (with fzf in its list view), `Tab` lists matches and steps
   through them, `Ctrl+C` copies a selection and `Ctrl+V` pastes.

Linux and macOS: ask me to open a new terminal and confirm the prompt and `Ctrl+R`
(starship and fzf only if installed).

## 8. Private devices only

Skip this on a work machine. On my own devices, after the steps above, the home part
from the private `workspace` repo (`terminal-home/`) may be added:

- `<file>.home`: append its content to the installed copy of `<file>`, or, when the
  repo has no `<file>`, to the machine's own file it belongs to (for example
  `powershell/WindowsPowerShell/Microsoft.PowerShell_profile.ps1.home` to the profile in
  Documents, `git/.gitconfig.home` to `~/.gitconfig`). Skip lines already there.
- `windows-terminal.home.json`: `defaults` is set in `profiles.defaults` key by key.
  `moved` holds values by where they came from: `schemes`/`themes` merged by `name`,
  `actions`/`keybindings` by `id`, `profiles.defaults` key by key, anything else as a
  top-level key (the last value wins).

## 9. Record and report

Write `~/.config/terminal-config/installed.md` (create the folder; back up an existing
file as in the rules). `SYNC.md` reads it next time. Put in:

- Date (`YYYY-MM-DD`) and the repo commit applied (step 1), or `none (copied folder)` /
  `none (raw files)`.
- OS and machine (own device or work machine).
- Each file copied or merged, with its destination.
- Tools: installed (and how: winget id or package manager), declined by me, failed.
- Each backup made, with its path.
- Steps skipped, and why.

Then report the same to me in a short list, plus what failed (with the last line of
the error) and what I must do by hand.
