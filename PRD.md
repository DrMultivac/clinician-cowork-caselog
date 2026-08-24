# PRD — Case Log, RVU Account & Instant Code Search

**Clinician Cowork** · Author: C. Peán · 2026-08-24 · v1.0
Companion docs: `00-TICKETS` (CCW-2, -4, -5, -8, -9), `03-Case-Log-Schema`, `05-Data-Sources-&-Licensing` (Drive: 2026-08-05 feedback bundle) · Staging audit receipts: 2026-08-24, below.

---

## 1. Why now

The note is the capture surface; the case log is the asset. Today the product ends at the note: a surgeon finalizes an op note and nothing compounds. Verified on staging 2026-08-24 (authenticated session, note `1b331330`):

1. **Finalized notes do not reach the case log.** `/case-log` shows *0 cases logged* while four finalized notes sit in the sidebar. The empty state promises "finalize an op note and it will appear here automatically" — that pipeline does not fire.
2. **The case log renders no columns** and has no column configuration, no ABOS mapping, no query capability beyond a procedure/region text box.
3. **RVUs live in a separate tab and a separate agent request.** On a *finalized* note, the RVU tab reads "No RVU grounded yet — ask the assistant." The wRVU column in Codes is all dashes. There is no persistent RVU total anywhere in the app.
4. **RVU search is non-functional for its core question.** Query `27759` under the PFS (RVU) filter → **0 results**. Under All, 39 NCCI PTP rows ("More extensive procedure") outrank the CPT record; no wRVU is displayed in any detail pane. The 5-stage AI pipeline (Local DB → GPT web → Claude web → Deep dataset → Review) adds 30–60 s of masking latency (CCW-2).
5. **No persistence, high latency** (8/9 feedback): answered clarifications are lost between sessions.

## 2. Product principle

**One dictation. One capture. Many outputs.** Writing (or ambiently capturing) an op note *is* logging a case, *is* accruing RVUs, *is* filling the registry row. No re-entry, ever. Deterministic data (codes, descriptors, RVUs) comes from local, versioned tables in milliseconds; the model is reserved for extraction and scenario questions, never for values.

## 3. Goals / Non-goals

**Goals (v1):** finalize→log auto-push · queryable log ("how many of X have I done?") · configurable columns with ABOS/AJRR/Trauma template layers · persistent RVU account in the header · instant (<300 ms p95) local code/RVU search that ranks the answer first · paste + ambient capture into the same pipeline · durable persistence.
**Non-goals (v1):** PROMs (242/336 AJRR fields — patient-side workflow, v2 RevelAi bridge) · EHR write-back · certified DRG grouper · multi-surgeon group analytics.

## 4. Requirements

### F1 — Finalize → Case Log (CCW-4)
- FINALIZED transition **must** create a case-log row atomically; failure blocks finalize with a named reason. "Push to case log" is also a primary action on the note header pre-finalize.
- Row fields populate per schema `03`: DERIVED (codes, wRVU, laterality, region) from the coding engine; AUTO (age, sex, initials) from extraction with confidence; SYSTEM (facility, surgeon, date) from profile; ASK via tap-cards.
- **AUTO vs surgeon-CONFIRMED values are visually distinct everywhere.** Registry-bound fields are never silently committed (hard rule from `03`). Row carries a `needs_review` state until confirmed.
- **Accept:** finalizing the repro note yields a visible row in ≤2 s with CPT, wRVU, laterality, region populated; deleting the note archives (not deletes) the row.

### F2 — Queryable case log
- One query bar, two modes, same box:
  - **Structured instant**: full-text + faceted filters (date range, CPT, region, laterality, facility, approach, complication, tags) evaluated client-side over the surgeon's log, <200 ms.
  - **Natural language**: "how many hemiarthroplasties have I done this year?", "wRVU this month", "complication rate for TKA" → deterministic parse to count/sum/rate + the filtered rows *as the receipt*. Parser handles procedure synonyms (hemi ↔ 27236 ↔ hip hemiarthroplasty), CPT literals, time windows, and metrics (count · wRVU · rate). Unparseable queries fall through to the agent, clearly labeled, without blocking the instant path.
- Saved views (name + columns + filters + sort) persist per user.
- **Accept:** the seven canonical queries in the test panel each return a numeric answer card + matching rows in <300 ms, no model call.

### F3 — Configurable columns + ABOS mapping (CCW-4, schema `03`)
- Column set = **Core (18) + additive template layers**: ABOS Scribe (14), AJRR Procedure (~41 surgical core), Trauma (26), Custom (user-defined). Layer toggles in a column drawer; per-column show/hide; drag order; persisted.
- **ABOS Scribe view is a first-class preset**: one click renders the exact 14-column scribe layout (initials not names; MRN masked to last 4; Description of Operation hard-capped at 100 chars with live counter, no patient history; explicit Complications yes/no, never blank).
- **Consecutive-case guard:** warn when an OR day has finalized notes but unlogged cases (ABOS requires every consecutive case as primary surgeon).
- Export: CSV, XLSX, **ABOS Scribe layout**, **AJRR Procedure-module layout** — exports emit only confirmed values; unconfirmed fields export blank with a manifest of gaps.
- **Accept:** switching Core → ABOS Scribe reorders/renames columns to the ABOS sheet 1:1; export opens in Excel matching the ABOS sample sheet column-for-column.

