# PMS aggregator assessment

Last updated: 10 Dec 2026 · Live doc: https://claude.ai/artifact/NZLAjdwDwc2Vhq3AQV3EaK

## Summary

Build it, but not as a generic global PMS API. Build a unified PMS platform for Southeast Asian hotels and villas: one API, real-time process monitoring, and an AI agent layer (MCP) across every connected PMS.

- **Idea:** one integration that connects to many property management systems (PMS), normalises their data and events, and exposes them through a single API and a single MCP server.
- **Verdict:** a global unified hotel API is already crowded (Hapi, Impala, Unified.to, plus each PMS's own marketplace). The open gap is regional coverage, deep monitoring and AI-agent access. Only Apaleo and Guesty ship an official data MCP server today.
- **Wedge:** SEA and Indonesia independent hotels, villas and the hotel-tech vendors that serve them. Start with API-open providers (Apaleo, Mews, Cloudbeds, Guesty, Hostaway), then add eZee for local coverage.
- **Critical path:** partner access, not code. Cloudbeds production, Mews certification, Oracle OHIP and Duetto all need approval that takes weeks to months.
- **Duetto is a revenue management system (RMS), not a PMS.** It sits beside the platform: it consumes PMS data and pushes rates back.

## Market

The category is growing and fragmented. Most PMS vendors are hard to integrate with, which is the opportunity.

**Size (directional; research firms disagree widely)**

- Hotel PMS software, 2026: about $1.7B on a narrow definition ([Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/hospitality-property-management-software-market)) to about $4.1B on a broad one ([GM Insights](https://www.gminsights.com/industry-analysis/hotel-property-management-system-market)), growing 7 to 9% a year.
- Hospitality API connectivity: about $3.8B in 2025, forecast $10.2B by 2034 ([Dataintelo](https://dataintelo.com/report/hospitality-api-connectivity-market)). This is the category the platform sits in.
- Of 343 PMS vendors audited in 2026, only 24 (7%) publish fully self-serve API docs ([Hospitality Net, 2026 PMS API study](https://www.hospitalitynet.org/news/4134549/the-2026-pms-api-study)).

**Competitors**

| Player | Type | Position |
| --- | --- | --- |
| [Unified.to](https://unified.to/blog/best_unified_api_for_property_management_integrations_in_2026) | Horizontal unified API | 34 hotel and vacation-rental PMS integrations; read/write depth varies by system |
| [Hapi](https://hoteltech.review/hotel-api-integration-platforms-2026) | Hospitality middleware | PMS-agnostic, claims 100+ systems, enterprise chains |
| Impala | Universal hotel PMS API | Sells to PMS vendors and their partners |
| Mews, Cloudbeds, Oracle OHIP marketplaces | Vendor-owned | "Integrate with us once"; locked to one PMS |

**Segments**

1. **SEA and Indonesia independent hotels and villas (primary).** Global aggregators cover the big Western PMSs. Regional PMSs are poorly covered. Indonesia is projected to become Southeast Asia's largest travel market in 2026, after $17.7B gross bookings in 2025 ([PhocusWire](https://www.phocuswire.com/news/online/indonesia-set-overtake-thailand-southeast-asias-largest-travel-market)).
2. **Vacation rentals and villas.** Run on Guesty, Hostaway, Lodgify and similar. APIs are open but each differs.
3. **Hotel-tech vendors (B2B2B).** AI concierge, upsell, messaging and accounting tools that need PMS coverage fast.
4. **Mid-size groups with mixed PMSs.** One reporting and operations layer across properties on different systems.

Open question: which PMSs Indonesian properties actually run. No reliable share data was found; this needs field interviews.

## Provider matrix

Apaleo, Mews, Cloudbeds, Guesty and Hostaway can be integrated within weeks; Oracle OHIP and Duetto need months and a commercial agreement.

| Provider | Type | API and auth | Event push | Official MCP | Access gate |
| --- | --- | --- | --- | --- | --- |
| [Apaleo](https://apaleo.dev/guides/webhook/overview.html) | Hotel PMS | REST, OAuth2 | Webhooks by topic: reservations, units, folio, invoices | Yes, beta (about 230 tools, read and write) | Self-serve |
| [Mews](https://docs.mews.com/connector-api/events/wh-general) | Hotel PMS | Connector API, ClientToken + AccessToken | General Webhooks + WebSockets | No (community only) | Demo open; certification for production |
| [Cloudbeds](https://developers.cloudbeds.com/docs/webhooks-1) | Hotel PMS | REST, OAuth2 or API key | Webhooks per property, reservation status events | Docs only, no data | Partner approval for production |
| [Oracle OPERA Cloud (OHIP)](https://docs.oracle.com/en/industries/hospitality/integration-platform/stmig/c_ohip_streaming_api_overview.htm) | Enterprise PMS | REST | Streaming API (WebSocket + GraphQL), 7-day replay | None found | Environment-owner approval + Oracle Professional Services |
| [Guesty](https://open-api-docs.guesty.com/docs/webhooks) | Vacation rental PMS | REST, OAuth2, 15 requests/s | Signed webhooks: reservations, messages, calendar | Yes, early beta | Open API |
| [Hostaway](https://hookdeck.com/webhooks/platforms/guide-to-hostaway-webhooks-features-and-best-practices) | Vacation rental PMS | REST | Unified webhook (unsigned; Basic auth + IP allowlist) | No (third-party only) | Open API |
| [eZee Absolute (Yanolja Cloud)](https://supergood.ai/api-report-card/ezee-technosys) | Hotel PMS, strong in SEA | REST, property-scoped API key | Mostly polling | None found | Partner API key |
| Beds24, Hotelogix, Little Hotelier | Hotel PMS | To confirm | To confirm | None found | To confirm with vendor |
| [Duetto](https://providers.apievangelist.com/providers/duetto/) | Revenue management (not a PMS) | Partner-only, no public portal | Receives PMS data, pushes rates | None found | Commercial partnership |

MCP status comes from third-party roundups ([hotelier.tools](https://hotelier.tools/blog/what-is-mcp-server-hotels), [HostTools](https://hosttools.com/blog/short-term-rental-tools/vacation-rental-pms-mcp-server/)) and must be checked with each vendor.

## Process monitoring

No PMS emits an event for every process, so monitoring is a hybrid: webhooks where they exist, scheduled polling with snapshot diffs where they do not.

| Process | Push available | Fallback |
| --- | --- | --- |
| Reservation created / changed / cancelled | Apaleo, Mews, Cloudbeds, Guesty, Hostaway, OHIP | Poll eZee and unconfirmed PMSs |
| Check-in / check-out / no-show | Cloudbeds (status events), Mews, Apaleo, OHIP | Poll reservation status |
| Folio and payments | Apaleo (folio, invoices), OHIP | Poll folios after night audit |
| Rates and availability | Mews (WebSocket price updates), OHIP | Poll and diff ARI snapshots |
| Housekeeping / room status | Mews (WebSocket), OHIP | Poll; eZee exposes housekeeping over REST |
| Guest messages and tasks | Guesty, Hostaway | Not applicable to most hotel PMSs |

Each provider has a delivery weakness the platform must absorb:

- **Mews** discards a webhook after repeated failed attempts, and allows one General Webhook URL per integration.
- **Apaleo** may deliver duplicates; handlers must be idempotent.
- **Hostaway** does not sign requests; verify by Basic auth and its published IP list.
- **OHIP** streams are not throttled; buffer before writing to the database.

Reliability design: idempotency keys on every event, a dead-letter queue, a replay store, and a periodic reconciliation poll that catches anything missed. Each property gets a published coverage score showing which processes are real time, polled or unavailable.

## MCP and AI agent layer

One MCP server across every connected PMS is the main differentiator: most PMSs have no data MCP, and hotels want AI agents to act on their operations.

- **Build on vendor APIs, not vendor MCPs.** Adapters use each vendor's REST API, webhooks and streams. The MCP server sits on the platform's own canonical model, so every tool behaves the same whichever PMS is behind it.
- **MCP does not replace webhooks.** MCP is request/response. The event engine detects issues; an agent then investigates or acts through MCP tools.
- **Proposed tools:** `get_reservations`, `get_availability`, `update_rate`, `get_folio`, `set_room_status`, `list_alerts`. Resources: per-property snapshots.
- **Guardrails:** confirmation step on every write tool, per-property scopes, and a full audit log of agent actions. Write tools touch real money and real rooms.

## Product architecture

```mermaid
flowchart TB
    subgraph Clients
        A[Hotel-tech apps]
        B[Monitoring dashboard]
        C[AI agents]
    end
    subgraph Platform[pmsaggr platform]
        API[Unified REST API]
        MCP[MCP server]
        CORE[Canonical model and orchestrator]
        EV[Event engine<br/>webhooks, polling, dedupe, replay]
        TEN[Tenancy and credentials<br/>per-property tokens, scopes, audit log]
        AD1[Apaleo]
        AD2[Mews]
        AD3[Cloudbeds]
        AD4[Guesty, Hostaway]
        AD5[eZee]
    end
    V[Vendor systems: PMS APIs, webhooks, streams, plus Duetto RMS]
    A --> API
    B --> API
    C --> MCP
    API <--> CORE
    MCP <--> CORE
    CORE <--> EV
    CORE <--> TEN
    EV <--> AD1 & AD2 & AD3 & AD4 & AD5
    AD1 & AD2 & AD3 & AD4 & AD5 <--> V
```

Adapters translate each vendor into the canonical model; the event engine turns webhooks and polls into one stream; the REST API and MCP server expose the same model to apps, the dashboard and AI agents.

## Risks and open questions

The largest risk is partner access: without production approval from Cloudbeds and Mews, the platform cannot serve real hotels on those systems.

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Partner approval slow or refused | Launch delayed by months | Apply now; launch on self-serve providers first |
| PMS vendors ship their own MCP | Differentiator shrinks | Win on cross-PMS coverage, monitoring and SEA providers |
| Incumbents (Unified.to, Hapi) move into SEA | Price pressure | Go deeper on regional PMSs and local support |
| Write tools cause wrong rates or bookings | Financial and reputational loss | Confirmation, scopes, audit log, read-only launch |
| API changes and deprecations (Hostaway legacy webhooks end in 2027) | Broken adapters | Contract tests per adapter; changelog monitoring |
| Guest personal data across borders | Regulatory exposure under Indonesia's PDP law | Data residency choice, minimal storage, DPA per customer |

Open questions:

- [ ] Which PMSs do Indonesian hotels and villas actually run?
- [ ] Do Beds24, Hotelogix and Little Hotelier offer event APIs and partner access?
- [ ] Who pays first: hotels, groups or hotel-tech vendors?
- [ ] Pricing model: per property, per API call, or per connected PMS?

## Phased plan

```mermaid
flowchart TD
    P1["1. Validate (now)<br/>Interview 10 to 20 Indonesian hotels, villas and hotel-tech vendors<br/>Map which PMSs they run and which processes they need monitored; send partner applications"]
    G1{{"Gate: PMS shortlist confirmed and pilot properties committed"}}
    P2["2. Technical spike<br/>Apaleo and Mews demo adapters, event normaliser, monitoring dashboard<br/>Proves the hybrid push and poll model"]
    G2{{"Gate: events from both PMSs land in one stream, no loss in reconciliation"}}
    P3["3. MVP with pilots<br/>3 to 4 providers, unified API, read-only MCP server, alerting<br/>Runs on pilot properties"]
    G3{{"Gate: Cloudbeds and Mews production approval, pilots willing to pay"}}
    P4["4. Scale<br/>eZee and other SEA PMSs, MCP write tools with guardrails, self-serve onboarding<br/>Duetto partnership for the rate loop"]
    P1 --> G1 --> P2 --> G2 --> P3 --> G3 --> P4
```

Partner applications start in phase 1 and run in parallel, because approval is the longest lead time. Dates are set once interviews confirm the target PMSs.

## Sources

From web search summaries, December 2026; most market figures come from vendor blogs and paid-report summaries, so treat them as directional.

- [The 2026 PMS API study, Hospitality Net](https://www.hospitalitynet.org/news/4134549/the-2026-pms-api-study)
- [Hotel PMS market, Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/hospitality-property-management-software-market)
- [Hotel PMS market, GM Insights](https://www.gminsights.com/industry-analysis/hotel-property-management-system-market)
- [Hospitality API connectivity market, Dataintelo](https://dataintelo.com/report/hospitality-api-connectivity-market)
- [Best unified API for property management 2026, Unified.to](https://unified.to/blog/best_unified_api_for_property_management_integrations_in_2026)
- [Hotel API integration platforms 2026](https://hoteltech.review/hotel-api-integration-platforms-2026)
- [Indonesia set to overtake Thailand, PhocusWire](https://www.phocuswire.com/news/online/indonesia-set-overtake-thailand-southeast-asias-largest-travel-market)
- [Cloudbeds webhooks](https://developers.cloudbeds.com/docs/webhooks-1)
- [Mews General Webhooks](https://docs.mews.com/connector-api/events/wh-general)
- [Apaleo webhooks](https://apaleo.dev/guides/webhook/overview.html)
- [OHIP Streaming API overview](https://docs.oracle.com/en/industries/hospitality/integration-platform/stmig/c_ohip_streaming_api_overview.htm)
- [Guesty webhooks](https://open-api-docs.guesty.com/docs/webhooks)
- [Hostaway webhooks guide, Hookdeck](https://hookdeck.com/webhooks/platforms/guide-to-hostaway-webhooks-features-and-best-practices)
- [eZee API report card, Supergood](https://supergood.ai/api-report-card/ezee-technosys)
- [Duetto, API Evangelist](https://providers.apievangelist.com/providers/duetto/)
- [Duetto GameChanger on Cloudbeds](https://myfrontdesk.cloudbeds.com/hc/en-us/articles/41075456430747-Duetto-GameChanger-Everything-you-need-to-know)
- [Which PMS have an MCP server, hotelier.tools](https://hotelier.tools/blog/what-is-mcp-server-hotels)
- [Vacation rental PMS with an MCP server, HostTools](https://hosttools.com/blog/short-term-rental-tools/vacation-rental-pms-mcp-server/)
