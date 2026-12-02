config
======

My personal env config file
* Notes for Command-T installation:

1. Macintosh OS should have Ruby and Vim installed by default but is very likely that Vim is linked to
   a different version of Ruby, which will cause segmentation fault when you type <header>t in Vim after
   you have Commmand-T plugin installed.
2. Solution: use ruby --version and vim --version to find, first, is current Vim support Ruby and second
   what version of Ruby Vim is linked to. Then install the right version for both Ruby and Vim.

## Shared agent instructions

Edit `AGENTS.md` in this repository to maintain preferences across agents.
Running `bash install.sh macintosh` (or another supported environment) also calls
`install_agents_dot_md`, which creates these symlinks:

| Agent | Global instruction file |
| --- | --- |
| TRAE CLI | `~/.trae/AGENTS.md` |
| Codex | `~/.codex/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |

Existing files or different symlinks are moved to timestamped backups beside
these paths. Running the installer again leaves matching links in place.
Start a new agent session after installation so it loads the shared instructions.
