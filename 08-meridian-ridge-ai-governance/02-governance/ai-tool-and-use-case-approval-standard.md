# AI Tool and Use-Case Approval Standard

**Document ID:** MR-AI-STD-002  
**Version:** 0.1  
**Status:** Draft for simulated management review  
**Owner:** AI Governance Owner  
**Approval authority:** Executive Committee or delegated risk authority

## 1. Purpose

This standard sets the minimum review and approval steps before an employee or contractor uses an AI tool for Meridian Ridge business. Approval of a vendor or application does not automatically approve every model, feature, integration, account type, data category or use case.

## 2. Risk tiers

| Tier | Typical characteristics | Minimum approval path |
|---|---|---|
| Tier 1: Low | Public information; low-impact drafting or brainstorming; no confidential or personal information; no connected systems or material decisions | Business owner and AI Governance Owner |
| Tier 2: Moderate | Internal information; recurring team workflows; approved non-production coding; limited integration and defined human review | Business owner, AI Governance Owner and IT/Security; Privacy Lead if personal information may be involved |
| Tier 3: High | Client-confidential or personal information; sensitive information; broad integrations; agents with write/execute access; customer-facing outputs; significant effects on people or clients | Specialist privacy, security, legal/procurement and business review; Executive Committee or delegated risk authority |
| Prohibited by default | Credentials/secrets in prompts; unauthorised client information; unapproved processing of special personal information or children's information; uncontrolled autonomous high-impact decisions | Reject unless the proposal is demonstrably lawful and a formal exception is approved; no exception may override law or contract |

The highest applicable risk characteristic determines the tier. Do not average a severe risk down.

## 3. Required assessment

The requester must document:

1. Business problem, purpose, expected benefit and accountable owner.
2. Vendor, exact product, subscription, tenant, model and access channel.
3. Users, locations and roles.
4. Information submitted, retrieved, generated, stored and shared.
5. Data classification, personal-information categories and client restrictions.
6. Data locations, cross-border transfers, subprocessors and supplier processing roles.
7. Retention, deletion, model-training/product-improvement and abuse-monitoring terms.
8. Connectors, repositories, extensions, agents, MCP servers, API access and permissions.
9. Security architecture, MFA, access, logging and incident response.
10. Output validation, human oversight, affected parties and fallback process.
11. Risks, safeguards, residual-risk estimate and approval authority.
12. Review date, expiry date and exit/decommissioning plan.

## 4. Decision outcomes

- **Approved:** specified users, purpose, product, settings and data classes may proceed.
- **Approved with conditions:** conditions must be completed before use; assign owners and due dates.
- **Pilot only:** limited users, data and period; no production/client data unless specifically approved.
- **Rejected:** unacceptable risk, insufficient evidence, unlawful processing or missing authority.
- **Suspended:** existing approval is paused due to a change, incident, control failure or new information.
- **Retired:** use case or tool has ended; access and records are handled under the exit procedure.

## 5. Approval rules

- Tool review and use-case review must both be completed.
- High-risk cases require written specialist reviews and explicit risk-owner approval.
- Processing personal information requires review by the Information Officer/Privacy Lead before external AI processing.
- Client information requires confirmation of contractual authority and client instructions.
- AI agent permissions must be restricted to the approved scope; write and execute functions require explicit review.
- No requester may approve their own exception where practicable.
- A conditionally approved proposal must not proceed until pre-use conditions are evidenced.

## 6. Change triggers and reapproval

Reassessment is required when the vendor changes its terms, product tier, model routing, retention, data location, subprocessor, connector, agent capability or security settings; when the business purpose, data class, user group or affected parties change; or after a relevant incident.

## 7. Review periods

The following are proposed internal governance intervals, not statutory deadlines:
- Tier 1: at least annually.
- Tier 2: at least every six months.
- Tier 3: at least quarterly while active.
- All tiers: upon material change or relevant incident.

## 8. Required records

Retain the request, assessment, risk register reference, specialist reviews, supplier evidence, decision and conditions, approver, configuration evidence, expiry/review date and closure record.
