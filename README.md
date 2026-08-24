# Clinician Cowork — Case Log, RVU Account & Instant Search

Product package: succinct PRD + fully functional single-file mockup, built from the
2026-08-05 feedback bundle (Drive) and a 2026-08-24 authenticated staging audit.

| File | What it is |
|---|---|
| `PRD.md` | Succinct PRD — F1–F7 requirements, dependencies (AMA CPT license), release plan |
| `index.html` | Fully functional mockup — open directly in a browser, zero dependencies |
| `STAGING-AUDIT.md` | Receipts: what staging does today, screenshot-verified |
| `design-dna.json` | Design profile extracted from the live staging build |
| `netlify.toml` | Netlify deploy config |

Live demo: https://clinician-cowork-caselog-hub.netlify.app

Try: paste a note on the home screen (+ loads a sample), finalize it, ask the
log "wRVU by month", search "nonunion" or 27759 under the PFS (RVU) filter.

Demo data: 30 seeded cases; RVU values illustrative pending PPRRVU26 load.
CPT descriptors demo-only — production renders licensed AMA text.
