# AccountAid — Product Overview

## 1. Product vision

AccountAid helps people understand and navigate account recovery after compromise, loss of access, suspicious activity, or account restrictions. The product should feel like a premium, calm, trustworthy support workspace—not a promise of instant recovery.

## 2. Visual direction

- Primary palette: deep charcoal `#171717`, dark charcoal `#202020`, graphite `#292929`.
- Accent palette: champagne gold `#C6A66B`, metallic gold `#D4AF70`, light gold `#E8D4A8`.
- Text: white `#FFFFFF`, soft white `#F3F1EC`, muted gray `#A6A6A6`.
- Use restrained glass surfaces, subtle gold borders and hover glow, clear typography, generous spacing, and crisp contrast.
- Avoid neon rainbow gradients, excessive motion, and visual effects that reduce readability.
- Support mobile layouts, keyboard navigation, visible focus states, and reduced-motion preferences.
- Optional UI sounds must be off by default or user-controlled, with a persistent mute setting. No autoplay music.

## 3. Public experience

Planned pages:

- Home and service explanation
- Pricing and package comparison
- Platform-specific recovery guides
- Knowledge base and FAQs
- Trust and security center
- Contact and help
- Community and system status

Platform guides must be independently written, accurate, dated, and linked to official support resources. Do not imply endorsement or affiliation.

## 4. Customer experience

### Account and dashboard

- Secure sign-in and account settings
- Overview of active and previous cases
- Case status, timeline, and next required action
- Private customer-to-support messaging
- Notifications and communication preferences
- Billing history, receipts, and refund request path
- Downloadable case summary where appropriate

### Case intake

Suggested issue categories:

- Account hacked or compromised
- Email or phone changed
- Password changed or reset unavailable
- Lost access to recovery email
- MFA or authenticator issue
- Locked or suspended account
- Suspicious activity
- Other access issue

Collect only the minimum case details required. Warn users before uploads and provide redaction guidance. Do not accept credential dumps or authentication secrets.

### Case lifecycle

Suggested states:

1. Submitted
2. Awaiting review
3. AI analysis
4. Specialist reviewing
5. Customer action required
6. Waiting on platform response
7. Completed
8. Closed

A status must reflect a real system event or staff action. Do not imply that AccountAid has contacted a platform unless that action actually occurred and is documented.

## 5. AI assistance

The assistant may:

- Help classify the issue and identify missing non-secret information.
- Find and explain official recovery routes.
- Create a practical checklist.
- Draft a clear support request or appeal for the customer to review.
- Explain how to organize and redact supporting evidence.
- Prepare a concise summary for a human specialist.

The assistant must not:

- Request, store, or process passwords, one-time codes, backup codes, session cookies, or authentication tokens.
- Claim to access platform internal systems or bypass security controls.
- Guarantee recovery or predict a platform's decision as certain.
- Invent platform policies, support responses, or case outcomes.

## 6. Specialist review

A specialist reviews the customer's non-secret case summary and provides practical next steps. The service is guidance, not privileged platform access. Staff should use official channels and must never ask customers to share authentication secrets.

## 7. Staff workspace

Planned roles:

- Owner
- Administrator
- Manager
- Recovery Specialist
- Support Agent
- Community Moderator

Capabilities should be granted by explicit permissions, not merely by hiding UI controls. Enforce authorization on the server for every protected action and record sensitive actions in an audit log.

Potential workspace features:

- Assigned, available, urgent, and overdue cases
- Claim, assign, and reassign workflows
- Customer messages and internal-only notes
- Case status updates and escalation
- Staff announcements and internal channels
- Working hours, availability, and leave
- Workload and response-time reporting
- Manager quality review and private feedback

## 8. Admin Command Center

A private operations area may include:

- Overview and date-range comparisons
- Revenue, transactions, refunds, and payment failures
- Recovery operations and case queues
- Staff operations and workload
- AI usage, latency, errors, and provider cost
- Customer support and escalations
- Website analytics from a real analytics provider
- Security events, audit logs, and system health
- CSV/PDF operational reports

Access must be enforced by the backend. Owner access is comprehensive; Administrator access is configurable; Manager access is limited to approved operational and staff reporting; other roles receive no access unless explicitly granted.

All metrics must come from real sources. Never display fabricated customers, revenue, traffic, uptime, staff activity, or recovery counts. Clearly label unavailable data.

## 9. Billing

Initial proposed one-time prices (USD):

- AI Assistance: $5.99
- Specialist Review: $24.99
- Priority Support add-on: $9.99
- Complete Premium Package: $34.98

The billing interface must disclose exactly what is included, whether an add-on is optional, and the refund policy before checkout. The backend must verify provider webhooks and payment status. Never trust a client-side success redirect as proof of payment.

Priority response targets must only be advertised if operational capacity supports them. No fee should be charged merely for linking a customer to a free official recovery form.

## 10. Privacy and security baseline

- Never collect passwords, MFA/OTP codes, backup codes, cookies, or tokens.
- Use least-privilege access and server-side authorization.
- Encrypt data in transit and at rest where supported.
- Keep secrets in managed environment variables or a secrets manager.
- Use short-lived sessions, secure cookies, rate limits, and abuse controls.
- Log security-relevant events without logging secrets or unnecessary personal data.
- Define evidence retention and deletion procedures before accepting uploads.
- Protect customer cases, messages, evidence, billing records, and admin pages from public indexing.
- Provide clear privacy disclosures, consent, and deletion request workflows.

See [../security/SECURITY.md](../security/SECURITY.md).

## 11. SEO and public content

- Unique page titles, descriptions, canonical URLs, and semantic headings.
- Crawlable internal links, descriptive URLs, optimized images, and useful alt text.
- Sitemap, robots.txt, Open Graph metadata, and breadcrumbs.
- Structured data only when it accurately describes visible page content.
- No fake reviews, ratings, authors, affiliations, or recovery statistics.
- No doorway pages, duplicated platform pages, or keyword stuffing.
- Keep private customer and staff areas inaccessible to search engines and unauthorized users. Robots directives alone are not access control.

SEO work improves technical readiness; it cannot guarantee indexing or a top Google ranking.

## 12. Launch gates

Do not launch paid customer workflows until authentication, authorization, payment verification, privacy notices, secure uploads, retention/deletion, incident handling, accessibility, and end-to-end testing are complete. Label unfinished features clearly.