### F4 — RVU account in the header
- Persistent header widget on **every** screen: `MTD wRVU · YTD wRVU · est. $ (QP/non-QP)`. Click → popover: today/month/year, monthly sparkline, top CPTs, payer-mix note. No navigation, no agent call — reads the same store as the log.
- Dollar estimates use **CY2026 dual conversion factors ($33.57 QP / $33.40 non-QP)** pinned to date of service; both shown until the user sets QP status (CCW-9). Label as Medicare-only, MPPR applied.
- **Accept:** logging a case updates the header total in the same frame; figures reconcile exactly with the log's sum.

### F5 — Instant, accurate code & RVU search (CCW-2, CCW-9)
- **Local-first**: CPT (licensed), ICD-10-CM/PCS FY2026, PPRRVU26 (both -QP and -nonQP files), NCCI PTP/MUE, loaded as versioned local tables. Keystroke → results <100 ms p50 / <300 ms p95. CI smoke test: `27236, 27447, 27130, 27759, S72.032A, 0SRS0J9, "total knee", "hemiarthroplasty"` must all return non-zero; build fails otherwise.
- **Ranking is the product:** exact CPT/ICD code match pinned first; then descriptor matches; **NCCI and reference records are attributes on the code's detail panel, never competing result rows.** (Staging inverts this today.)
- Detail pane answers the whole question in one place: descriptor · wRVU · total facility/non-facility RVU · global period · $ at both CFs · MPPR flag · NCCI edits · MUE — each value with a provenance badge (source file, vintage, tier A/B/C) and click-to-copy.
- AI + web is a **fallback for scenario queries only** ("codes for total knee with revision?"), one merged loading state, never rendered as "no results" while in flight.
- **Descriptors are always table lookups, never model-generated** (CCW-1). License secured — the licensed descriptor set loads as a local table; a lookup miss is a build failure, not a UI state.
- **Accept:** typing `27759` shows the CPT record first with wRVU and $ in <300 ms; PFS filter returns the RVU row; zero NCCI rows above the code.

### F6 — Capture: paste and ambient (CCW-8)
- **Paste path (v1.0):** pasting an op note (or EHR text) into the composer runs the same extraction → codes → case-log pipeline as dictation. Nothing about logging requires dictation.
- **Ambient path (v1.1):** continuous background session, survives screen lock; streaming transcript with **live structured extraction** — fields visibly populate as you operate/speak; later statements supersede earlier (visible in Diff); "next case" segmentation; offline capture with deferred upload; phone-first.
- **Accept:** paste of the exemplar hemi dictation produces a draft note + a pre-populated case-log candidate with ≥12 of the 18 Core fields grounded, each marked AUTO with confidence.

### F7 — Persistence & latency (8/9 feedback)
- Every answered tap-card, note version, and log row survives session end and device switch. Interactive p95 <300 ms for local operations; any operation >1 s shows determinate progress; the agent never blocks deterministic UI.

## 5. Dependencies & risks

| Item | Owner | Note |
|---|---|---|
| **AMA CPT distribution license** | CEO | **SECURED.** Load the licensed descriptor set as a local table at build time. Descriptors remain table lookups, never model-generated — a wrong descriptor is a compliance event. |
| PPRRVU26 -QP/-nonQP load | Eng | Free from CMS; kills the tier-C web-mirror RVUs. |
| NCCI/MUE quarterly refresh | Eng | Versioned; vintage pinned to date of service. |
| PHI at rest (MRN) | Eng | Encrypt; masked display; exports initials-only for ABOS. |

## 6. Success metrics

Activation: % of finalized notes producing a confirmed log row (target >90%). Retention: weekly log opens per active surgeon; cases at 90 days (>50 = switching cost). Trust: code-search zero-result rate <2%; descriptor-lookup misses = 0 for licensed sets. Speed: search p95 <300 ms; NL query p95 <300 ms. Revenue: ABOS Part II candidates converting to annual plans (deadline-driven willingness to pay).

## 7. Release plan

- **R1 (Sprint 1–2):** F5 search fix + ranking + local RVU tables; F4 header account; F7 persistence. *(Trust + visibility)*
- **R2 (Sprint 3–4):** F1 finalize→log; F2 query bar; F3 columns/ABOS/exports. *(The asset)*
- **R3 (Sprint 5+):** F6 ambient; implant barcode SCAN; AJRR export hardening. *(The surface)*

## 8. Reference mockup

Interactive mockup implementing F1–F5 ships with this PRD (single-file, seeded with 30 demo cases; RVU values illustrative pending PPRRVU26 load). Use it as the acceptance target for layout, ranking, latency feel, and the AUTO/CONFIRMED interaction grammar.
