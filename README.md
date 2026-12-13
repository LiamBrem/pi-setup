# Pi configuration

Personal [Pi](https://pi.dev) configuration, stored in `~/.pi/agent`.

## Setup

1. Install Pi:
   ```sh
   npm install -g --ignore-scripts @earendil-works/pi-coding-agent
   ```
2. Clone this repository into `~/.pi/agent` on a fresh setup. Back up any existing directory first; do not overwrite credentials or sessions.
3. Run `pi`, use `/login` to connect your provider, and select an available model through `/model`.
4. Packages declared in `settings.json` install on startup. Use `/settings` to choose a theme and `/reload` after editing configuration.

## Contents

- `AGENTS.md` — global instructions, coding conventions, and secret-handling rules.
- `settings.json` — model, theme, and package preferences.
- `prompts/` — `/ask <question>` for read-only answers; `/review [scope]` for read-only code reviews.
- `skills/` — `teach-me` (single-session interactive walkthroughs), `socratic-tutor`,
  `commit` (Conventional Commits), `github` (`gh` workflows), and `skill-creator`
  (create and validate skills).

Packages provide web access, subagents, Vim-style input, and Rosé Pine/Catppuccin themes. Read-only prompts are instructions, not a security sandbox.

## Dependencies and privacy

GitHub workflows require the authenticated `gh` CLI. Skill validation requires `uv`, which installs the script's declared Python dependencies.

Credentials, sessions, downloaded packages/tools, generated model state, `.env` files, and logs are ignored. Review staged changes for secrets before publishing; ignored files already in Git history are not removed automatically.

Vendored skills come from [HazAT/pi-config](https://github.com/HazAT/pi-config); their MIT licenses are included in each skill directory.
