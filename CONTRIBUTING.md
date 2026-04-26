# Contributing to Agent Skills

Welcome! This repository contains skills for software development roles. Contributions are welcome.

## Process

1. **Fork** the repository
2. **Create a branch**: `git checkout -b skills/{type}/{skill-name}`
3. **Add your skill** following the template
4. **Run validation locally** (optional):
   ```bash
   # Validate YAML syntax
   yamllint skills/
   
   # Check Markdown
   mdl skills/
   ```
5. **Submit a PR** with proper description

## Skill Naming Convention

- Use lowercase and hyphens: `code-review-checklist`
- Be descriptive: `api-design-review`
- One skill per PR

## Skill Structure

```
skills/{type}/{skill-name}/
├── skill.md       # Main skill documentation
└── metadata.yaml  # Skill metadata
```

## Review Criteria

- Schema validation passes
- Clear description of what the skill does
- Examples provided
- Applicable roles identified
- Triggers and actions defined

## Questions?

Open an issue for discussion.