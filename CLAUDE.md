# CLAUDE.md

Claude-specific instructions for working with this repository.

## Quick Reference

```bash
# Package a skill for distribution
cd skills && zip -r {skill-name}.zip {skill-name}/

# Validate SKILL.md frontmatter
# - name: max 64 chars, lowercase letters/numbers/hyphens only
# - description: max 1024 chars, non-empty
```

## Project Context

This repository contains Agent Skills for:
- **Globe** — Dart deployment platform
- **Dart Shelf** — Minimalist web server framework
- **Dart Frog** — File-based routing framework
- **Jaspr** — SSR and static site generation

## When Writing Skills

### SKILL.md Frontmatter

```yaml
---
name: skill-name
description: Concise description of what this skill does and when to use it.
---
```

**Requirements:**
- `name`: Max 64 characters, lowercase, letters/numbers/hyphens only
- `description`: Max 1024 characters, must describe what AND when

### Content Guidelines

1. **Be concise** — Claude is smart, don't over-explain
2. **Use third person** — "Deploys apps to Globe" not "I can deploy apps"
3. **Include trigger phrases** — Help Claude know when to activate
4. **Progressive disclosure** — Keep SKILL.md under 500 lines, use reference files

### Good vs Bad Examples

**Good description:**
```yaml
description: Deploys Dart applications to Globe platform. Use when deploying, configuring globe.yaml, setting up domains, or troubleshooting Globe deployments.
```

**Bad description:**
```yaml
description: Helps with Globe stuff.
```

## File Organization

```
skills/{skill-name}/
├── SKILL.md              # Main instructions (loaded when triggered)
├── references/           # Detailed docs (loaded as needed)
│   ├── getting-started.md
│   ├── configuration.md
│   └── troubleshooting.md
└── scripts/              # Utility scripts (executed, not loaded)
    └── validate.sh
```

## Common Tasks

### Adding a New Skill

1. Create directory: `skills/{skill-name}/`
2. Write `SKILL.md` with proper frontmatter
3. Add reference files if needed
4. Test with Claude Code
5. Package: `zip -r {skill-name}.zip {skill-name}/`

### Updating Documentation

When Globe docs change:
1. Update relevant files in `skills/globe/references/`
2. Keep SKILL.md routing layer in sync
3. Test that Claude can still find information

### Testing a Skill

1. Load skill in Claude Code: `cp -r skills/{skill-name} ~/.claude/skills/`
2. Ask Claude questions the skill should handle
3. Verify correct activation and responses

## Code Style

- Use Dart conventions for any Dart code examples
- Use bash for shell scripts
- Prefer YAML for configuration examples
- Use markdown for all documentation

## Do Not

- Include time-sensitive information without versioning
- Use Windows-style paths (always use forward slashes)
- Add reserved words ("anthropic", "claude") to skill names
- Create skills with vague descriptions
- Exceed 500 lines in SKILL.md
