# Install Focused Agent Styles

This repository publishes one portable Agent Skill. Keep the entire `skills/focused-agent-styles/` directory together: `SKILL.md` links to its `references/` folder.

## 1. Get the repository

```bash
git clone https://github.com/PYSYS-UX/focused-agent-styles.git
cd focused-agent-styles
```

To receive future updates, keep the clone and run `git pull` from this directory.

## What the commands mean

- `mkdir -p` creates a folder if it is missing. If the folder already exists, it leaves it alone.
- `ln -s` creates a symbolic link: a shortcut from an agent's skills folder to this cloned repository. It does not copy the files.
- `$PWD` means “the folder you are currently in.” After the `cd focused-agent-styles` command above, it means this cloned repository.

The commands below are for macOS, Linux, and WSL. Run each block once. If a link with the same name already exists, do not overwrite it; inspect or remove that existing installation first.

## Claude Code

Install for every Claude Code project on your machine:

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/focused-agent-styles" ~/.claude/skills/focused-agent-styles
```

Start a new Claude Code session, then invoke it with `/focused-agent-styles` or ask for a named mode such as “Teach me”.

For one repository only, replace `~/.claude/skills` with `.claude/skills` in that repository.

## Codex

Install for every Codex project on your machine:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/focused-agent-styles" ~/.agents/skills/focused-agent-styles
```

Start a new Codex session. Codex discovers user-level skills from `~/.agents/skills`; use `$focused-agent-styles` to invoke it directly.

For one repository only, replace `~/.agents/skills` with `.agents/skills` in that repository.

## GitHub Copilot

Install for every local GitHub Copilot CLI project on your machine:

```bash
mkdir -p ~/.copilot/skills
ln -s "$PWD/skills/focused-agent-styles" ~/.copilot/skills/focused-agent-styles
```

Start a new Copilot CLI session, or run `/skills reload`, then verify it with `/skills get focused-agent-styles`.

For one repository only, replace `~/.copilot/skills` with `.github/skills` in that repository. Copilot also recognizes the shared `.agents/skills` location used by Codex.

## Grok Build

Install for every Grok Build session on your machine:

```bash
mkdir -p ~/.grok/skills
ln -s "$PWD/skills/focused-agent-styles" ~/.grok/skills/focused-agent-styles
```

Start a new Grok Build session, then invoke it with `/focused-agent-styles`. Grok Build also supports the shared `~/.agents/skills` location used by Codex.

## Hermes Agent

Point the profile at this repository's `skills/` directory as an external skill directory, then add `focused-agent-styles` to that profile's `skills.auto_load` list. This makes it active for every **new** conversation in that profile.

Use the Hermes settings interface or `hermes config set`; do not overwrite an existing `skills.external_dirs` list when adding this repository.

## Windows

Use a directory junction or copy the whole `focused-agent-styles` directory into the relevant skills folder. The key requirement is that `SKILL.md` and `references/` remain together.