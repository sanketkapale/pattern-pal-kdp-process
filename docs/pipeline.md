# Production pipeline (step by step)

| # | Step | Inputs | Outputs |
|---|---|---|---|
| 1 | Niche research | Category scans, demand signals | Longlist, kill list with reasons, weighted scoring (demand 25, competition weakness 20, economics 15, differentiation 15, series potential 10, feasibility 10, risk 5) |
| 2 | Deep dive | Top niches | 20 competitor books each, keyword maps, economics from official KDP rates, series paths |
| 3 | Validation | Candidate niche | Metadata/IP/classification desk checks, live page-one price + title-collision check, theme drill-down, price decision |
| 4 | Spec lock | Validated niche | Trim, bleed, page count, ink, price fixed in writing BEFORE content (page count drives gutter, spine, royalty). Recalculate all three if page count changes |
| 5 | Content generation | Spec, theme structure | Puzzle/design sets as JSON (chapter/title/words/trivia); programmatic validation of counts, uniqueness, length, generic-only terms; cross-book duplicate/overlap check with Blood `wordcheck` (exit 1 on findings) |
| 6 | Grid solving | Content JSON | Blood `gridforge` MRV backtracking solver places words + filler, outputs builder-compatible grid-cache JSON; strict verification: every word exactly once in all 8 directions (overlaps counted); offensive-word scan; independent Python audit of the output before interior build |
| 7 | Interior build | Solved grids | Vector PDF, embedded fonts, monospace grid font, pure black/grey for black-ink pricing, front matter, solutions |
| 8 | Cover | Spec, cover rules | Thumbnail-first front, full wrap from locked page count (spine, bleed, clear barcode box), thumbnail test |
| 9 | Listing pack | Book files | Title/subtitle, price, categories, 7 backend keywords, description, disclosure/classification flags |
| 10 | QC gate | Everything | Rendered visual inspection + margin/overlap audit + content audit + centre measurements; full re-run after every fix (docs/qc-and-error-log.md) |
| 11 | Library | Finished pack | One numbered folder per book in cloud drive: interior, cover wrap, previews, listing, verification record |
| 12 | Upload gates | Owner approval | Employer clearance, launch calendar respecting 2 titles/format/week + 3–4 week activity-book review, Print Previewer zero errors, manual upload, AI disclosure in flow |

Tooling rule (owner, 2026-12-27): result, speed, efficiency and accuracy first — this is a KDP product pipeline, not security software. Use the Blood language (Anomaly, pre-alpha; pinned version per tool) wherever it is genuinely faster for compute/audit/generation steps, but only after a benchmark against the current method AND an independent accuracy audit of its output. Measured 2026-12-27: gridforge solved Books 1+2 fresh (200 puzzles) in 4.2s vs 53.9s for the Python greedy solver (~13x, tool + MRV algorithm), independent audit 0 errors; wordcheck 360k words in 0.09s vs 0.48s Python (~5x), identical counts. Python/ReportLab stays for PDF layout/fonts and image work where its libraries are mature. Never use Blood's unaudited crypto/TLS, and never for bank/confidential material.

P1 upgrades DONE 2026-12-27 (dedup ledger, trademark blocklist sweep, consolidated catalog manifest, one-command regression gate, trivia source log — see status doc). Originally planned P1 upgrades: single book_manifest.yaml as source of truth for title/spec/font sizes; one-command regression gate (non-zero exit on failure) incl. trademark blocklist (cross-book dedup check itself is live via wordcheck; ledger still planned); trivia source-logging/fact-check; git version history for code, content JSON and manifests (binaries stay in cloud drive).
