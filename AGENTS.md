# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, etc.) when working with code in this repository.

## Repository Overview

A collection of Agent Skills for Globe and its supported Dart frameworks. Skills are packaged instructions that extend AI agent capabilities with domain-specific knowledge.

## Project Structure

```
agent-skills/
├── AGENTS.md                 # This file - guidance for AI agents
├── CLAUDE.md                 # Claude-specific instructions
├── .gitignore
└── skills/
    ├── globe/                # Globe deployment skill
    │   ├── SKILL.md
    │   ├── references/
    │   └── scripts/
    ├── dart-shelf/           # Dart Shelf framework skill
    │   └── SKILL.md
    ├── dart-frog/            # Dart Frog framework skill
    │   └── SKILL.md
    └── jaspr/                # Jaspr SSR framework skill
        └── SKILL.md
```

## Creating a New Skill

### Directory Structure

```
skills/
  {skill-name}/               # kebab-case directory name
    SKILL.md                  # Required: skill definition
    references/               # Optional: detailed documentation
    scripts/                  # Optional: executable scripts
  {skill-name}.zip            # Required: packaged for distribution
```

### Naming Conventions

- **Skill directory**: `kebab-case` (e.g., `globe`, `dart-frog`, `dart-shelf`)
- **SKILL.md**: Always uppercase, always this exact filename
- **Scripts**: `kebab-case.sh` or `kebab-case.py`
- **Zip file**: Must match directory name: `{skill-name}.zip`

### SKILL.md Format

```markdown
---
name: {skill-name}
description: {One sentence describing when to use this skill. Include trigger phrases.}
---

# {Skill Title}

{Brief description of what the skill does.}

## Quick Start

{Minimal example to get started}

## How It Works

{Numbered list explaining the skill's workflow}

## Usage

{Common usage patterns with examples}

## Troubleshooting

{Common issues and solutions}
```

### Best Practices

1. **Keep SKILL.md under 500 lines** — put detailed reference material in separate files
2. **Write specific descriptions** — helps agents know when to activate the skill
3. **Use progressive disclosure** — reference supporting files that get read only when needed
4. **Prefer scripts over inline code** — script execution doesn't consume context
5. **File references work one level deep** — link directly from SKILL.md to supporting files

### Script Requirements

- Use `#!/bin/bash` shebang for shell scripts
- Use `set -e` for fail-fast behavior
- Write status messages to stderr: `echo "Message" >&2`
- Write machine-readable output (JSON) to stdout
- Include cleanup traps for temp files

### Creating the Zip Package

After creating or updating a skill:

```bash
cd skills
zip -r {skill-name}.zip {skill-name}/
```

## Testing

- Test skills with Claude Code, Cursor, and other AI coding tools
- Verify skill activation triggers work as expected
- Test with real deployment scenarios when possible

## Distinction Between Tools

```
Skills    = KNOWLEDGE   →  "Here's how to deploy to Globe"
AGENTS.md = CONTEXT     →  "In this repo, we use specific conventions"
```
