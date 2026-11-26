# Security Policy

## Scope

This policy applies to the AccountAid project, its code, infrastructure, staff workflows, and customer information.

## Critical rule: never collect authentication secrets

AccountAid staff and systems must never request or store:

- Account passwords
- One-time passwords or MFA codes
- Authenticator recovery codes or backup codes
- Session cookies
- Browser storage exports containing active sessions
- OAuth access or refresh tokens
- API keys or other authentication credentials

If a customer submits one of these accidentally, do not use it. Restrict access, follow the incident procedure, and advise the customer to revoke or rotate the exposed credential through the official provider process.

## Safe evidence handling

- Request only information that is necessary for the case.
- Encourage customers to redact email addresses, phone numbers, payment details, unrelated conversations, and other personal information when not needed.
- Do not accept credential files, browser profiles, cookie exports, or password databases.
- Restrict evidence access by case assignment and role.
- Use private storage with short-lived authorized access links.
- Define retention periods and deletion workflows before enabling uploads.
- Never place customer evidence in Git commits, issues, pull requests, analytics events, or public logs.

## Application security expectations

- Enforce authentication and authorization on the server for every protected resource.
- Apply least privilege and deny access by default.
- Protect administrative actions with appropriate re-authentication and audit events.
- Use secure session management, CSRF protections where applicable, rate limiting, input validation, and output encoding.
- Verify payment-provider webhooks and event signatures server-side.
- Store secrets in a managed secret store or deployment environment—not source control.
- Keep dependencies patched and review dependency alerts.
- Separate development, staging, and production data.
- Do not use real customer data in test fixtures.

## Reporting a vulnerability

Please do not publish exploitable vulnerabilities or private customer information in a public issue. Contact the project maintainer privately through the repository owner's verified contact channel and include:

1. A concise description of the issue
2. Affected component or route
3. Reproduction steps that do not expose real user data
4. Potential impact
5. Suggested mitigation, if known

Do not attempt to access another person's account, data, or systems while testing.

## Incident response

When a suspected exposure occurs:

1. Restrict access to the affected system or data.
2. Preserve relevant security logs without copying secrets into tickets.
3. Revoke exposed credentials and rotate affected secrets.
4. Determine the scope and time window.
5. Follow applicable legal and contractual notification requirements.
6. Document remediation and prevention steps.

## Responsible-use boundary

AccountAid supports legitimate account owners through official recovery and appeal channels. It must not provide account takeover services, credential harvesting, session hijacking, MFA bypass, impersonation, or unauthorized access.
