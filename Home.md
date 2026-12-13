# ToolRent Research & Architecture Wiki

## Research Question
How do spatial indexing and booking-overlap constraints affect query latency and correctness in a local peer-to-peer tool-sharing platform?

## Architecture Overview
- **Core Stack:** Python, SQLite (`users`, `tools`, `bookings`), and `pytest`
- **Governance:** Test-driven development, `<issue-number>-<slug>` branches, `AGENT-LOG.md` audit trail, and `--no-ff` merges

## Milestones
- **M1:** Scope, Setup & Architecture (Complete)
- **M2:** Working Core Pipeline (Active — Issue #3: Tool CRUD & spatial search)
- **M3:** Rental Flow & First Measurements
- **M4:** Experiments, Edge Cases & Sandbox
- **M5:** LaTeX Paper & Final Audit

## Planned Wiki Pages
- [[Architecture-and-Schema]]
- [[Spatial-Search-Design]]
- [[Experiment-Logs]]
