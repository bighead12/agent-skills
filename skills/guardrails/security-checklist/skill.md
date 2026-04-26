# Security Checklist Guardrail

Ensures security best practices are followed before code reaches production.

## Purpose

Validates that security considerations have been addressed, including:
- Input validation
- Authentication/authorization checks
- Secret management
- Dependency vulnerabilities

## When to Use

**Required for:**
- All new API endpoints
- Authentication-related changes
- Data processing pipelines
- Third-party integrations

## Checklist

### 1. Input Validation
- [ ] All user inputs are validated
- [ ] Type checking in place
- [ ] Length limits enforced

### 2. Authentication & Authorization
- [ ] Endpoints properly secured
- [ ] Role-based access implemented
- [ ] API keys not hardcoded

### 3. Secrets Management
- [ ] No secrets in code
- [ ] Environment variables used

## Safety Level

| Level | Criteria |
|-------|----------|
| High | Auth/payment/data changes require security review |

## Related Skills

- pr-description-generator (accelerator)