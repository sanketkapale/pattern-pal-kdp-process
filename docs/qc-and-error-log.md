# QC rules and error log

## QC gate (mandatory before any "done" claim)
1. Render output as images (front matter, sample body, solutions/back matter, cover + thumbnail + wrap) and visually inspect.
2. Programmatic audit every page: exact page size/count, margins inside KDP minimums for the page count, nothing off-page, no text overlaps.
3. Content audit: every puzzle word counted in all 8 directions, exactly once; solutions match grids cell-by-cell; offensive-word scan; spelling/capitalisation on rendered pages.
4. Alignment: monospace grids; title/grid/word list on one centre axis; longest word per column + gutters checked; element centres measured vs page centre.
5. Worst-case layout budgeting (longest title/word/trivia) before building; fixed header/footer/page-number space.
6. Print-size claims updated whenever layout changes.
7. FULL audit re-run after every fix. Never claim checked/verified on one angle. Flag weak items honestly.

## Error history (sanitized)

## Cover errors
1. Dominant word was filler (NIGHTS) not theme/search keyword. Rule: biggest type = theme keyword; second = format (WORD SEARCH); LARGE PRINT/audience clear. Title hook: [Theme] + [Nostalgic Large Print Word Search] + [Audience]; subtitle = count + features.
2. Copied previous book's cover art/layout. Rule: series = shared system (hierarchy, badge, bottom band, fonts); each book own visual identity/theme visual.
3. Main element (TV) off-centre due to asymmetric accessory space. Rule: measure element centres vs page centre programmatically.
4. Decorative row (marquee bulbs) asymmetric — missing bulb right corner. Rule: place repeating elements symmetrically around centre; count both sides.
5. Antenna lines crossed title text. Rule: no decorative element crosses text; inspect render at full size.
6. Background transparency: default faint/watermark; the owner prefers MORE transparent (fainter). When he says "transparency less/more", confirm direction in reply.
7. Capsule borders must go around grid words with padding, never over letters (Book 1 v11→v12).
8. No Pattern Pal name on front covers. Max ~2 fonts. Thumbnail test with every cover. Cover title must match KDP metadata + interior title page letter-for-letter — update ALL when title changes.

## Interior errors (2026-12-25)
Duplicate/missing puzzle words claimed verified; page-bottom overflow; title-page overlap; proportional grid font wavy; word list off centre axis; crammed columns; trivia/page-number collision; stale print-size claims; polish misses (Sci-Fi, DJ Booth, Leftovers, contents Solutions entry).
Rule: full audit after every fix — rendered visual inspection + margins + overlaps + 8-direction word count + centre measurements. Never claim checked on one angle.

## 2026-12-26 — Book 1 cover-wrap was NOT upload-ready (caught in PC-folder QC)
- Front reused sample cover-v12.png carrying "Private sample — cover concept, not for publication" in the bottom band.
- Back theme line "School Days • Road Trips • Fashion • Holidays" clipped at both edges.
- Fix: cover-v13-final.png (sample line removed), wrap rebuilt with fit-to-width back lines; preview visually re-inspected clean.
- Rule: never reuse a sample/concept front in a production wrap without scanning every line for sample text; fit() every back-cover line to panel width minus margins.
- Sync rule (Sanket, 2026-12-26): finished book/research files live in "Pattern Pal Data by Muse" (00 Research + one folder per book) mirrored on PC Desktop, Google Drive and Muse workspace; any change here replaces the PC + Drive copy in the same session, with MANIFEST.txt checksums.

## 2026-12-27 — Book 1 bottom band clipped in KDP Print Previewer
- Cause: front built at trim size 2550x3300 (no bleed), stretched into bleed wrap; band text only ~0.04in inside trim, clipped.
- Fix: cover-v14-final at bleed size 2588x3375, band text bottom clearance 0.44in from bleed edge (0.315in inside trim), wrap rebuilt no-stretch, QC guides overlay inspected.
- Rule: build front/back at bleed size; all text >=0.25in inside trim (>=0.375in from bleed edge); overlay trim+safe guides before delivery.

## 2026-12-28 — Heavy word repeats in Book 2 content (APPLAUSE x14)
- Cause: content generation had no per-word repeat cap; 17 words exceeded 6 uses (APPLAUSE x14, CURTAIN x13, LAUGHTER x11), so readers met the same word every ~7 puzzles. Dedup ledger measured it but nothing blocked it.
- Fix: 51 excess occurrences replaced with fresh theme words (none from Book 1), 30 puzzles re-solved with Blood gridforge, independent Python audit 0 errors, interior rebuilt and full QC re-run (156pp, 0 margin/overlap violations, rendered pages inspected). Max repeat now 6; unique words 1,162 -> 1,213.
- Rule (owner, 2026-12-28): in a 100-puzzle word-search book, no word may appear in more than 6 puzzles — hard cap, pipeline gate FAILs above 6; aim for <=4 during content generation. Candidate overlap vs dedup ledger >10% also rejected.

## 2026-12-29 — Book 2 cover v4 same bleed-stretch error as Book 1 (caught in pre-slot trim-safe audit)
- Cause: approved v4 front built at trim size (8.5x11in) and stretched into bleed wrap; bottom red-band text only 0.18in inside trim (safe line 0.25in), marquee bulbs 0.03in from top trim edge.
- Fix: v5 wrap built at full bleed, no stretch; band text 0.35in inside trim, bulbs inside safe line front/back, title margins 0.44in+, design unchanged. Trim+safe overlay rendered and visually inspected. Owner approved replacement 2026-12-29; production cover-wrap.pdf replaced and synced workspace/Drive/PC/GitHub.
- Rule reinforced: EVERY book's wrap gets trim+safe overlay audit before its publish slot, even if design was previously approved — approval of design is not approval of geometry.
