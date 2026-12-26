# Pattern Pal — KDP Workflow & Processes (for external AI review)

Owner: the owner (Pattern Pal imprint). Prepared by Muse, 2026-12-26.
Purpose: a complete, honest record of how books are researched, produced, checked and packaged, so another AI (or human) can audit the process, verify claims, and find inefficiencies.
Status at writing: 3 finished packs, none published, no money spent. Book 1 *When We Were Young* (word search), Book 2 *Classic TV & Movies* (word search), Book 3 *Cozy Gothic Mystery Mosaics* (colour-by-number, produced in a parallel chat).

---

## 1. Standing constraints & approvals
- US primary market, UK secondary. Tools budget ~$25–30/month. Long-term target ~2 quality books/week.
- Human approval required before: publishing, spending money, paid signups, bookings/advances. Everything else proceeds without step-by-step approval (owner instruction 2026-12-25): start next work, polish weak work, parallel work, speed + quantity with quality.
- AI disclosure: disclose AI-generated text/images to Amazon in the KDP flow as required; NEVER mention AI generation customer-facing (PDF/cover/description).
- No Pattern Pal name on front covers. Author/imprint name must match letter-for-letter across cover, title page, copyright page, KDP form.
- Upload manually (no publishing bots). Avoid repeated/near-duplicate interiors. Check employer outside-work permission before regular income (owner is a employed professional).
- No trademarked show/song/brand/celebrity names, lyrics, quotes, catchphrases in word lists/trivia. Generic descriptors only. No medical/health claims ("sparking memories" language only, never dementia treatment claims).

## 2. Niche research process (blank-slate, 2026-12-25)
1. Five parallel category scans: adult puzzles; journals/logbooks/planners; children's/education/colouring/hobby; KDP economics/compliance/vendor claims; demand signals.
2. Longlist 53 micro-niches → 25 killed with stated reasons (identical-interior saturation, publisher/format lock, sub-$9.99 price caps, review barriers, un-automatable quality, IP/medical risk, seasonality) → 28 scored.
3. Scoring weights: demand strength/consistency 25, competition weakness/indie entry 20, unit economics 15, differentiation gap 15, series/repeat potential 10, production/automation feasibility 10, risk 5.
4. Top 3 deep-dived: 20 competitor books each (60 total), keyword maps, economics from official KDP rates, review-complaint mining (attempted; Amazon review text largely inaccessible — see §9), series paths, validation checks, launch measurement plan.
5. Result: #1 nostalgic decades large-print word search (86), #2 colour-by-number mosaic mystery (83), #3 cursive workbook 8–12 (81). Overlap with owner's prior direction was explicitly disclosed.
Files: report.md, competitors-top3.csv, keywords-top3.md, longlist-and-scoring.csv (in research folder).

## 3. Validation process (before production)
- Desk checks: metadata length (title+subtitle < 200 chars), subjective-claim removal ("Easy-to-Read" deleted), backend keyword audit (no trademarks/competitor brands/title repeats), IP sweep (generic terms only; no USPTO clearance done — known gap), pagination/economics maths, category verification, AI-disclosure + low-content classification (puzzle book = activity book, NOT low-content; free KDP ISBN; series allowed), large-print checkbox trap (KDP box = ALL content ≥16pt incl. solutions; ours below → do NOT tick; state exact point sizes).
- Market refresh: tracker-reported competitor data (SmartKDP/KDPTop/InkChamps) with dates; December BSRs flagged Christmas-inflated; stale/conflicting tracker figures flagged, not averaged away.
- Live page-one data via SerpApi (see §8): price bands, ratings barriers, title-collision check. This caught a near-identical existing title ("Remember the 70s & 80s") → book renamed *When We Were Young*; candidate hooks each checked live before choosing.
- Theme drill-down: 10 live Amazon shelf queries; themes ranked by price band/ratings/results; approved structure Book 1: Music & dance 22, TV & movies 20, Everyday life 20, School/work/firsts 12, Cars & road trips 10, Fashion & fads 8, Holidays 8. Every puzzle: theme title + 18 words + 1 trivia/memory note (25–40 words, own-words facts, decade-accurate).
- Price decision from live shelf: $14.99 dominant → launch $14.99 US / £11.99 UK (156pp, est. ~$5.34/copy US royalty; verify in KDP calculator at upload).

## 4. Book specification (word-search series)
- 8.5×11in paperback, black ink, white paper, no bleed interior, 156pp = 6 front matter + 100 puzzles (one per page) + 50 solution pages (2/page).
- Margins 0.667in all sides (KDP minimums: gutter 0.5in at 151–300pp; outside/top/bottom 0.25in).
- Print sizes (honest, claimed exactly): 19pt puzzle letters, 15pt word lists, 13pt solutions.
- Grid 15×15, 18 words/puzzle, words 3–12 letters, directions right/down/diagonal-down-right/diagonal-down-left, no backwards words.
- Cover wrap 17.601×11.25in incl. 0.125in bleed (spine 156×0.002252=0.351in), 300dpi, plain spine (no spine text), barcode box 2×1.2in clear lower-right of back cover, text ≥0.125in inside trim.

