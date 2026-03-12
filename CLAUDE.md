# Contributing Skills

## Resources

**Official Anthropic documentation (always check these first):**

- [Claude Code Plugins](https://code.claude.com/docs/en/plugins)
- [Agent Skills](https://code.claude.com/docs/en/skills)
- [Best Practices](https://code.claude.com/docs/en/skills#best-practices)
- [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — progressive disclosure, degrees of freedom, workflow checklists
- [The Complete Guide to Building Skills](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) — evaluation-driven development, iterative testing

**Reference skills** — learn by example:

| Complexity | Skill | What It Demonstrates |
|------------|-------|---------------------|
| **Basic** | [writing-quality](plugins/writing-quality/) | Minimal frontmatter, simple audit guidance |
| **Intermediate** | [python-testing](plugins/python-testing/) | References directory, language-specific patterns |
| **Advanced** | [assessment](plugins/assessment/) | References, generalized framework, multiple entry points |

**For Claude:** Use the `claude-code-guide` subagent for plugin/skill questions — it has access to official documentation.

## Temporary Generated Output

Write all ephemeral generated content such as specs documents and scripts to `./tmp/` which is gitignored and excluded from linting.

Write ephemeral Python scripts for use with `uv run` using the `uv` inline dependency syntax to include packages not covered by the repository's dependencies, for example:

```python
#!/usr/bin/env -S uv run --script
#
# /// script
# dependencies = [
#   "rich",
# ]
# ///

from rich.pretty import pprint
```

## Technical Reference

### Plugin Structure

```
plugins/
  <plugin-name>/
    .claude-plugin/
      plugin.json         # Plugin metadata (name, version, description, author)
    skills/               # Knowledge/guidance
      <skill-name>/
        SKILL.md          # Entry point with frontmatter
        references/       # Optional: detailed docs
        workflows/        # Optional: step-by-step guides
        scripts/          # Optional: utility scripts
        templates/        # Optional: output templates
    README.md             # Plugin documentation
```

**Important**: Component directories (`skills/`) must be at the plugin root, NOT inside `.claude-plugin/`. Only `plugin.json` belongs in `.claude-plugin/`.

### Frontmatter

```yaml
---
name: skill-name              # kebab-case, max 64 chars
description: "Third-person description of what it does and when to use it"
allowed-tools:                # Optional: restrict to needed tools only
  - Read
  - Grep
---
```

### Naming Conventions

- **kebab-case**: `python-testing`, not `pythonTesting`
- **Gerund form preferred**: `analyzing-contracts`, `writing-tests` (not `contract-analyzer`, `test-writer`)
- **Max 64 characters**
- **Avoid vague names**: `helper`, `utils`, `tools`, `misc`
- **Avoid reserved words**: `anthropic`, `claude`

### Path Handling

- Use `{baseDir}` for paths, **never hardcode** absolute paths
- Use forward slashes (`/`) even on Windows

### Python Scripts

When skills include Python scripts with dependencies:

1. **Use PEP 723 inline metadata** — Declare dependencies in the script header:
   ```python
   # /// script
   # requires-python = ">=3.11"
   # dependencies = ["requests>=2.28", "pydantic>=2.0"]
   # ///
   ```

2. **Use `uv run`** — Enables automatic dependency resolution:
   ```bash
   uv run {baseDir}/scripts/process.py input.pdf
   ```

### Author Metadata

All plugins in this repository use the STEEL Team author:

```json
{
  "author": {
    "name": "STEEL Team / Ethereum Foundation",
    "email": "steel@ethereum.foundation"
  }
}
```

## Quality Standards

### Description Quality

Your skill competes with many others. The description must trigger correctly.

- **Third-person voice**: "Analyzes X" not "I help with X"
- **Include triggers**: "Use when auditing Python code" not just "Python tool"
- **Be specific**: "Detects grammar issues in docs and comments" not "Helps with writing"

### Value-Add

Skills should provide guidance Claude doesn't already have, not duplicate reference material.

- **Behavioral guidance over reference dumps** — Don't paste entire specs; teach when and how to look things up
- **Explain WHY, not just WHAT** — Include trade-offs, decision criteria, judgment calls
- **Document anti-patterns WITH explanations** — Say why something is wrong, not just that it's wrong

### Required Sections

Every SKILL.md must include:

```markdown
## When to Use
[Specific scenarios where this skill applies]

## When NOT to Use
[Scenarios where another approach is better]
```

### Content Organization

- Keep SKILL.md **under 500 lines** — split into `references/`, `workflows/`
- Use **progressive disclosure** — quick start first, details in linked files
- **One level deep** — SKILL.md links to files, files don't chain to more files

## PR Checklist

Before submitting:

**Technical (CI validates these):**
- [ ] Valid YAML frontmatter with `name` and `description`
- [ ] Name is kebab-case, ≤64 characters
- [ ] All referenced files exist
- [ ] No hardcoded paths (`/Users/...`, `/home/...`)
- [ ] Author email is `steel@ethereum.foundation`

**Quality (reviewers check these):**
- [ ] Description triggers correctly (third-person, specific)
- [ ] "When to Use" and "When NOT to Use" sections present
- [ ] Examples are concrete (input → output)
- [ ] Explains WHY, not just WHAT

**Documentation:**
- [ ] Plugin has README.md
- [ ] Added to root README.md table
- [ ] Registered in root `.claude-plugin/marketplace.json`
- [ ] Added to CODEOWNERS with plugin-specific ownership

**Version updates (for existing plugins):**
- [ ] Increment version in both `plugins/<name>/.claude-plugin/plugin.json` and the root `.claude-plugin/marketplace.json`
- [ ] Ensure version numbers match between plugin.json and marketplace.json
