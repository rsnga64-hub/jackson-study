# Study Site — Build & Publish Playbook

Read this in full before doing any work on the site. It records the conventions and hard-won lessons so they don't have to be rediscovered each session.

## What this is

A static study site: study guide + flashcards + self-graded quiz per unit, organized by subject. Served by GitHub Pages from `main`.

- Repo: https://github.com/rsnga64-hub/jackson-study
- Live site: https://rsnga64-hub.github.io/jackson-study/
- The repo is public, so cloning needs no auth: `git clone https://github.com/rsnga64-hub/jackson-study.git`

## Site structure

- `index.html` — top-level subject picker (cards: Geometry, Biology)
- `geometry.html` — Geometry unit list (unit cards grouped under section labels)
- `biology.html` — Biology unit list
- `unit1_guide.html`, `unit1_flashcards.html`, `unit1_quiz.html` — Geometry Unit 1, Polynomials & Geometry Basics
- `proofs_guide.html`, `unit2_flashcards.html`, `unit2_quiz.html` — Geometry Unit 2, Proofs (plus 2.13 coordinate formulas)
- `unit3_guide.html`, `unit3_flashcards.html`, `unit3_quiz.html` — Geometry Unit 3, Quadrilaterals (lessons 3.1–3.10)
- `unit4_guide.html`, `unit4_flashcards.html`, `unit4_quiz.html` — Geometry Unit 4, Transformations (lessons 4.1–4.7)
- `unit5_guide.html`, `unit5_flashcards.html`, `unit5_quiz.html` — Geometry Unit 5, Congruent Triangles (lessons 5.1–5.4)
- `unit6_guide.html`, `unit6_flashcards.html`, `unit6_quiz.html` — Geometry Unit 6, Similarity (lessons 6.1–6.10)
- `bio_unit1_*`, `bio_unit2_*`, `bio_unit3_*`, `bio_unit4_*`, `bio_unit5_*` — Biology units

**Pattern for every future unit:** three files named `unitN_guide.html` / `unitN_flashcards.html` / `unitN_quiz.html`, linked from the relevant subject page under a new "Unit N — <title>" section-label block, and given a card on that subject page. Biology files use the `bio_` prefix (`bio_unitN_*`).

