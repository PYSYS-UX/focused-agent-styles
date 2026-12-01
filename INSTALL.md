# Install ADHD Agent Styles

This repository publishes one portable Agent Skill. Keep the entire `skills/adhd-agent-styles/` directory together: `SKILL.md` links to its `references/` folder.

## 1. Get the repository

```bash
git clone https://github.com/PYSYS-UX/adhd-agent-styles.git
cd adhd-agent-styles
```

To receive future updates, keep the clone and run `git pull` from this directory.

## What the commands mean

- `mkdir -p` creates a folder if it is missing. If the folder already exists, it leaves it alone.
- `ln -s` creates a symbolic link: a shortcut from an agent's skills folder to this cloned repository. It does not copy the files.
- `$PWD` means “the folder you are currently in.” After the `cd adhd-agent-styles` command above, it means this cloned repository.

The commands below are for macOS, Linux, and WSL. Run each block once. If a link with the same name already exists, do not overwrite it; inspect or remove that existing installation first.

## Claude Code

Install for every Claude Code project on your machine:

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/adhd-agent-styles" ~/.claude/skills/adhd-agent-styles
```

Start a new Claude Code session, then invoke it with `/adhd-agent-styles` or ask for a named mode such as “Teach me”.

For one repository only, replace `~/.claude/skills` with `.claude/skills` in that repository.

## Codex

Install for every Codex project on your machine:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/adhd-agent-styles" ~/.agents/skills/adhd-agent-styles
```

Start a new Codex session. Codex discovers user-level skills from `~/.agents/skills`; use `$adhd-agent-styles` to invoke it directly.

For one repository only, replace `~/.agents/skills` with `.agents/skills` in that repository.

## GitHub Copilot

Install for every local GitHub Copilot CLI project on your machine:

```bash
mkdir -p ~/.copilot/skills
ln -s "$PWD/skills/adhd-agent-styles" ~/.copilot/skills/adhd-agent-styles
```

Start a new Copilot CLI session, or run `/skills reload`, then verify it with `/skills get adhd-agent-styles`.

For one repository only, replace `~/.copilot/skills` with `.github/skills` in that repository. Copilot also recognizes the shared `.agents/skills` location used by Codex.

## Grok Build

Install for every Grok Build session on your machine:

```bash
mkdir -p ~/.grok/skills
ln -s "$PWD/skills/adhd-agent-styles" ~/.grok/skills/adhd-agent-styles
```

Start a new Grok Build session, then invoke it with `/adhd-agent-styles`. Grok Build also supports the shared `~/.agents/skills` location used by Codex.

## Hermes Agent

Point the profile at this repository's `skills/` directory as an external skill directory, then add `adhd-agent-styles` to that profile's `skills.auto_load` list. This makes it active for every **new** conversation in that profile.

Use the Hermes settings interface or `hermes config set`; do not overwrite an existing `skills.external_dirs` list when adding this repository.

## Windows

Use a directory junction or copy the whole `adhd-agent-styles` directory into the relevant skills folder. The key requirement is that `SKILL.md` and `references/` remain together.