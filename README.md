# claude-starter

A starter template for organizing Claude Code sessions, conventions, and project context. This repo is designed to be cloned or forked as a foundation for your personal Claude development workflow.

## Quick start

1. Fork or clone this repo
2. Update `PROFILE.md` with your role, company, and tech stack
3. Edit `CLAUDE.md` if you want to customize your Claude interaction conventions
4. Symlink into `~/.claude/` (instructions below)
5. Add custom commands and skills as needed

## Layout

```
PROFILE.md            Who you are, role, stack — drop-in context for any Claude session
CLAUDE.md             Claude conventions (response style, when to ask, etc.)
settings.json         Claude Code harness settings (symlinked into ~/.claude/)
keybindings.json      CLI keybindings (symlinked into ~/.claude/)

skills/               Custom skills (symlinked into ~/.claude/)
templates/            Reusable document skeletons (PR, RFC, ADR, postmortem)
.vscode/              VS Code editor configuration
```

## Setup — symlinks

Symlink this repo into `~/.claude/` so Claude Code loads your conventions and configuration on startup.

```bash
mkdir -p ~/.claude
ln -s ~/claude-starter/CLAUDE.md      ~/.claude/CLAUDE.md
ln -s ~/claude-starter/PROFILE.md     ~/.claude/PROFILE.md
ln -s ~/claude-starter/settings.json  ~/.claude/settings.json
ln -s ~/claude-starter/keybindings.json ~/.claude/keybindings.json
ln -s ~/claude-starter/skills         ~/.claude/skills
```

Each time you start a Claude Code session, it will load:
- `PROFILE.md` — context about your role, company, and tech stack
- `CLAUDE.md` — your interaction conventions and preferences
- `settings.json` — harness configuration
- `keybindings.json` — custom CLI keybindings
- `skills/` — your custom skills

**On a new machine:** Clone this repo and re-run the symlink commands above.

## VS Code workspace

This repo includes a `.vscode/` folder for a consistent editing experience.

```bash
code ~/claude-starter
```

On first open, VS Code will prompt to install the recommended extensions listed in `.vscode/extensions.json`.

## Customization

### PROFILE.md
Replace the TODO placeholders with your actual context:
- **Company & org** — where you work
- **Current focus** — projects or areas you're actively working on
- **Tech stack** — primary languages and tools
- **Collaboration style** — how you prefer to work with Claude

### CLAUDE.md
Edit if you want to customize your Claude interaction conventions. The defaults cover response style, when to ask vs. act, code commenting, and testing strategy.

### skills/
Add custom skills here as you build them. The `skills/` directory is symlinked into `~/.claude/`, so new skills will be available in Claude Code immediately.

### templates/
The `templates/` directory includes basic skeletons for ADRs, RFCs, pull requests, and postmortems. Modify to match your team's conventions.

## Files to know

| File | Purpose |
|---|---|
| `PROFILE.md` | Your context — role, company, tech stack |
| `CLAUDE.md` | Your Claude conventions (interaction style, when to ask, etc.) |
| `settings.json` | Claude Code harness configuration |
| `keybindings.json` | CLI keybindings |
| `.gitignore` | Ignores user-specific files and `.claude/` local settings |
