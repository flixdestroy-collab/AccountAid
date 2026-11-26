<div align="center">

# AccountAid

### RECOVER • SECURE • STAY PROTECTED

**A security-first account recovery assistance platform.**

Helping people navigate official account recovery processes with clear AI guidance and optional human specialist support.

[Product overview](docs/PRODUCT_OVERVIEW.md) · [Security](security/SECURITY.md) · [Contributing](CONTRIBUTING.md)

</div>

---

> **Important:** AccountAid is an independent assistance service. It is not affiliated with Roblox, Discord, Epic Games, Valve/Steam, or any other platform. We cannot access platform systems, override moderation or security decisions, or guarantee that an account will be recovered. All recovery decisions are made by the relevant platform.

## What AccountAid is

AccountAid is being designed to make difficult account-recovery situations easier to understand and manage. It combines:

- **AI assistance** for structured next steps, official recovery links, support-message drafting, and evidence-preparation guidance.
- **Optional specialist review** for a human review of a customer's case information and a written next-step plan.
- **A case workspace** with clear status updates, private messaging, and a timeline of actions.
- **A security-first approach** that avoids collecting credentials or authentication secrets.

## Product principles

1. **Safety before speed.** Never ask for passwords, one-time codes, backup codes, session cookies, or authentication tokens.
2. **Official channels only.** Guide customers to the platform's own recovery and appeal processes.
3. **Honest expectations.** No guaranteed recoveries, privileged access claims, or fabricated success rates.
4. **Privacy by design.** Collect only the minimum information needed; restrict access and define retention.
5. **Transparent billing.** Clearly disclose one-time prices, inclusions, and refund terms before checkout.

## Planned service packages

| Service | Price (USD) | Includes |
|---|---:|---|
| AI Assistance | $5.99 | Case-specific guidance, official links, checklist, draft support message, evidence-preparation guidance |
| Specialist Review | $24.99 | AI Assistance plus human review, evidence-organization feedback, written next-step report, follow-up |
| Priority Support add-on | $9.99 | Priority queue and more frequent updates, subject to published service capacity |
| Complete Premium Package | $34.98 | AI Assistance, Specialist Review, and Priority Support |

Prices and package details are proposed product configuration and must be confirmed in the live billing system before launch. Do not represent a payment as successful until the payment provider confirms it.

## Platforms in scope

Initial guide categories may include Roblox, Discord, Epic Games/Fortnite, and Steam. Each guide should link to the platform's official support resources, identify when information was last checked, and distinguish verified platform instructions from general advice.

## Repository map

```text
AccountAid/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   └── PRODUCT_OVERVIEW.md
└── security/
    └── SECURITY.md
```

This repository currently contains product documentation and project foundations. It is **not yet a deployable application**. Frontend, backend, authentication, payments, staff tooling, and production integrations must be implemented and tested before launch.

## Development status

- [x] Public project repository created
- [x] Product principles and initial scope documented
- [x] Security baseline documented
- [ ] UX and visual system implemented
- [ ] Customer dashboard and case workflow implemented
- [ ] Staff workspace and role-based access control implemented
- [ ] Admin Command Center implemented
- [ ] Secure backend, database, and audit logging implemented
- [ ] Payment provider integration and webhook verification implemented
- [ ] Privacy, accessibility, and security testing completed
- [ ] Production deployment and monitoring configured

See [CHANGELOG.md](CHANGELOG.md) for repository updates.

## Before contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [security/SECURITY.md](security/SECURITY.md). Never commit secrets, real customer case data, screenshots containing personal information, or credentials.

## Disclaimer

AccountAid provides guidance and administrative assistance only. Customers must use the official recovery channels of the relevant platform. AccountAid does not request or need passwords, MFA codes, backup codes, cookies, or tokens. Nothing in this repository should be interpreted as a promise of account restoration or as legal, financial, or cybersecurity incident-response advice.
