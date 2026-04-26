# Test Case Generator

Automatically generates test cases from requirements or user stories.

## Purpose

Accelerates test creation by:
- Analyzing requirements/user stories
- Identifying test scenarios
- Generating edge cases
- Creating test templates

## When to Use

- When writing new features
- During TDD development
- Before code reviews
- For regression planning

## How It Works

1. Parse requirements/stories
2. Identify functional areas
3. Map test scenarios
4. Generate edge cases
5. Create test templates

## Generated Test Structure

```
## Test Suite: [Feature Name]

### Scenario 1: Happy Path
- Given: [Preconditions]
- When: [Action]
- Then: [Expected Result]

### Scenario 2: Edge Case
- Given: [Preconditions]
- When: [Edge Condition]
- Then: [Expected Handling]
```

## Related Skills

- security-checklist (guardrail)