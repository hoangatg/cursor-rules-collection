# Contributing to Cursor Rules Collection

Thank you for contributing! Every new rule helps developers write better code with AI.

## How to Contribute

### Adding a New Rule

1. **Fork** this repository
2. Create a `.mdc` file in the appropriate category folder under `rules/`
3. Follow the rule template below
4. Submit a **Pull Request**

### Rule Template

```markdown
---
description: Short description of when this rule applies
globs: **/*.tsx, **/*.ts
alwaysApply: false
---

# [Technology Name] Cursor Rules

## Architecture & Project Structure
- Key patterns and conventions

## Code Style
- Naming conventions
- File organization

## Best Practices
- DO: [recommended approach]
- DON'T: [anti-pattern to avoid]

## Common Patterns
[Code examples]
```

### Categories

| Folder | Description |
|--------|-------------|
| `rules/frontend/` | Frontend frameworks and libraries |
| `rules/backend/` | Backend frameworks and languages |
| `rules/mobile/` | Mobile development |
| `rules/data-infra/` | Databases, cloud, DevOps |
| `rules/ai-specialized/` | AI, testing, security, performance |
| `rules/fullstack-templates/` | Full-stack project templates |

### Quality Checklist

- [ ] Uses latest stable version of the technology
- [ ] Includes specific, actionable guidance
- [ ] Has real-world best practices (not generic advice)
- [ ] Contains DO/DON'T examples
- [ ] Proper `globs` pattern for file matching
- [ ] No conflicts with existing rules

## Code of Conduct

Be respectful and constructive. We're all here to build better tools.
