# pmsaggr

Unified PMS platform: one API, one event stream and one MCP server across many property management systems. First market: Indonesia and Southeast Asia.

## Documents

| File | What it is |
| --- | --- |
| [docs/01-assessment.md](docs/01-assessment.md) | Market, competitors, provider matrix, monitoring and MCP assessment |
| [docs/02-prd.md](docs/02-prd.md) | Product requirements: problem, goals, personas, requirements, metrics, release plan |
| [docs/03-system-design.md](docs/03-system-design.md) | Architecture, stack, services, orchestration, data model, security, infrastructure |
| [DESIGN.md](DESIGN.md) | Visual design reference used for the mockup |
| [mockup/](mockup/) | UI mockup source (customer app and admin portal screens) |

Each doc has a live, editable copy on claude.ai (link at the top of each file). Diagrams in these files are Mermaid and render on GitHub.

## Mockup screens

| File | Screen |
| --- | --- |
| `mockup/Main.dc.html` | Portfolio dashboard |
| `mockup/Property.dc.html` | Property detail |
| `mockup/Agent.dc.html` | AI agent console (MCP) |
| `mockup/AdminOverview.dc.html` | Admin: platform health |
| `mockup/AdminTenants.dc.html` | Admin: tenants |

Live canvas: https://claude.ai/artifact/1JyTCfGRFomPWnCksCyHnz. The `.dc.html` files use the canvas runtime (`support.js`), so open them through the canvas rather than directly in a browser.
