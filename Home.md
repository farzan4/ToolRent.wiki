# ToolRent Research & Architecture Wiki

## Research Question
How do spatial indexing and booking-overlap constraints affect query latency and correctness in a local peer-to-peer tool-sharing platform?

## Architecture Overview
- **Core Stack:** Python, FastAPI, SQLite (`users`, `tools`, `bookings`), and `pytest`
- **Governance:** Test-driven development, `<issue-number>-<slug>` branches, `AGENT-LOG.md` audit trail, and `--no-ff` merges

## Milestones
- **M1:** Scope, Setup & Architecture (Complete)
- **M2:** Working Core Pipeline (Complete)
- **M3:** Rental Flow & First Measurements (Complete)
- **M4:** Experiments, Edge Cases & Sandbox (Complete — see [[Results]] and [[Log]])
- **M5:** LaTeX Paper & Final Audit (Next)

## Wiki Pages
- [[Results]] — Empirical benchmarks, spatial scaling sweeps, and parity verification
- [[Log]] — Dated weekly progress log and milestone updates
