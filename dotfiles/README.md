# dotfiles

Shell config, snippets and shorthands I rely on in WSL/linux, plus global AI agent instructions (`ai/`).

## usage

run install.sh to set things up; with no flags it installs `--bash` and `--ai`

```bash
./install.sh                # --bash and --ai
./install.sh --bash         # append loader.sh to ~/.bashrc
./install.sh --ai           # link ai/AGENTS.md into Claude Code, Goose and Cursor, and ai/skills/ into ~/.claude/skills/
./install.sh --tools        # sudo apt install everything in tools.txt (not part of the default)
./install.sh --dry-run      # print what would change, change nothing
./install.sh --uninstall    # undo --bash and --ai (combine with a step flag to undo just that)
./install.sh -h             # help
```

every step is idempotent and backs up anything it would replace; uninstall leaves the backups in place

## how it loads

`~/.bashrc` sources `bash/loader.sh`, which exports `DOTFILES_DIR`, puts `bin/` on PATH, sources `bash/libs/*.sh` in filename order (the number prefixes set the order), and sources `~/.bashrc.local` last, so machine-only settings and secrets there override everything else. Start that file from `bash/.bashrc.local.example`; it is never committed.

`dotfiles list [regex]` shows every script, alias and function this adds (including `~/.bashrc.local`), and whether each alias is set in the current shell: some only exist where their tool does (`here`, `resu`, eza's `ll`, Debian's `fd`/`bat`). `dotfiles update` pulls this repo and reloads.

## adding things

- something that must change the current shell (alias, function, env var): `bash/libs/`
- anything else: an executable script in `bin/`; make its second line a `# description` comment (shown by `dotfiles list`) and give it `-h`
- code shared by `bin/` scripts: `lib/`, which is sourced, not on PATH
- a CLI tool to install: `tools.txt`, read by `--tools`

## scripts (`bin/`)

| command | what it does |
| --- | --- |
| `gclean [--yes]` | delete local branches whose remote is gone, and their worktrees (dirty worktrees are kept); the dry run shows each branch's last commit and whether it's merged |
| `tolf [--yes] [--] [path...]` | convert CRLF to LF, recursively; skips `.git` and binary files |
| `gi [-l] [--stdout] [name...]` | append `.gitignore` templates (default: python r julia node quarto homework); safe to rerun |
| `note [-t topic] [-D when] [-T HH:MM] [-x] [-u\|-e] [text]` | append a timestamped note to `<root>/[topic/]YYYY-MM-DD.md` (see notes root below); topics nest (`work/clientA`); `-x` todo, `-D` another day, `-T` set the time, `-u` undo last, `-e` edit last (opens the editor at it); no text opens the day's file; editor is `$VISUAL`, else `$EDITOR`, else `vim`, else `vi` |
| `notes [command] [-s/-u when] [-t topic] [--md\|--tsv] [-o file] [-c]` | read notes: `today` (default), `show <when>`, `grep <pattern>`, `topics`, `recap [-n N]`, `tags`, `todo [-a]` (with ages), `done`/`undone <pattern>` (tick a todo's box), `edit <pattern>` (open a note in the editor), `where` (the notes root in use, and why), `help [command]`; long output pages through `less` (`NOTES_PAGER`); `-o file` saves the output instead (`.md`/`.tsv` pick the format; `--force` to replace a file) and `-c` copies it to the clipboard as markdown |
| `mkvenv` | `uv venv`, then `uv sync` or `uv pip install -r requirements.txt` |

`gclean` and `tolf` are dry runs unless given `--yes`.

## notes root

Notes live in a `.notes/` folder, topics as subfolders. `note` and `notes` use the first of: `-d dir`; the nearest `.notes/` in the current folder or one above it (a project's); `$NOTES_DIR`; `~/.notes` (the global one).

- keep a project's notes in that project: `mkdir .notes` in its root. The `gi` templates don't ignore it, so commit it to share the notes, or add it to `.gitignore` to keep them local
- global notes somewhere else: `export NOTES_DIR=...` (e.g. in `~/.bashrc.local`); `~/.notes` then no longer counts as a project folder
- the global notes from inside a project: `-g` (`notes` also takes `--global`)

## venv auto-activate

entering a folder with a `.venv` (or any subfolder) activates it; leaving deactivates it. venvs you activate yourself are never touched.

- off for one project: `touch .noautovenv` in the project root
- off everywhere: `export DOTFILES_AUTOVENV=0` (e.g. in `~/.bashrc.local`)

## agents

`ai/AGENTS.md` is linked to `~/.claude/CLAUDE.md` and `~/.config/goose/.goosehints`. Cursor rule files need frontmatter, so `--ai` writes a generated copy to `~/.cursor/rules/global-agents.mdc`; rerun `--ai` after editing `AGENTS.md`. Cursor's support for that folder is inconsistent, so its Settings → Rules page remains the reliable global option.

Each folder in `ai/skills/` (one with a `SKILL.md`) is linked whole to `~/.claude/skills/<name>`, so edits apply at once. Goose and Cursor also read `~/.claude/skills/`, so this one link covers all three; linking into their own folders (`~/.agents/skills/`, `~/.cursor/skills/`) would load each skill twice. To add a skill, drop its folder in and rerun `--ai`. `--uninstall` removes only links that point into this repo.

| skill | what it does |
| --- | --- |
| `socratic-tutor` | strict Socratic tutoring ("teach me X"): diagnostic, a 0-5 skill map, one question at a time, spaced review, final assessment. Adapted from [janestreet/agent_skills](https://github.com/janestreet/agent_skills/tree/469868f4489cbdbe178c775a0af05bb6bef63689/socratic-tutor) at `469868f`; offers `homework` practice sets (MIT, see its `LICENSE.md`) |
| `homework` | practice sets as Quarto notebooks (`/homework <topic> [python\|r\|julia\|ojs] [n]`) in `homework/<topic>/`, with a hidden answer key the agent grades against; ask for `hint pN`, `grade`, `solution pN`. Shared render settings go in `homework/_quarto.yml`, which is created once and then left alone; `gi` ignores the keys and rendered HTML. MIT, see its `LICENSE.md` |
