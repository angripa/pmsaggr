# pmsaggr PRD

Last updated: 11 Dec 2026 · Status: draft for review · Live doc: https://claude.ai/artifact/1jmsXbso7tGPzhJtDYgKdW

## Overview

pmsaggr is a unified hospitality data platform: one API, one event stream and one MCP server across many property management systems (PMS).

A hotel, villa operator or hotel-tech vendor connects their PMS once. pmsaggr normalises reservations, availability, rates, folios and room status into one canonical model, monitors every process in near real time, and lets software and AI agents read and act on that data through a single interface, whichever PMS sits behind it.

The first market is Southeast Asia, starting with Indonesia: independent hotels, villa operators and the hotel-tech vendors that serve them.

| Item | Value |
| --- | --- |
| Product | pmsaggr (working name) |
| Document status | Draft for review |
| Related | [Assessment](01-assessment.md), [System design](03-system-design.md), [Mockup](../mockup/) |

## Problem and why now

Every hotel-tech product must integrate PMS by PMS, and most PMSs make that slow: only 24 of 343 audited vendors (7%) publish fully self-serve API docs ([Hospitality Net, 2026](https://www.hospitalitynet.org/news/4134549/the-2026-pms-api-study)).

**Problems**

1. **Integration cost.** Each PMS has its own auth, data model, rate limits and partner process. A vendor serving 5 PMSs builds and maintains 5 integrations.
2. **No operational visibility.** Operators cannot see when a process breaks: a reservation stuck unconfirmed, a missed night audit, a webhook that silently stopped.
3. **Inconsistent events.** Some PMSs push webhooks, some stream, some only allow polling. Delivery guarantees differ: Mews discards failed webhooks, Apaleo can send duplicates, Hostaway does not sign requests.
4. **AI agents cannot reach PMS data.** Only Apaleo and Guesty ship an official data MCP server today. Hotels want agents that answer and act on operations.
5. **SEA is under-served.** Global aggregators focus on Western PMSs and enterprise chains. Regional PMSs and villa platforms common in Indonesia have thin coverage.

**Why now**

- Hospitality API connectivity is estimated at about $3.8B in 2025, growing to $10.2B by 2034 ([Dataintelo](https://dataintelo.com/report/hospitality-api-connectivity-market)).
- Indonesia is projected to become Southeast Asia's largest travel market in 2026 ([PhocusWire](https://www.phocuswire.com/news/online/indonesia-set-overtake-thailand-southeast-asias-largest-travel-market)).
- MCP has become the standard way to connect AI agents to systems, and the PMS market has not caught up.

## Goals and non-goals

The MVP proves one thing: a customer can connect two different PMSs and see, query and act on both through one API, one event stream and one MCP server.

**Goals**

1. One canonical model and REST API for reservations, availability, rates, folios, guests and room status.
2. One normalised event stream per tenant, with at-least-once delivery, deduplication and replay.
3. Process monitoring with alert rules and a published coverage score per property.
4. An MCP server exposing the same model to AI agents, read-only at launch, writes behind human approval later.
5. Self-serve onboarding: a customer connects a supported PMS without our engineers.
6. An internal admin portal for provider health, the dead-letter queue and tenant management.

**Non-goals (MVP)**

- Building a PMS, channel manager or booking engine.
- Distribution to OTAs (Booking.com, Airbnb, Expedia).
- Payments processing or holding guest card data.
- Revenue management. Duetto and other RMSs are integration partners, not features we rebuild.
- Enterprise PMSs needing heavy partner programs (Oracle OHIP) before product-market fit.

## Users and personas

Three buying personas and one internal user; the hotel-tech vendor is the primary buyer because one deal brings many properties.

| Persona | Who | Main need | How they use pmsaggr |
| --- | --- | --- | --- |
| Hotel-tech vendor (primary) | Builders of messaging, upsell, AI concierge, accounting and analytics tools | Reach many PMSs without building each integration | REST API, event stream, MCP server |
| Villa or hotel group | Operators running several properties, often on more than one PMS | One view of operations and early warning when something breaks | Dashboard, alerts, agent console |
| Independent hotel | Single property on a cloud PMS | Plug-in AI and monitoring without IT staff | Dashboard, agent console |
| Platform admin (internal) | pmsaggr operations and support | Keep integrations healthy and tenants unblocked | Admin portal |

## User stories

Each story maps to a requirement ID in the next section.

**Hotel-tech vendor**

- As a developer, I call one endpoint to list reservations for any connected property, whatever its PMS. (FR-1)
- As a developer, I subscribe once and receive `reservation.created`, `reservation.status_changed` and other events in one schema, with no duplicates. (FR-3)
- As a developer, I get a sandbox with sample properties so I can build before a real hotel connects. (FR-9)

**Villa or hotel group**

- As an operations manager, I connect my Guesty and Cloudbeds accounts myself in under 10 minutes. (FR-2)
- As an operations manager, I see every property's health on one dashboard and get alerted when a reservation is unconfirmed for more than 24 hours. (FR-5, FR-6)
- As an owner, I ask an AI agent why bookings are stuck and approve the fix it proposes. (FR-7, FR-8)
- As an owner, I give front-desk staff access to their own property only, so they never see other properties' guests. (FR-16)

**Platform admin**

- As support, I see which provider integration is failing and retry dead-lettered events. (FR-10)
- As support, I view a tenant's setup read-only, without seeing their guests' personal data. (FR-11)

## Functional requirements

Eleven P0 requirements define the MVP; P1 items ship during pilots; P2 waits for product-market fit.

| ID | Requirement | Acceptance criteria | Priority |
| --- | --- | --- | --- |
| FR-1 | Unified REST API | Reservations, availability, rates, folios, guests and room status readable through one versioned API for every supported PMS | P0 MVP must |
| FR-2 | Self-serve PMS connection | Customer connects a supported PMS (OAuth 2.0 or API key) without our help; first data visible within 10 minutes | P0 MVP must |
| FR-3 | Normalised event stream | Events delivered to customer webhooks in one schema, at least once, deduplicated, signed, replayable for 7 days | P0 MVP must |
| FR-4 | Sync engine | Initial backfill plus incremental sync; webhooks where the PMS supports them, polling with snapshot diff elsewhere; nightly reconciliation | P0 MVP must |
| FR-5 | Monitoring dashboard | Portfolio and property views, live event feed, coverage score per process (real time, polled, unavailable) | P0 MVP must |
| FR-6 | Built-in alert rules | At least: reservation unconfirmed over 24 h, night audit not seen, connection lost, event lag over threshold; notify by email and webhook | P0 MVP must |
| FR-7 | MCP server, read tools | `get_reservations`, `get_availability`, `get_folio`, `list_alerts` over the canonical model; per-tenant scoped keys | P0 MVP must |
| FR-8 | MCP write tools with approval | `update_rate`, `update_reservation_status`, `set_room_status`; each write needs human approval and is written to the audit log | P1 MVP should |
| FR-9 | Developer experience | Public API docs, sandbox tenant with sample properties, API key management | P0 MVP must |
| FR-10 | Admin portal | Provider health, dead-letter queue with retry, reconciliation status | P0 MVP must |
| FR-11 | Tenant administration | Tenant list, plans, read-only view-as-tenant with guest personal data masked, suspend | P1 MVP should |
| FR-12 | Usage metering and billing | API calls, events and connected properties metered per tenant; invoices per plan | P1 MVP should |
| FR-13 | MVP providers | Apaleo, Mews, Cloudbeds, Guesty, Hostaway | P0 MVP must |
| FR-14 | SEA providers | eZee Absolute, then Beds24, Hotelogix, Little Hotelier after access is confirmed | P1 MVP should |
| FR-15 | RMS rate loop | Feed PMS data to Duetto and other RMSs; write their rate decisions back to the PMS | P2 Later |
| FR-16 | Property-level access | Owner invites people and gives each a role (Owner, Manager, Front desk, Viewer) and a set of properties; every screen, API key, alert and assistant answer is limited to those properties; only Owner and Manager approve assistant changes | P0 MVP must |

## Non-functional requirements

These are MVP targets to be confirmed against pilot traffic.

| Area | Requirement |
| --- | --- |
| Availability | API and event delivery 99.9% monthly |
| Event latency | p95 under 60 s from PMS push to customer webhook; polled processes within one poll interval |
| Delivery | At least once, idempotency key on every event, 7-day replay, zero loss after nightly reconciliation |
| Scale | 1,000 properties and 5M events/day without re-architecture |
| Rate limits | Respect every provider's limits per tenant credential (Guesty 15 requests/s); queue and back off, never drop |
| Security | Tenant and property isolation on every query; PMS credentials encrypted with a KMS key; signed outbound webhooks; SSO and MFA for admins |
| Privacy | Indonesia PDP law compliance; data stored in-region (Jakarta); guest personal data minimised and masked for support |
| Auditability | Every admin action and every agent write logged immutably with actor, input and result |
| Operability | Per-provider dashboards, alerts on success rate and lag, runbooks for each provider |

## Success metrics

The MVP succeeds when pilots pay and integrations stay healthy without engineering effort per customer. Targets below are proposals for the pilot phase.

| Metric | Target | Why it matters |
| --- | --- | --- |
| Paying pilot tenants | 5 | Proves willingness to pay |
| Connected properties | 100 | Proves the vendor channel scales |
| Time to first data after connecting | Under 10 minutes | Proves self-serve onboarding |
| Event delivery success | 99.9% | Core promise of the product |
| Alerts acted on | Over 50% | Proves monitoring is useful, not noise |
| Weekly active MCP clients | 10 | Proves the agent layer has demand |
| Support tickets per 10 properties per month | Under 1 | Proves integrations run without hand-holding |

## Release plan

```mermaid
flowchart TD
    M0["M0 Discovery · Jan 2027<br/>Interview 10 to 20 properties and vendors; confirm PMS list and pricing<br/>Send Cloudbeds, Mews, Guesty, Hostaway and eZee partner applications"]
    G1{{"Gate: 3 pilot letters of intent"}}
    M1["M1 Foundation · Feb to Mar 2027<br/>Core platform, Apaleo and Guesty adapters, event pipeline, REST API v0, sandbox<br/>FR-1, FR-3, FR-4, FR-9"]
    G2{{"Gate: events from 2 PMSs in one stream, no loss after reconciliation"}}
    M2["M2 Private beta · Apr to Jun 2027<br/>Mews, Cloudbeds, Hostaway; dashboard, alerts, MCP read tools, admin portal<br/>5 pilot tenants · FR-2, FR-5, FR-6, FR-7, FR-10, FR-13, FR-16"]
    G3{{"Gate: 5 paying pilots and 99.9% delivery for 30 days"}}
    M3["M3 General availability · Jul 2027<br/>Self-serve onboarding, billing, MCP write tools with approval, eZee adapter<br/>FR-8, FR-11, FR-12, FR-14"]
    M0 --> G1 --> M1 --> G2 --> M2 --> G3 --> M3
```

Dates are proposals for a small team and move with partner approval; a gate not met holds the next phase.

## Risks, assumptions and dependencies

Partner access is the critical dependency; everything else is within our control.

| Type | Item | Mitigation or check |
| --- | --- | --- |
| Dependency | Cloudbeds partner approval and Mews certification for production | Apply in phase 1; launch on Apaleo, Guesty and Hostaway first |
| Dependency | eZee partner API key access | Contact Yanolja Cloud early |
| Risk | PMS vendors ship their own MCP servers | Differentiate on cross-PMS coverage, monitoring and SEA providers |
| Risk | Incumbent aggregators (Unified.to, Hapi) target SEA | Go deeper on regional PMSs and local support |
| Risk | Agent write causes a wrong rate or booking | Read-only launch; human approval, scopes and audit log for writes |
| Risk | Vendor API changes (Hostaway legacy webhooks end in 2027) | Contract tests per adapter; vendor changelog monitoring |
| Assumption | Vendors will pay per connected property | Validate in pilot interviews |
| Assumption | Indonesian properties mainly run cloud PMSs with APIs | Validate with 10 to 20 interviews |

## Open questions

- [ ] First wedge: villa operators (open APIs, faster) or hotels?
- [ ] Pricing: per connected property, per API call, or tiered plans?
- [ ] Which PMSs do Indonesian properties actually run?
- [ ] Do Beds24, Hotelogix and Little Hotelier offer event APIs and partner access?
- [ ] Final product name.
