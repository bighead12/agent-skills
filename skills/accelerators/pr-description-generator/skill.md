# PR Description Generator

Automatically generates comprehensive pull request descriptions based on code changes.

## Purpose

Accelerates the PR creation process by analyzing changed files and generating structured descriptions including:
- Summary of changes
- Affected components
- Testing notes
- Breaking changes (if any)

## When to Use

- When creating a new pull request
- When updating an existing PR with additional changes
- Before code review meetings

## How It Works

1. Scans all changed files
2. Analyzes file types and patterns
3. Identifies affected modules/components
4. Generates structured PR template

## Examples

### Example: Backend API Change
```
## Summary
- Modified authentication middleware
- Added rate limiting to /api/users endpoints

## Changes
- `middleware/auth.ts` - JWT validation updated
- `routes/users.ts` - New rate limit decorator added

## Testing
- Unit tests added for new validation logic
- Manual testing checklist included
```

### Example: Frontend UI Change
```
## Summary
- Redesigned user profile page
- Added responsive layout support

## Changes
- `pages/profile.tsx` - New layout structure
- `components/Avatar.tsx` - Size variants added

## Testing
- Tested on mobile, tablet, desktop viewports
```

## Related Skills

- security-checklist (guardrail)
- test-case-generator (accelerator)