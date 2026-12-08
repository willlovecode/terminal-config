# terminal-config

My terminal setup and look, as plain files plus Markdown briefs. An AI agent sets up
the same terminal on any machine by following the briefs: it copies files and merges
settings. The repo holds no programs, so the text files work everywhere, including a
locked-down work laptop where no `.exe` from the internet may start. Two tools,
starship and fzf, are optional downloaded programs: the agent installs them only after
I confirm they are allowed on that machine, and the shell files work without them
(plain prompt, bash's own history search).

What it sets up:

- Windows Terminal: font, color scheme, opacity, copy/paste/find/split keys, and a
  Git Bash profile as the default.
- Git Bash with a lean start (about 0.1 s instead of 0.4 s to a prompt): it skips Git
  for Windows' login profile and, when installed, loads starship and fzf from cached
  init scripts.
- Optional: starship as the prompt, fzf for history search, file insert and directory
  jump.

It replaces the terminal part of `agtk` (agent-config), which is retired. The coding
agent setup itself lives in https://github.com/willlovecode/agent-config.

## Folder map

| Path | What it is | Goes to |
|---|---|---|
| `SETUP.md` | Brief: set up a new machine | read by the agent |
| `SYNC.md` | Brief: update a set-up machine to the current repo | read by the agent |
| `CAPTURE.md` | Brief: bring changes from the home PC back into this repo | read by the agent |
| `bash/lean.bashrc` | Lean interactive Git Bash start | `~/.config/bash/lean.bashrc` |
| `bash/git-prompt.sh` | Prompt file Git for Windows loads instead of its own; loads starship | `~/.config/git/git-prompt.sh` |
| `bash/.bash_profile` | Login shells load `~/.bashrc` | `~/.bash_profile` (only if missing) |
| `starship/bash.toml` | starship config for Git Bash | `~/.config/starship/bash.toml` |
| `windows-terminal.json` | The look, in its own format (not a settings.json) | merged into Windows Terminal's `settings.json` |
| `tools.json` | Optional programs the shell files use, with winget ids | installed per user, only after my OK |
| `fonts.json` | Font the look uses, and where to get it | installed by hand |
| `home-only.txt` | Regexps for text that never goes into this repo | read during capture |

## How an agent uses it

1. Get this repo onto the machine:
   `git clone https://github.com/willlovecode/terminal-config.git`, or copy the folder.
   An agent that cannot clone reads each file from
   `https://raw.githubusercontent.com/willlovecode/terminal-config/main/<path>`.
2. New machine: follow `SETUP.md`. At its end it writes
   `~/.config/terminal-config/installed.md`: the commit applied, the date, what was
   installed and which backups were made.
3. Machine already set up, repo updated: follow `SYNC.md`.
4. Changed something on the home PC and want it everywhere: follow `CAPTURE.md`.

Each brief starts with a plan and waits for my OK before it changes anything.

## Common part and home part

This repo holds only the common part: what every machine may get, work machines
included. The home-only part (Windows Terminal `elevate`, the PowerShell `sudo`
function, personal git config and anything that names me, my machines or my projects)
lives in the private repo `workspace`, folder `terminal-home/`, with the same layout
and a `.home` suffix (`windows-terminal.home.json` for the Terminal part).

Never clone `workspace` or copy `terminal-home/` to a work machine. The split is by
repo, not by branch: a clone fetches every branch, so only a repo that is never cloned
there keeps the home part off it. `.gitignore` blocks `*.home` files here in case one
lands in this folder by mistake.

## Rules for every change

- No secrets, tokens, e-mail addresses, user names, host names or machine paths in any
  file. `CAPTURE.md` lists the checks.
- LF line endings everywhere (`.gitattributes`); bash fails on CRLF.