## 5. Production pipeline (reusable)
1. Content: parallel subagents write puzzle sets as JSON (chapter/title/18 words/trivia); validated programmatically (counts, uniqueness within puzzle, length, generic-only, trivia length). Known weakness: subagents' trivia facts are general-knowledge, not source-logged per fact.
2. Grid solving: MRV backtracking solver (solve_grids.py) places words, then filler letters; strict verification that every word occurs EXACTLY ONCE in all 8 directions (incl. reversed), plus offensive-word scan. Per-puzzle cache.
3. Interior: vector PDF via reportlab, embedded TTF fonts, monospace grid font (DejaVuSansMono-Bold), pure black/grey only (colour elements would force colour-interior pricing), front matter (title/copyright/how-to/contents with page numbers/dedication/note), solutions with strike lines + greyed non-answer letters.
4. Cover: PIL-generated, thumbnail-first (see §6). Full wrap builder with exact dimensions.
5. Listing pack: title/subtitle, price, categories (Word Search / Logic & Brain Teasers / Activity Books — verify exact paths in KDP setup), 7 backend keywords, description draft, disclosure/classification flags, file list.
6. Library: finished pack copied to "Pattern Pal Data by Muse" (Google Drive), one numbered folder per book: interior.pdf, cover-wrap.pdf, cover-front/preview/thumbnail, listing-and-keywords.md, verification.json.

## 6. Cover design rules (hard-won, owner-corrected)
- Hierarchy: biggest type = theme/search keyword (e.g. CLASSIC TV & MOVIES); second read = format (NOSTALGIC WORD SEARCH); LARGE PRINT + audience clear; benefit badge (100 PUZZLES); bottom band with features. Never highlight a filler word.
- Title hook formula: [Theme keyword] + [Nostalgic Large Print Word Search] + [for Adults and Seniors]; subtitle = count + features.
- Series consistency = shared system (hierarchy, badge, bottom band, fonts), NOT copied art/layout; each book its own visual identity/theme visual (Book 1 faded B&W nostalgic items on cream; Book 2 dark cinema marquee + retro TV frame + faint popcorn/film-strip background).
- Background items faint/more transparent by default; nothing crosses text; capsule borders around grid words with padding, never over letters.
- Measure every major element's centre vs page centre programmatically; repeating decorations placed symmetrically (count both sides); asymmetric accessories must not shift main element off-centre.
- Max ~2 fonts; saturated 2–3 colour palette; thumbnail-size test (~255×330px) shown with every cover; no Pattern Pal name on front; cover title = metadata = interior title page, updated everywhere together.

## 7. QC process (mandatory before any "done" claim)
1. Render output as images (front matter, sample body, solutions/back matter, cover + thumbnail + wrap) and visually inspect.
2. Programmatic audit every page: margins, text overlaps (line-level), exact page size/count.
3. Content audit: every puzzle word counted in 8 directions, exactly once; solutions match grids; offensive-word scan.
4. Alignment: monospace grids; word list/grid/titles on one centre axis; longest word per column + gutters checked (long words routed to widest column); element centres measured.
5. Worst-case layout budgeting (longest title/word/trivia) before building.
6. Print-size claims updated whenever layout changes (stale claims happened twice).
7. FULL audit re-run after every fix — fixes create new failures.
8. Flag weak items honestly; never claim "checked/verified" on one angle.
Error history: error-log.md (same folder). Key failures: duplicate words claimed verified; page overflow; title overlap; wavy proportional grid; off-centre word list/TV; crammed columns; trivia/page-number collision; filler-word cover hierarchy; copied cover art; asymmetric bulb row.

## 8. Data tooling
- Amazon refuses AI-agent browsing (explicit notice); we do NOT circumvent, scrape, or use autocomplete endpoints. Owner manual screenshots are the safe route for autocomplete/review text (checklist exists; not yet supplied).
- $0 stack live: SerpApi free (250 searches/mo; Amazon page-one composition, prices, ratings, title collision) + Product Data MCP free (1,000 credits/mo; US head-term volume/seasonality only — long-tail KDP phrases return no data; "nostalgic word search" series ends Feb 2025). Keys in Secure Vault, never in files/chat.
- Clean kdp-scout-style tool built (DataForSEO-fed design); DataForSEO itself deferred: needs login+password pair (cannot be held by Muse), owner would run local-live; ~$1.37/month modelled, $50 min top-up — needs explicit approval. Keepa (€29–49/mo) deferred, over budget alone.
- GitHub scrapers (kdp-scout etc.) inspected, NOT run: scraping circumvents Amazon's refusal; cloned code also failed an execution-risk check and is quarantined.
- Gaps: no UK keyword volume, no BSR history, no ranked keywords, no autocomplete, no review text, no USPTO clearance.

