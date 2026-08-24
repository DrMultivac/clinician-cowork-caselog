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

## 4. Requirements (summary — full acceptance criteria in repo history / outputs)

- **F1** Finalize → case-log row, atomically; AUTO vs CONFIRMED grammar; needs_review until confirmed.
- **F2** One query bar: structured instant filters + deterministic NL parse (count/wRVU/rate, synonyms, time windows), rows as receipt, <300 ms.
- **F3** Core (18) + ABOS (14) + AJRR surgical core (incl. implant vendor/type, Cat/Lot SCAN) + Trauma (26) layers; tag CRUD; ABOS scribe export + CSV download.
- **F4** Persistent header RVU account (MTD/YTD, dual CY2026 CF).
- **F5** Local-first search: exact code first, wRVU + $ in detail, NCCI as attributes, concept synonyms (nonunion/malunion/pseudarthrosis), CI smoke test, descriptors never generated.
- **F6** Paste + ambient capture feed the same pipeline; live extraction with confidence.
- **F7** Durable persistence; local p95 <300 ms.

## 5. Dependencies

AMA CPT distribution license (CEO — gating); PPRRVU26 -QP/-nonQP; NCCI/MUE quarterly; PHI encryption for MRN.

## 6. Reference build

Live: https://clinician-cowork-caselog-hub.netlify.app . This repo's index.html is the same build.
