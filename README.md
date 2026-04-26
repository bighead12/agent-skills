# Agent Skills Repository

Repository for version-controlling Agent Skills that accelerate development and enforce guardrails across software development roles.

## Structure

```
skills/
├── accelerators/    # Productivity-enhancing skills
│   └── {skill-name}/
│       ├── skill.md
│       └── metadata.yaml
└── guardrails/      # Safety/compliance skills
    └── {skill-name}/
        ├── skill.md
        └── metadata.yaml
```

## Roles

- **Architect** - Design and technical decisions
- **Developer** - Code implementation
- **Tester** - Quality assurance
- **Business Analyst** - Requirements and analysis
- **Scrum Master** - Process facilitation
- **Project Manager** - Project planning and delivery

## Skills

### For Accelerators
- Boost productivity by providing templates, patterns, and best practices

### For Guardrails
- Ensure safety, compliance, and quality standards

## Quick Start

1. Clone the repository
2. Add your skill under `skills/accelerators/` or `skills/guardrails/`
3. Follow the template in `docs/SKILL_TEMPLATE.md`
4. Submit a PR (requires CI validation + approvals)

## Validation

All PRs must pass:
- YAML/JSON schema validation
- Markdown linting
- Required field checks

## Governance

| Type | Approvals Required |
|------|-------------------|
| Accelerator | 1 approval |
| Guardrail | 2 approvals |
| Guardrail (High Safety) | 2 approvals + security review |

## License

MIT