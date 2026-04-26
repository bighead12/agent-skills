# Skill Template

Use this template when creating new skills.

## Example Structure

### skill.md

```markdown
# Skill Name

## Purpose
Brief explanation of what this skill does.

## When to Use
- Trigger condition 1
- Trigger condition 2

## How It Works
Step-by-step description of the skill's behavior.

## Examples

### Example 1
[Example description]

### Example 2
[Example description]

## Expected Output
What the skill should produce.

## Related Skills
- Other relevant skills
```

### metadata.yaml

```yaml
name: skill-name
version: "1.0.0"
type: accelerator  # or guardrail
roles:
  - Developer
  - Tester
description: Brief one-liner description
triggers:
  - When developer starts code review
  - When PR is created
actions:
  - Perform automated checks
  - Report findings
version_history:
  - version: "1.0.0"
    date: "YYYY-MM-DD"
    changes: Initial release
```

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| name | string | Unique skill identifier |
| version | semver | Skill version |
| type | enum | accelerator or guardrail |
| roles | array | Applicable roles |
| description | string | Brief description |