## 9. Known inefficiencies / open questions for reviewer
1. Review-complaint mining is inference, not evidence (Amazon 1–3★ text inaccessible). Differentiation claims (print size, trivia) rest on adjacent-source complaints.
2. December/Christmas-inflated demand data; January re-check cron exists (~12 Jan 2027) but production no longer waits for it (owner speed decision) — risk: launching into post-Christmas demand drop unmeasured.
3. Trivia facts not source-logged; a wrong fact in print is a review risk. No independent fact-check pass.
4. Cover art is programmatic/PIL — fast and consistent, but typography/illustration quality ceiling vs professional designers; thumbnail competitiveness untested against live shelf (no A/B data yet).
5. Single-format focus (156pp/$14.99) — no price/format experiments planned; royalty estimate unverified in KDP calculator.
6. UK edition is US content at £11.99; UK shelf signals British-specific nostalgia — localisation deferred without a decision date.
7. QC is strong but manual-triggered; no automated regression test that runs the full audit on every build (audits are scripts run by the agent).
8. Content generation via subagents: word repetition across puzzles within a book is capped loosely (max ~4); no cross-book repetition check yet (series cannibalisation risk).
9. No launch/marketing process defined yet (ads break-even modelled: max CPC ≈ royalty × conversion; no budget approved).
10. Library sync is copy-based (local → Drive); no version history discipline beyond file replacement.

## 10. Current state & next steps
- Books 1–3 packs finished and in Drive library; proof order/upload/publication each need owner approval. Nothing published, nothing spent.
- Next production: Book 4 Music Memories (series order: Classic TV → Music Memories → 60s & 70s → Christmas Aug–Sep → Everyday Life), same pipeline, own cover identity.
- January 2027: competitor re-check vs December baselines.


---

## Addendum 2026-12-26 (external audit findings, verified)

# Gemini KDP audit — Muse verdict (2026-12-26)

Source: https://share.gemini.google/lTfmKKcdX0jX (Gemini reviewed kdp-workflow-and-processes.md only, not the PDFs/CSVs)

## Verified correct / adopt
- Core specs/math hold: spine 0.351in, wrap 17.601x11.25in, margins compliant, US royalty $5.34 at $14.99/156pp, UK £4.47 at £11.99, not low-content, do not tick Large Print, AI disclosure split correct.
- NEW: KDP velocity cap — from 21 Sep 2026 create max 2 titles/format/week; from 5 Oct 2026 submit max 2 new titles/format/week (drafts count at first submission, updates don't), reset Sunday 00:00 UTC. Books 1-3 cannot all submit same week; 2/week target = ceiling, zero headroom. Plan 1/week initially.
- NEW: Activity/puzzle book review may take 3-4 weeks (official KDP Timelines). Launch calendar must allow this.
- Expanded Distribution: plan as unavailable for puzzle/activity/colouring (distributors don't accept; nuance: some sources read the topic list as reused-content examples — either way do not count ED revenue).
- Cross-book repetition is real and worse than workflow stated. Measured 2026-12-26: Book1 1,433 unique words (max repeat 6, not ~4), Book2 1,165 unique (APPLAUSE x14, CURTAIN x13, LAUGHTER x11), overlap 359 words = 30.8% of Book2 unique, 3 identical puzzle titles. Trivia: 0 shared 5-word shingles (good).
- Adopt cheap pipeline upgrades before Book 4: single book_manifest.yaml (kills stale print-size claims), one-command regression gate incl. cross-book dedup + trademark blocklist, Git for code/JSON/manifests (Drive = binaries only).
- Trivia: source-log + fact-check pass, or convert some to memory prompts. Valid risk for this demographic.
- Launch gap is real: no review/A+ plan. Compliant only: unconditioned ARCs, no incentivised/swap/family reviews, Vine unavailable for KDP POD.
- Pricing test worth deciding: $12.99 intro royalty $4.14 vs $14.99 $5.34 — needs +29% unit sales to break even on royalty; ad break-even CPC at 5% CVR $0.21 vs $0.27.

## Weak / overstated / conflicts with the owner's decisions
- Physical proofs Book1+3 before Book4: Gemini didn't know the owner already decided Print Previewer only (KDP proofs don't ship to the owner's country; local Pune proof declined 2026-12-26, risk accepted). Do not reopen unless the owner asks.
- True 16pt Large Print edition (206pp, $4.49 royalty): maths checks, but it is a separate title eating a weekly slot, ALL content must be >=16pt (front matter/trivia/page numbers too), and discoverability gain is unproven. Experiment later, not now.
- "Solo-themed outsells mixed 3:1" rests on one weak source (kdpeasy). Book1 vs Book2 sales will be the real test.
- Book Bolt / Publisher Rocket / Keepa / Helium 10: no purchase justified now; manual screenshots + existing $0 stack + optional DataForSEO $50 remain the route.
- Employer clearance + UK localisation: already known gates, not new.

## Recommended order
P0 before upload: employer clearance decision, launch calendar respecting 2/week + 3-4wk review, manual Amazon screenshot check, pricing decision ($12.99 intro vs $14.99).
P1 before Book4: cross-book dedup ledger + fix worst Book2 repeats, trademark blocklist sweep Books1-3, trivia fact-check, manifest + regression gate + Git.
P2 post-launch: A+ Content, compliant ARC outreach, 12 Jan 2027 re-check, Large Print edition experiment.
