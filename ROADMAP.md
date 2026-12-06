# Ladcemas — Living roadmap

**Reviewed:** 2026-12-06. Directional snapshot, not a delivery promise or authorization to execute. GitHub issues track actionable work; newer approved decisions supersede older proposals. Verify branch and implementation evidence before claiming completion.

## Responsibility

Lightweight application launcher and optional operator lifecycle controls. Aggregare owns declarative deployment; Ladcemas presents installed applications and may expose explicitly authorized controls.

## Current state

Ladcemas-Lite read-only Flask launcher is the working first slice; lifecycle controls and cross-host management are future work.

## Next direction

Preserve launcher and consider favicon polish (#7); specify optional runtime controls (#2, #5); defer multi-host administration and shared alarm dispatch (#3, #4) pending demonstrated need. Do not duplicate inference scheduling or Redless execution.

## Open issue references

- [#7 — Enhancement: Show application favicons in Ladcemas-Lite launcher](https://github.com/azwarners/Ladcemas/issues/7)
- [#6 — Phase 0.5 (MVP): Ladcemas-Lite — Flask launcher from Aggregare deployment report](https://github.com/azwarners/Ladcemas/issues/6)
- [#5 — Phase 2: Extend the Aggregare launcher with optional application controls](https://github.com/azwarners/Ladcemas/issues/5)
- [#4 — Phase 4 (deferred): Reassess need for cross-stack alarm dispatch](https://github.com/azwarners/Ladcemas/issues/4)
- [#3 — Phase 3 (deferred): Optional authenticated multi-host administration](https://github.com/azwarners/Ladcemas/issues/3)
- [#2 — Phase 1: Define optional CLI/API application and model runtime controls](https://github.com/azwarners/Ladcemas/issues/2)
- [#1 — Ladcemas blueprint: lightweight Aggregare launcher and optional controls](https://github.com/azwarners/Ladcemas/issues/1)

## Maintenance

Update this overview when ownership, implementation status or direction changes. Keep the README concise, preserve detailed design documents, and mark superseded plans rather than silently treating them as current.
