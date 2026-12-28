# Status and next steps (2026-12-26)

## Status
- Book 1 *When We Were Young* (70s & 80s word search, 100 puzzles, 156pp, $14.99/£11.99): pack finished, audited.
- Book 2 *Classic TV & Movies* (word search, 100 puzzles, 156pp, $14.99/£11.99): pack finished, cover final.
- Book 3 *Cozy Gothic Mystery Mosaics* (60 colour-by-number reveals, 136pp, $12.99/£9.99): pack finished.
- None published, no money spent. Proof/upload/publication each need owner approval.

## Roadmap (from external-audit verdict, 2026-12-26)
- P0 before upload: employer outside-work clearance decision; launch calendar respecting 2 titles/format/week create+submit cap and 3–4 week activity-book review; manual Amazon screenshot check (autocomplete, BSRs, 1–3 star reviews); pricing decision ($12.99 intro royalty $4.14 vs $14.99 $5.34 — needs +29% sales to break even).
- P1 before Book 4: cross-book dedup ledger + fix worst repeats (measured overlap 359 words = 30.8% of Book 2 unique; APPLAUSE x14 in Book 2); trademark regex/blocklist sweep; trivia source-log + fact-check (or memory prompts); single book_manifest.yaml; one-command regression gate; git for code/content/manifests.
- P2 post-launch: A+ Content interior showcases; compliant unconditioned ARC outreach (no incentivised/swap/family reviews; Vine unavailable for KDP print); 12 Jan 2027 re-check; evaluate true 16pt Large Print edition (206pp, ~$4.49 royalty — separate title, eats a weekly slot); decide on DataForSEO $50 deposit.

## Pipeline cleared 2026-12-27
P1 items done: dedup ledger (3,600 entries, 2,232 unique; legacy cross-book
overlap 362 normalized recorded), trademark sweep (109 hard terms, 0 hits;
11 review-tier generic terms, descriptive context), consolidated catalog
manifest, one-command regression gate (`pipeline_gate.py`, PASS exit 0,
candidate-overlap rejection negative-tested), trivia source log (200 rows).
Remaining gated on owner: DataForSEO $50, Book 4 pick / 2-per-week cadence
start.

## Trivia fact-check + upload prep 2026-12-27 (evening)
Book 1 trivia fact-check done: 100 checked, 74 pass / 22 fix / 4 uncertain,
no howlers. All 26 corrected wordings applied to content sources, interior
rebuilt (156pp, grids unchanged via cache) and full QC re-run: margins 0
violations, overlaps 0, 1,800 words exactly once in 8 directions, solutions
match. Book 1 + Cozy Gothic chosen as this week's 2 paperbacks (Classic TV
next week from Sun 3 Jan 2027); copy-paste upload sheet prepared, stop point
Save as Draft after zero-error Print Previewer + royalty check. Publish
still owner's explicit call; nothing published/spent.

## Book 2 repeat fix + repeat-cap rule 2026-12-28
Owner rule: no word in more than 6 puzzles per 100-puzzle book (hard cap, aim <=4); pipeline gate FAILs above 6 (negative-tested with a synthetic x7 candidate). Book 2: 51 replacements, 30 puzzles regenerated, max repeat 14 -> 6, unique 1,162 -> 1,213, overlap 362 (29.8%), interior rebuilt 156pp, full audit clean. Dedup ledger rebuilt (3,600 entries, 2,283 unique). Book 2 still unpublished, slot Sun 3 Jan 2027, Publish remains owner's explicit call.
