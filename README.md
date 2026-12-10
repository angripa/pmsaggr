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
| Source | PNG | Screen |
| --- | --- | --- |
| `mockup/Main.dc.html` | [png](mockup/png/Main.png) | Customer: overview |
| `mockup/Property.dc.html` | [png](mockup/png/Property.png) | Customer: property detail |
| `mockup/Agent.dc.html` | [png](mockup/png/Agent.png) | Customer: assistant |
| `mockup/Connect.dc.html` | [png](mockup/png/Connect.png) | Customer: connect a system |
| `mockup/Team.dc.html` | [png](mockup/png/Team.png) | Customer: team and access (per-property permissions) |
| `mockup/AdminOverview.dc.html` | [png](mockup/png/AdminOverview.png) | Admin: platform health |
| `mockup/AdminTenants.dc.html` | [png](mockup/png/AdminTenants.png) | Admin: tenants |

Live canvas: https://claude.ai/artifact/1JyTCfGRFomPWnCksCyHnz. The `.dc.html` files use the canvas runtime (`support.js`), so open them through the canvas or look at the PNGs.
