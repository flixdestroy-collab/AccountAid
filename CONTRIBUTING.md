# Contributing to AccountAid

Thank you for helping improve AccountAid.

## Before opening a change

- Keep changes focused and explain the user problem they solve.
- Follow the product and security principles in [README.md](README.md), [Product Overview](docs/PRODUCT_OVERVIEW.md), and [Security Policy](security/SECURITY.md).
- Do not add real customer data, credentials, API keys, tokens, or private evidence.
- Prefer accessible, mobile-friendly, and reduced-motion-aware interfaces.
- Use original or properly licensed assets and document their licenses.

## Pull requests

A useful pull request includes:

- A clear summary and motivation
- Screenshots or a short recording for UI changes (with synthetic data only)
- Testing performed and any known limitations
- Security, privacy, and accessibility considerations
- Relevant issue links

Keep pull requests small enough to review. Do not claim a feature is production-ready unless it has been implemented and tested.

## Code and content expectations

- Validate all untrusted input on the server.
- Enforce authorization on the server, not only in the UI.
- Never request passwords, MFA codes, backup codes, cookies, or authentication tokens.
- Use official platform resources for recovery guidance and record when content was last verified.
- Do not claim AccountAid is affiliated with a platform or can guarantee recovery.
- Do not fabricate testimonials, metrics, service outcomes, or platform policies.

## Reporting security issues

Do not report exploitable vulnerabilities in public issues. Follow the private reporting guidance in [security/SECURITY.md](security/SECURITY.md).