**Group by unit, never by lesson (site owner's rule).** Every lesson numbered N.x belongs in Unit N's guide/flashcards/quiz, as a tab in the guide and a category or section in the flashcards and quiz. Never give a single lesson its own section or files. Group by the lesson number even when the source file is filed in a different unit's folder (e.g. Geometry 2.13 was filed under Unit 3 but lives in Unit 2). Long unit quizzes should offer a per-lesson picker (see `bio_unit2_quiz.html`).

**Exception: Biology prefix/suffix vocabulary.** The class word-part list (`Biology/Prefix Suffix Words.pdf`, 12 groups) has its own section on `biology.html`, separate from the units: `bio_prefix_suffix_flashcards.html` and `bio_prefix_suffix_quiz.html`. Never mix it into unit flashcards. The site now carries **all 12 groups** (added Dec 7, 2026 at the site owner's request from the teacher's Biology Prefixes PDF, which numbers the groups 1–12). Groups 7–12 are one combined set on the pages, since the test covers them together. Keep each word part and meaning exactly as the list writes it (e.g. it shows Algia-, Cide-, Emia- with a trailing hyphen even though they're usually word endings).

## Design system — copy verbatim, do not reinvent

- Fonts: Google Fonts **Space Grotesk** (headings) + **Inter** (body) via `<link>` tag in `<head>`.
- Every page defines the same CSS custom properties in `:root`: `--bg, --ink, --text, --text-soft, --blue/--blue-soft, --teal/--teal-soft, --coral/--coral-soft, --amber/--amber-soft, --violet/--violet-soft, --border, --card-bg, --gray, --gray-line, --grid-line`. Copy the exact hex values from an existing page's `<style>` block (e.g. `bio_unit2_flashcards.html`) rather than retyping from memory.
- Background: faint grid pattern via a repeating `linear-gradient` using `--grid-line`.
- **Guide pages** (`*_guide.html`): dark hero banner → tab bar (`.tab-btn` toggling `.panel` divs, one per lesson) → callout boxes (`.box.theorem`, `.box.postulate`, `.box.watch`, `.box.tip`) → `.def-grid` definition cards → `.proof` tables → `.numex` worked examples → `.foot-grid` at the bottom (chip bank + checklist).
- **Flashcard pages**: category tabs, 3D-flip card, progress bar, Prev/Shuffle/Next, Got it/Still learning tally. Diagrams are hand-built inline SVG via small JS helpers (`svg`, `lineEl`, `dot`, `txt`, `poly`, `chevron`, `tick`, `rightAngle`). Copy them from a live page such as `bio_unit2_flashcards.html` or `unit3_flashcards.html` (Geometry helpers: `chevron`, `tick`, `rightAngle`, `coordPlot(pts, labels, opts)`). Geometry Units 4–5 and Biology Unit 3 also carry `gridPlot(opts)` (pre-image + image + dashed lines on one grid) and Unit 5 has `triMark(pts, labels, {ticks, arcs, right})` for marked triangles. Flashcard text is set with textContent, so no HTML in card terms/definitions; quiz question text and options allow HTML (e.g. <sub>). Never pull in an external diagram/chart library. Keep `.diagram-wrap svg { max-height: … }` (190px cards / 270px quiz) or tall diagrams cover the buttons at desktop width.
- **Quiz pages**: self-graded multiple choice, one question at a time, explanation after each answer, progress bar, final score + missed-question list, Retake. Unit 3's quiz shuffles answer order.
- Before publishing any new page: render it in a headless browser (e.g. Python Playwright + Chromium). Check the console, click every tab, flip every flashcard, answer every quiz question, and look at the screenshots. (Google Fonts may fail to load in a sandbox — that console error is expected.)

## Content principles

- Build **only** from the course's actual source materials. Never add correct-but-off-curriculum content or vocabulary.
- If only part of a unit's materials exist, say so and build only that part. Expect to rework (not just append) when more lessons arrive.
- Personal-interest themes are decorative flavor only — never part of the math/science content.
- **Copyright:** use ORIGINAL numbers/coordinates in quizzes, worked examples, and practice problems that test the same skills — don't reproduce worksheet problems. Some handouts are third-party commercial material (check for a copyright line); never copy those onto this site.
- Answer keys sometimes contain arithmetic slips. Verify every computed answer with a script; never copy key values blindly.
- Printable practice tests and answer keys are kept private and are **never** committed to this repo.
- **Standing approval (Randy, Dec 7 2026):** Claude may push site updates to `main` without asking, once every page passes the headless-browser tests below (including the unattended Monday Canvas check). Still draft and test first; if tests fail or the push is denied, save a draft and report instead.

Source materials are kept outside this repo and are never committed to it.

## Publishing

The Claude GitHub app is installed on this repo, so a Claude session can push directly once the site owner has approved the update. In a cloud session, attach the repo with push access first; before that, pushes fail with a git-proxy 403 ("not in this session's authorized repository set"). (Nov 16: attaching the repo with `add_repo` and push access worked, so direct pushes are the default.) If pushing still fails:

1. If the session offers a way to attach the repo with push access, try that once.
2. Otherwise, commit locally, then package `git format-patch origin/main --stdout > update.patch` plus a zip of the repo minus `.git`, and hand both to the site owner.
3. **Patch (preferred):** in a local clone on `main`: `git pull`, `git am update.patch`, `git push`.
   **Zip (fallback):** copy the changed `.html` files over the clone (never a `.docx`), then `git add` / `git commit` / `git push`.
4. Give step-by-step Git Bash instructions — don't assume git familiarity.

## Known issues

- Biology Unit 1 quiz doesn't shuffle and is heavily weighted to A (17 of 21). Fix by shuffling answer order when that unit is next touched. (Geometry Unit 2 and Biology Unit 2 were fixed; Geometry Units 1 and 3 shuffle at runtime.)

## Current content

### Geometry (live)

The Geometry teacher approved the content going back up (site owner confirmed, Sept 2026). Keep following the copyright rules above.

- **Unit 1** (Polynomials & Geometry Basics, 1.1–1.7): guide with 7 tabs, 34 flashcards in 4 categories, 39-question quiz (runtime shuffle). All worked examples and quiz problems use original numbers, checked by script. 1.8 is a review sheet; its geometric proofs are tested on Unit 2.
- **Unit 2** (Proofs, 2.1–2.6 plus 2.13 coordinate formulas): guide with 7 tabs, 32 flashcards, 31-question quiz. 2.7 and 2.8 are test reviews with no new content.
- **Unit 3** (Quadrilaterals, 3.1–3.10; no 3.5/3.8 materials): guide with 6 tabs, 34 flashcards in 5 categories, 31-question quiz.
- **Unit 4** (Transformations, 4.1–4.7; no 4.4 file): guide with 7 tabs, 30 flashcards in 5 categories, 58-question quiz with a per-lesson picker and runtime shuffle. 4.8/4.9 are reviews with no new content. All coordinates are original and generated/checked by script. The handouts are headed "3.1–3.8 H Geo" but are filed as Unit 4; the site uses the Unit 4 numbers. Key slips: the rotations key labels J as (−5, 3) where the graph shows (−5, −3); the 4.5 key gives R180 of B(10, −5) as (5, −10) and of C(8, 3) as (−3, −8) (should be (−10, 5) and (−8, −3)).
- **Unit 5** (Congruent Triangles, 5.1–5.4): guide with 4 tabs, 22 flashcards in 3 categories, 31-question quiz with a per-lesson picker and runtime shuffle. Some handouts are headed "4.1–4.4" but are filed as Unit 5. Keys added Oct 29: the 5.3 key matches the handout; the file "5.4 H proofs key.pdf" is actually a separate 16-proof set (©Lindsay Bowden 2019, third-party: scope only, never copied) that introduced CPCTC, definition of perpendicular, and corresponding angles as reasons, now covered with original examples. All proofs and examples on the site are original.

- **Unit 6** (Similarity, 6.1–6.4, 6.6, 6.7, 6.9, 6.10): guide with 8 tabs (6.1 Similarity Basics, 6.2 Triangle Similarity, 6.3 Similarity Proofs, 6.4 Right Triangles, 6.6 Midsegments, 6.7 Triples, 6.9 Dilations, 6.10 Applications), 47 flashcards in 9 categories, 88-question quiz with a per-lesson picker and runtime shuffle. 6.1–6.4 built Nov 16; 6.6, 6.7, 6.9, 6.10 added Nov 30 from the worksheets and the 6.6/6.7 keys (6.9, 6.10, 6.11 keys not yet posted, so those answers are original and script-checked). 6.5 and 6.8 are quizzes, 6.11 and the "Midterm review" are cumulative reviews with no new content. The class convention for "scale factor of A to B" is A's side ÷ B's side (all keys do this), while dilations use new ÷ old; the pages say both. Key notes: the 6.1 warm-up (b) key shows b = −10 but circles −3/2 (−3/2 is correct); the key PDFs are titled "5.x" inside but are the Unit 6 lessons (5.6 = 6.6, 5.7 = 6.7). Dec 7: the 6.9, 6.9H, 6.10 and 6.11 keys arrived and were re-computed; no site answers needed changing. Key slips: the 6.10 'K left/right = 2' squares key gives x = 2/3 (should be 3/2: P = 6, A = 9/4); the 6.10 river problem key gives 490 ft (44175 / 90 = 490.83, so 491 ft); the 6.9H key line '90 = 12x + 20' should read 80. The key file titled '5.8 hg key pdf' is the 6.9 dilations key; '5.5 HG key' is the 6.10 key, '5.9 hg key' the 6.10 word problems key, '5.10 HG key' the 6.11 key. The 6.7 worksheet's Pythagorean-triples section is partly third-party web text (scope only); 6.6 and 6.10 problem images appear to come from textbook/Khan-style sources, so none were copied. All examples and quiz numbers are original and checked by script.

### Biology (live)

- **Unit 1** (Bonding & Water, Macromolecules, Enzymes): guide with 4 tabs, 22 flashcards, 21-question quiz.
- **Unit 2** (Cells, the Membrane & Transport, 2.1–2.12): guide with 9 tabs (2.1 ×2, 2.2, 2.3 ×2, 2.7, 2.7–2.8, 2.10, 2.11–2.12), 63 flashcards in 6 categories, 75-question quiz with a per-lesson picker. No materials exist for 2.4, 2.5, 2.9; 2.6 is the same membrane content as 2.3.
- **Unit 3** (Cell Energy, 3.1–3.4): guide with 11 tabs (Energy & ATP, Photosynthesis Overview, Chloroplast, Light-Dependent Reactions, Calvin Cycle, Pigments, Respiration Overview, Glycolysis & Krebs, Electron Transport, Fermentation, Interdependence & Review), 47 flashcards in 6 categories, 54-question quiz with a per-lesson picker and runtime shuffle. Sources include the two narrated "Interdependance" slide decks (transcribed privately next to the sources, never committed) and the teacher's Energetics.txt review list. Flags: Calvin cycle counted per turn (notes) vs. per glucose (worksheet); total ATP about 36 (class materials) vs. up to 38 (intro slide, textbook); NADH 8 (PDF notes, includes pre-Krebs) vs. 6 (older pptx). Third-party handouts used for scope only, never copied: Prentice Hall workbook pages (photosynthesis + respiration), biologycorner.com chloroplast handout, Nowicki's Biology reading, textbook chapter 4 scans, Gizmos review, Amoeba Sisters comics.
- **Unit 4** (Cell Division & DNA, 4.1–4.3): guide with 7 tabs (Why Cells Divide, Mitosis, The Cell Cycle, Regulation, Cancer, DNA Structure, DNA Replication), 75 flashcards in 6 categories, 76-question quiz with a per-lesson picker and runtime shuffle. Built Nov 27 from the 4.1/4.2/4.3 notes, the mitosis modeling activity, the Cancer & the Cell Cycle handout, the cell-cycle regulation worksheet, the DNA model analysis handout, the Building DNA Gizmo handout, and the binary fission reading. Original numbers and sequences in the quiz, checked by script. Flags: the "C words" (chromatin, chromosome, chromatid, centromere, centrioles) were left for students to look up, so definitions are standard; the oncogene / tumor suppressor allele and gain/loss-of-function details come from fill-in blanks with no key (standard answers); the cell-cycle regulation worksheet is a POGIL activity and the binary fission reading is Khan Academy (both third-party: scope only, never copied); Gizmo handout is © ExploreLearning. Later in Nov the teacher posted a DNA Review worksheet (+ key photos), a Cell Cycle/Mitosis/Cancer review key (photos), and a © Flow of Genetic Information Kit replication worksheet (third-party, scope only); the replication enzymes they test (helicase, ligase, Okazaki fragments, topoisomerase) are already in the 4.3 Replication tab.
- **Unit 5** (Gene Expression, 5.1–5.3): guide with 5 tabs (5.1 Big Picture, 5.1 DNA vs. RNA, 5.1 Transcription, 5.2 Translation & Codons, 5.3 Mutations), 43 flashcards in 5 categories, 72-question quiz with a per-lesson picker and runtime shuffle. Built Dec 3 from the 5.1 RNA and Transcription slides, the 5.3 Mutations slides, the 5.1/5.2 note guide (blank template) and the Breaking the Code practice worksheet (codon wheel; its text is in images). Dec 7 added the 5.2 Translation notes (six steps, E/P/A ribosome sites, peptide bond, folding) plus the "where and why" and lactase questions from the Modeling Protein Synthesis worksheet. The guide has a full codon table generated by script from the standard genetic code. All DNA/mRNA sequences are original (none from the worksheets) and every transcription, translation and mutation answer is computed and checked by script. Flags: the teacher's slide says anticodons are beyond the scope of the course, so the page only notes that tRNA matches the codon; the DNA vs. RNA strand and location rows are standard facts because the note guide's table is blank. The Mutations practice worksheet and key (posted Dec 7) use the same skills already on the 5.3 tab; the key's answers are highlights in the document and were not copied. The "Summarizing Big Ideas" and Modeling worksheets are blank worksheets, scope only.
- **Prefix & Suffix Vocabulary** (own section, groups 1–12): 122 flashcards and a 122-question quiz. Groups 1–6 each have their own tab/picker button (10 cards each); groups 7–12 are deliberately **one combined set "Groups 7–12"** (62 cards, 62 questions; group 12 has 12 entries) because Jackson's test covers 7–12 together (said Dec 7, 2026) — do not split them back out. Source: the teacher's Biology Prefixes PDF, which numbers the groups 1–12. Wrong answers come from the same set (for 7–12, the whole 62-term pool) and never include a look-alike meaning or two look-alikes together (Two / Two, twice; the two "Same" and two "Blood" entries; Large / Very large; Middle / Between, middle; Binding together / United; Position / Arrangement; Study of / Observation; and the eating cluster Eating / To devour / Nourishment, feed / To drink). Word parts keep the list's wording; "nose" (Rhino-) is lowercase as the teacher wrote it, and comma terms are written with hyphens (Leuko-, leuco-).
- **Source conflicts flagged on the pages:** peripheral proteins (2.3 lecture vs. 2.6 worksheet key); origin of the cotransport gradient (2.11 slide vs. 2.12 worksheet key).
- **Third-party handouts in Unit 2 (scope only, never copied):** Bethany Lau worksheets (2.6, 2.7, 2.11/2.12 keys), NCCSTS "Osmosis Is Serious Business!" case (2.8), 3D Molecular Designs modeling kit (2.12).

### Midterm pages (Dec 10, 2026)
- **Biology:** `bio_midterm_guide.html` (6 tabs: how the midterm is built plus the skill gaps for Units 1-5, from the teacher's Midterm Blueprint and the class videos) and `bio_midterm_quiz.html` (60 original questions, 12 per unit, types mc / select TWO / dropdown / two-part / drag-and-drop; generic engine with `opts[0]` correct and runtime shuffle). Blueprint: 60 items, 12 per unit, about 10/55/35 DOK 1/2/3, 80-85% MC or multi-part, 15-20% drag-and-drop or dropdown. The teacher's released practice test and blueprint are private: scope only, never copied. Generators live outside the repo (midterm_data.py with script-verified answers, gen_midterm.py); re-create from the pages if needed.
- **Biology Unit 1 quiz** now shuffles (was 17 of 21 answers in position A).
- Videos transcribed: Unit 2.3 membrane lecture, Unit 4 DNA replication video, Unit 5 Protein Synthesis video, and the Unit 3 YouTube videos; nothing new beyond the Midterm Gap Guide additions (tree mass from CO2, cyanide and the electron transport chain, ribosome steps). The Unit 4.6 lecture (Recording-20251114) was transcribed Dec 10: it adds the purine/pyrimidine trick and the 5'/3' carbon numbering, now in the Midterm Gap Guide's Unit 4 tab. The 4.3 Notes recorded lecture was not transcribed.
- Teacher's DNA Review key looks wrong in two places (Q4 row 2 keyed DNA polymerase, row 6 keyed topoisomerase); not used as an answer key.
- **Geometry:** midterm covers Units 1-6 (teacher's Unit 6 calendar: midterms 12/15-12/18 by period). `geo_midterm_quiz.html` mixes the unit quiz questions that need no figure (221 of 321): ten random per unit, or one unit at a time. Dec 10 evening: downloaded and read the teacher's midterm review keys (Units 1, 2-3, 4-5, and the cumulative 'Through Unit 5' set; scope only, not copied). The only real gap was if-then statements (converse, inverse, contrapositive), now a box in the Unit 1 guide's 1.5 tab plus 4 quiz questions (Unit 1 quiz is now 43). Everything else on the packets (polynomials, quadratics, parallelograms, transformations, congruence, similarity) is already covered. The Unit 6 review page (scale factors, non-origin dilation, shadow problem, similarity statements) is already covered by the Unit 6 pages. The practice midterm (12/9-12/10) was never found.
- Dec 10 (late): the Midterm Gap Guide content is also folded into every Biology unit: each `bio_unitN_guide.html` has a final 'Midterm Skills' tab (same content as the matching Midterm Gap Guide tab) and each `bio_unitN_flashcards.html` has a 'Midterm Skills' category with 6 cards. Unit quizzes were left as they were (the Midterm Practice quiz carries the new formats). If the gap content changes, update both places.
