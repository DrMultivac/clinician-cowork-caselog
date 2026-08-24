# Staging Audit — 2026-08-24

Authenticated session, staging.app.cliniciancowork.com, note `1b331330` (Left Tibial Shaft IM Nailing, FINALIZED v1).

## Findings

1. **Finalize does not push to case log.** `/case-log` shows "0 cases logged" with four finalized notes in the sidebar. (CCW-4)
2. **Case log renders no columns.** No configuration, no ABOS mapping. Work-RVU card shows "—".
3. **RVU is a separate tab AND a separate agent request.** Finalized note: "No RVU grounded yet — ask the assistant." wRVU column all dashes. (CCW-5/9)
4. **Search ranking inverted.** `27759` (All): 39 NCCI PTP rows outrank the CPT; no wRVU anywhere.
5. **PFS (RVU) filter returns zero** for `27759`. (CCW-2)
6. **Latency pipeline.** Five-stage AI strip runs per query; skeletons displace results.
7. Prior (8/9): latency, no persistence, RVU lookup slow/inaccurate.

## Acceptance target (this repo's build)

Finalize = atomic push + same-frame RVU update; configurable ABOS/AJRR/Trauma columns; NL queries with printed latency; local-first search with exact code first and NCCI as chips.
