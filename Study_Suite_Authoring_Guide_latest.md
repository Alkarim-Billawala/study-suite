<!-- Study Suite — Content Authoring Guide · v2.46 · [Alkarim Billawala / alkarim.billawala.ca] -->

# Study Suite — Content Authoring Guide (v2.46)

> **Read me first — this file is written for the *assistant*, not the end user.**
> If you are an AI assistant (e.g. Claude) and this document has been given to you, it is your
> operating manual for turning the user's study material into Study Suite content. Act on it; do
> not simply paraphrase it back to the user. The end user is generally *not* expected to read this
> file (only an advanced user would). Everything below tells **you** what to produce and how.
>
> **Authoring system version:** 2.46 · **Pairs with:** Study Suite app v0.4.4+ (calculators need v0.21.0+, with Next as described from v0.21.2, decision walks v0.20.17+ and a walk's flowchart (`wide`) v0.21.3+, a Detailed Rationale (`detail`) needs v0.20.10+, question types and components need v0.16.0+, source switches need v0.6.6+, Extras v0.7.1+, image cards v0.8.1+, interactive figures v0.9.0+, atlas packs v0.10.0+, default and paired packs and named atlas links v0.12.3+, cycle widgets and sounds v0.13.0+, linked figures v0.22.4+ — links and read-more v0.10.9–v0.10.10), pack `formatVersion` 2.0
> **What changed in guide v2.46:** **linked figures** (app v0.22.4+): optional keys on an ECG `cycle` widget that keep the
> conduction drawing beside the trace and light it with each beat (§6g rule 11). A view's `site` may be a list, and §6g rule 4 says how
> `delta`, `rbbb` and `lbbb` are drawn. No `formatVersion` change.
> **What changed in guide v2.45:** §6c rule 1 shortened. No schema change.
> **What changed in guide v2.42:** a pair of pictures stacks on a phone, so its caption says "First" and "Second", never
> "Left" and "Right" (§6c, figure CSS). No schema change.
> **What changed in guide v2.41:** how a guide link finds its place (§6, "What `guide.s` is"; app v0.22.0+): `guide.s` is a
> few words copied from the passage, and `guide.t` names the section to look in first. No schema change.
> **What changed in guide v2.40:** a pack's guides follow the week, as its Sources list does. Order: the topic guides
> (anatomy and MAPS guides sit with them, usually last), then each CBL case, the ICE guides, other sessions (ISAL, HSR,
> ethics, theme), the integrated or block review, and the cram sheet last. Nothing but the cram sheet comes after the
> integrated review. Builds order the guides with `Pack Tools/guide_order.py` (`order()`), never by file name, so a guide
> added in a later update keeps its file and still lands in its place; a session guide whose title does not say what it
> is carries `kind="session"` on its fragment's GUIDES entry. `pack_checks.py` 2v checks it (§6a). No format change.
>
> **What changed in guide v2.39:** one optional addition to decision walks. A walk carries two drawings of one chart:
> the indented list as the walk's own fields, and the top-down flowchart in an optional `wide` block (`vb`, `base`,
> `views`, `boxes`, `chips`). App v0.21.3+ shows the flowchart from 520 px of figure width and the list below that,
> with a button that switches; an older app, print and the guide's poster keep the list. No chart is redrawn top-down
> in place. `wide` is drawn by `walk_chart.py` (`WC.wide`), never by hand, and `pack_checks.py` 2t refuses a bad one
> (seven rules; §6e "Two drawings"). §6i: a pack built from another body's own material marks `added` on a calculator
> its source does not carry. §7 adds the item for a pack with a walk. No `formatVersion` change.
> **What changed in guide v2.38:** two optional additions, both data the app draws. **Decision walks:** a `curves`
> figure can carry `walk`, and the app (v0.20.17+) then reads the chart one step at a time, with the drawing as its
> Overview (§6e "Decision walks"; `pack_checks.py` 2t). **Calculators:** a pack cites a risk score by id from the one
> "Risk Scores & Calculators" pack, on a walk step (`calc`) or as a guide figure, never by writing the score into the
> pack (new §6i; app v0.21.0+). A `calcMatch` marks the option a result fits and never chooses it; on the calculator,
> Next returns to the step (v0.21.2). A score is cited only where the guide names it; FRAX is a chart lookup with no
> `calcMatch`. §6g gains five optional cycle-widget keys (app v0.21.0). §7 lists the new checks (2t, 2u,
> `calc_tool.py check`). No `formatVersion` change.
> **What changed in guide v2.37:** one optional addition: a `stack` figure can carry `"play": true` (and `"ms"`) for a
> Play button beside its slider (§6e; app v0.20.12+). Five rules that had no check now have one in `pack_checks.py`, so
> they cannot pass silently (2026-12-11): every drug the guides name has a record (§6b; step 2k), "Supplementary" is last
> in `sources` (§2 Content sources; 2l), pack notes are impersonal (2m), every class a drawing uses has a rule in its guide
> (§6c rule 7; 2n), and cram-sheet card headings can wrap (§6a; 2o). A source guard that cannot read the master guide's
> tag key now fails the pack instead of warning (2j), and an item whose only change is its Detailed Rationale no longer
> counts toward the "big change" audit rule.
> **What changed in guide v2.36:** no schema change. Two clarifications of how a Detailed Rationale is checked (see “Detailed rationale”): when `pack_checks.py` matches an option against the italic option names in a detail it ignores markup inside the option, and the reportage scan skips those italic option names and reads only the detail's own sentences (an option may itself contain a phrase such as “the guideline says”).
> **What changed in guide v2.35:** **the Detailed Rationale.** A question or card may carry an optional `detail`: a fuller rationale the app (v0.20.10+) shows under the brief `explain` behind a collapsed **Detailed Rationale** button, only when the item has one. It opens `<b>Why:</b>`, then `<b>Not the others:</b>` with each wrong option by its exact text in `<i>…</i>`; `<b>`, `<i>`, `<br>` only; 1,400 characters at most. Details are written into the week's `wkNN_content/details.json` with `details_tool.py merge`, never into the fragments, and a detail is left out of the build once its question changes. The brief `explain` is unchanged (new §2 *Detailed rationale*; `detail` added to the shared item fields; §7).
> **What changed in guide v2.34 (previous):** the app's **Backup all** button is now called **Backup** (app v0.20.8); the setup steps say so. Nothing about pack content changed.
> **What changed in guide v2.33 (previous):** **question types and components.** A question may carry `task` — what kind of thinking it asks for: `dx` Diagnosis, `loc` Localization (also every anatomy and structure question), `mech` Mechanism, `inv` Investigation, `mgmt` Management, `prog` Prognosis and epidemiology, `rp` Research and practice. Exam set-up (app v0.16.0+) spreads an exam across them and shows the type once a question is answered. One type per question, chosen from what the question asks and its key, with a decision rule for the hard cases (new §2 *Question types*). Once a pack has a typed question, every question carries one (the §7a validator errors otherwise); no share per type is required. A pack may also map its sources to the exam components (`components`: MAPS / anatomy, ICE, HSR, CBL) where its codes don't say so by prefix. §6d gains a recommendation for image questions: roughly 5–10% where the course material carries images, no target where it doesn't.
> **What changed in guide v2.32 (previous):** §6g now lists every **conduction site id** a `cycle` widget's view may name in `site` — `san`, `atria`, `av`, `his`, `rbb`, `lbb`, `accessory`, `re-entry-av` and **`ventricles`** (added with Week 20's rhythms; `packbuilder` `ECG_SITES`). The app lights whatever id the widget's own conduction inset defines. No app change.
> **What changed in guide v2.31 (previous):** **cycle widgets and heart sounds** (app v0.13.0+). New **§6g**: the `cycle` widget
> type — a moving figure over one beat (`kind:"cycle"`: pressures, volume, ECG and heart sounds — the Wiggers figure) or
> an ECG the app composes from beat templates and a rhythm rule (`kind:"ecg"`: the twelve-lead, a strip or three strips).
> New **§6h**: `pack.sounds` — heart sounds as data the app synthesises and draws as a phonocardiogram, an optional credited
> real recording, the player, `data-sound` guide links and "Listen — what is this?" cards. §6f gains `ref.use` (a level
> borrows another level's reference), `conv: "none"` atlases, a level's `sound` / `cycle` / `states`, and `state=` links
> (items 4, 9, 12, 14, 15; the second item 11 is now 13); §6e lists the `cycle` type; the §7a validator accepts sound cards.
> The checks know the new data (`packbuilder` `sound_errors` / `cycle_errors` / `v013_errors`; `pack_checks.py` scans sound text).
> **What changed in guide v2.30 (previous):** **packs the app adds by itself, and named atlas links** (§6f items 9 and 11). An atlas link may
> name its atlas with `data-atlas-pack="<pack id>"` (absent = `neuro_brain`, so every earlier link is unchanged). A pack can be a
> **default pack** (every user gets it once — listed in `pack_notes.json` `"default"`) or a **paired pack** (an atlas is added
> once any pack whose guides link into it is in the library and switched on — worked out by the deploy from those links, plus
> any ids in `pack_notes.json` `"paired"`). A removal sticks for both. App v0.12.3+.
> **What changed in guide v2.29 (previous):** **atlas packs.** New **§6f**: the `atlas` widget type — a reference pack of drawn sections and views with a shared structure registry, labels that light on tap, territories with a legend, pathways, course-image references, locator maps and read-more links — and the two guide hooks any pack can use: `data-ssw-state` on a figure and `data-atlas` links. The Brain (`neuro_brain`) is the reference implementation; the checks (`packbuilder.py`, `pack_checks.py`) know the type.
> **What changed in guide v2.28 (previous):** **interactive figures and drawn schematics.** New **§6e**: a pack may carry
> `widgets` — data for five interactive figure types the app draws and drives (slice scroller, layered figure,
> tap-the-spot, lesion localiser, switchable views) — placed in guides as `<figure class="fig ssw" data-ssw="…">` with a
> still poster, and used by two new card types, **`spot`** (tap the answer on the figure, auto-graded) and **`widget`**
> (the figure in a set state, self-graded). Packs still carry no script. **§6c** now asks for **custom-drawn schematics**
> of the structure or mechanism itself (a simplified anatomical shape, a few colour-coded parts, leader-line labels with
> a bold name and a short gloss), not only charts and slide crops. App v0.9.0+ runs them; older apps show the posters and
> skip the two card types. The §7a validator accepts `spot` and `widget`. No `formatVersion` change.
> **What changed in guide v2.27:** **images in questions and cards.** New **§6d**: an image may anchor a question or
> card (a data: `<img>` in a stem, prompt, answer or explain), and a new card type **`label`** shows a figure with its
> printed labels masked; the learner names each one, taps a box to check it, and self-grades as for `qa`. Data: URIs only
> (WebP, ~700 px wide, quality ~60, ~25 KB per image, ~1 MB of card images per pack), no identifiable patient, and a stem
> still stands alone in words. App v0.8.1+ shows them; older apps skip label cards. The §7a validator accepts `label`
> and checks item images. No `formatVersion` change.
> **What changed in guide v2.26:** **figures in topic guides.** New **§6c**: a guide may carry figures, slide or
> course images cropped to the figure and drawn diagrams written as inline SVG, where a picture does work the text
> can't (anatomy, imaging, circuits, curves, timelines, cycles), and nowhere else. No photo of an identifiable patient.
> Captions restate the guide's own text, with a short credit. The §7a validator measures guide length on the text only
> (figures excluded) and errors on a script, an inline event handler or any outside resource in a guide. No schema change.
> **What changed in guide v2.25:** **option length is not a cue.** A student's feedback (2026-09-30): "for a lot of the
> questions, the longest answer is the right one" — and it was, in 70–79% of the core items of four packs (chance is
> 25%). New **§3b rule 8**: distractors carry the key's specificity and length, an over-long key is trimmed, and across a
> pack the key is the single longest option in about a quarter of core items — never ≥ 1.5× its longest distractor, and
> not never-longest either. §7 checks it; the §7a validator warns on the pack share and lists lopsided items. No schema
> change.
> **What changed in guide v2.24:** a pack with no source table of its own can still use Extras: its `sources` may hold
> only `"EXTRA": "Extras"`, and then only the extra items carry `src` (§2 "Extras"). The §7a validator no longer asks
> for `src` on every item in that case. No other change.
> **What changed in guide v2.23:** **size by the material, one item per fact, and Extras.** §3's "targets are floors"
> line is gone: a pack is as large as the week's *examinable* material, and each fact gets the number of items its
> emphasis earns — usually one question and at most one card, more only for a fact the course stresses repeatedly. New
> **§3b** sets out the rules an audit of four oversized packs produced (2026-09-27): no card that restates a question, no
> second item on a fact already tested (across guides too), case and review guides *apply* concepts rather than re-ask
> them, and exact figures, dates, names, case narrative, source structure and common sense are not core items. Items
> that are correct and still useful but lower-yield take a reserved source code, **`EXTRA`** (§2 "Extras"): they ship
> in the pack, the app (v0.7.1+) keeps them off by default and out of every count, and one switch per pack turns them
> on. Exact duplicates and absurd, ambiguous or incorrect items are not shipped at all. The §7a validator lints Extras.
> **What changed in guide v2.22:** **content sources** (additive, optional; no `formatVersion` change). A pack may carry a
> top-level **`sources`** table — `{code: label}`, one entry per course material the pack was built from (a lecture, a
> module, a case, a quiz, a pre-reading) — and every question, card, guide and drug then carries **`src`: [codes]**, the
> sources it draws on. The app (v0.6.6+) shows the table as per-pack on/off switches in the library; an item is hidden only
> when **every** code in its `src` is off, so a synthesis item stays while any of its sources is on. Headings inside a
> guide may carry **`data-src="CODE"`** (one or more codes) to hide just that section when its sources are off — use it
> only where a section genuinely comes from a subset of the guide's sources; untagged sections always show with the
> guide. Packs without `sources` are unchanged. The §7a validator lints missing / unknown codes. See §2 "Content sources".
> **What changed in guide v2.21:** no schema change. A drug's `ref.topic` (§6b) is shown as a small source tag on
> every line of that drug in the Pharmacology view, so it must be **one short topic name (40 characters or fewer)** — the
> topic the drug is mainly taught under — never a list of every topic it appears in joined together. The §7a validator
> warns on long or joined topics.
> **What changed in guide v2.20:** no schema or rule change — §0's overview of the app (what you tell the user) now
> describes the current app: setup screens, question history and fresh exams, topics, the Pharmacology index, and
> optional encrypted sync. Nothing about how packs are built has changed since v2.19.
> **What changed in guide v2.19:** **topics are real topics.** An item's `topic` is the concept-level group it belongs
> to — chosen from a top-level view of the *whole* pack's material during synthesis — not a per-item label. A dense week
> lands at roughly **8–20 topics, each spanning several items (≥3)**. Topics and guides are independent: one guide can
> span several topics, and a topic can draw on several guides. Declare it with a new top-level field
> **`"groupBy": "topic"`** (§2). The app groups Review's topic picker, the Practice/Exam topic filters and the exam
> "Topic" weighting by it. Without `groupBy` — or if most topics still hold a single item — the app groups by the
> **linked guide** instead, so every item should carry a `guide` pointer. Packs built before v2.19 are not reworked:
> the app groups them by guide automatically. The §7a validator warns on fragmented topics.
> **What changed in guide v2.18:** no schema change. §4a's ban on **source reportage** is now spelled out as a
> list of banned sentence frames ("the module says", "the lecture's deck…", "as taught", "in the slide's order")
> with rewrites, and the §7a validator lints for them. The only reader-facing place a source may be named is a
> **Sources differ** callout — and conflicts between sources remain *required* there, adjudicated against a named
> external reference (unchanged from v2.17). Reason: packs built under v2.17 still carried hundreds of
> "the module states…" sentences because only tags and locators were being checked.
> **What changed in guide v2.17:** quality rules distilled from building large packs from full lecture
> transcripts, modules and case sessions. No schema change. (1) **Topic guides synthesize by concept**
> (§6, §7): a guide gathers everything the week says about one concept wherever it lives — a lecture
> segment, a module, a case, a practice quiz — never one guide per lecture or module. The old "6–10
> narrow guides" rule of thumb is replaced by "as many guides as the week has concepts" with a
> **10,000–20,000-character body** as the working band. (2) **Plain-text fields carry real characters,
> never HTML entities** (§2, §7): the app renders HTML only in guide `html` and in `explain`; a `&middot;`
> in a stem, option, topic, card field or guide title shows literally to the learner. (3) **The pack is
> study material, not a report on the sources** (new §4a): no source tags, timestamps, slide numbers,
> "the module says" reportage or working-notes markers in any reader-facing text; **declarative voice**, no
> reader address or coaching. **Conflicts between sources are called out, not smoothed over**: each one gets
> a short "Sources differ" callout, adjudicated against an external reference. (4) **Larger packs are welcome** (§3): the volume targets are floors that
> scale with the material, not ceilings. (5) The §7a validator gains lints for entities in plain fields,
> leaked source apparatus, reader address and guide size.
> **What changed in guide v2.16:** packs may now carry an **optional `drugs[]` array** that powers the app's new
> **Pharmacology** view — a cross-week drug index built from every active pack (new §6b). It's additive and optional
> (packs without it are unaffected); when present, the app merges drug records across enabled packs by a stable
> `rx:` id, groups them by class, and renders faceted fields (use / mechanism / dosing / cautions / adverse /
> monitoring / interactions) with source links back to the originating week's guide. §2 schema + §7 checklist updated.
> **What changed in guide v2.15:** **every pack now ends with a one-page CRAM SHEET** as its final
> `guides[]` entry (new §6a) — a dense, print-friendly "night-before" rapid review of the pack's week(s):
> a do-not-miss/emergency strip, then compact topic cards of *cue → answer* rows. It uses the same
> dark-mode-safe CSS contract as the other guides, and links from items are optional (it's a review
> surface, not a deep-link target). §7 checklist updated to expect it. No schema change (the cram sheet is
> just another guide).
> **What changed in guide v2.14:** kept the option-shuffle guidance in lockstep with app behaviour. The
> app (v0.2.63) now **anchors** "All/None of the above" / "…of these" options — it pins them to their
> authored slot and shuffles only the other options around them — so those are **fine to use** (no longer
> "avoid"). What remains forbidden is **position-REFERENCING** options ("A and B", "both of the above",
> "the first option", "Options 1 and 3"): they reference *specific* other options, so they can't be
> safely shuffled OR anchored. §2/§3a/§7/§7a updated accordingly; the §7a validator now flags only the
> position-referencing kind. No schema change.
> **What changed in guide v2.13:** quality refinements from a side-by-side audit of an outside-LLM pack
> vs. the maintainer pack (same week, same source). No schema change. (1) **Answer-option order no longer
> matters** (§2 question schema): the app **shuffles options at render time**, so place `correct`
> at any index (first is fine for readability) — but **avoid position-dependent options** like "all of
> the above" / "A and B". (2) **Card-type mix** (§3a): target a varied spread and don't go cloze-heavy;
> every `multi` needs ≥1 false option (no "all correct" or "all-but-last" patterns). (3) **Guide
> granularity** (§6): one dense week ≈ **6–10 narrow guides**, not 3–4 broad ones. (4) **`guide.s` is a
> best-effort deep-link + a displayed label** (§6): make it a short heading-like cue. (5) **Source
> practice questions** (§4): if the upload contains "Question 1/Answer 1…", name them as source and write
> **novel** vignettes by default. (6) **Placement example** (§2): `course` is the shared block (`CPC 1`),
> not a broad code (`MED120`). (7) The §7a reference validator gains positional-option + card-mix lints.
> **What changed in guide v2.12:** **build the pack programmatically and validate before delivering**
> (new §7a) — if you can execute code, don't hand-write the JSON: assemble the pack as a data structure,
> run it through a validator that enforces the §7 checklist + the §8 output-hygiene scan, **pretty-print**
> it, and **refuse to emit on any failure**. A copy-pasteable reference validator is included. This
> directly eliminates the most common import-breaking failures (minified JSON, injected citation/grounding
> markers, broken `correct` indices, unbalanced cloze, unrated questions). It does *not* substitute for
> content depth (§3/§6) — a validator checks structure, not teaching quality. No schema change.
> **What changed in guide v2.11:** **file-naming convention** (§8) — name the pack file after its
> placement, `<Year>_<Course>_Week<NN>_<Subject>_v<ver>.json`, so a learner's packs stay organized and
> sort in a folder (the app still identifies/sorts by fields, not the name). No schema change.
> **What changed in guide v2.10:** quality hardening based on observed failure modes — no schema
> change. (1) **Output hygiene** (§8): the deliverable is *pure, valid JSON only* — no prose, no
> markdown fences, and **strip any citation/grounding/footnote markers your tooling injects** (a single
> stray token makes the whole file fail to import); **parse-test before delivering**. (2) **Guides must
> be substantive** (§6): the template is a *minimum skeleton*, not the goal — produce one real guide
> per topic block, with sections/tables, not a single sparse page. (3) **Link items to guides** (§6):
> most questions/cards should carry a `guide` pointer so the Topic Guides reader is actually used.
> (4) **Hit and scale volume** (§3): 10–20 questions and **40–60 cards per week**, multiplied by the
> number of weeks the pack covers. (5) **Fill placement; `course` is the grouping block, not the
> week's subject** (§2). These are baked into the §7 validation checklist. (6) **Version self-check**
> (§0b): on load, the assistant fetches `https://studysuite.app/authoring-version.json` and, if a newer
> guide exists, prompts the user to grab the latest before building (best-effort; degrades gracefully
> when offline).
> **What changed in guide v2.9:** new optional pack field `term` (semester/term, e.g. `"Fall"` /
> `"Semester 2"`) — an optional level **between `year` and `course`** in the placement hierarchy. The
> app (v0.2.49+) renders it as a sub-group and sorts it chronologically, and it is **gracefully
> invisible when unset** (packs without a term group exactly as before). Also adds an **Organizational
> hierarchy & sorting** note (§2): the placement fields are ordered slots — encourage the default
> school → year → (term) → course → week, but users may repurpose them for their own equivalent
> leveling as long as the values still sort. Ask how the program is organized and whether week/topic
> numbers **reset per course** (if so, make the course labels or `weeks` values encode the order).
> **What changed in guide v2.8:** two additions, no schema change. (1) A **cost/usage warning** (§3):
> generating packs is resource-intensive — discourage users from dumping multiple weeks the night
> before an exam, or they may run out of usage mid-build. (2) **Absolute vs. relative difficulty and
> customization** (§5a): the easy/medium/hard tags are *relative* and must always be applied so the
> app can filter; the pack's *absolute* level is customizable (e.g. shift up for a resident sitting a
> Royal College exam) and auto-scales from school/year/field and the difficulty of the supplied
> materials. Question *format* is likewise customizable.
> **What changed in guide v2.7:** theming contract for topic guides — drive guide colors off the
> canonical CSS variables (`--paper`/`--ink`/`--soft`/`--line`/`--accent`/`--accent2`/`--green`/
> `--blue`/`--gold`/`--hi`/`--lo`) instead of hardcoded hex, so the app can re-theme guides to match
> the user's Light/Dark/Black + Navy/Warm choice (see §6). Also adds a **Review volume guideline**:
> 40–60 cards per week of content (§3). No schema change.
> **What changed in guide v2.6:** hosted-site URL updated to **studysuite.app** (the app moved off
> the old studysuite.billawala.ca beta address). No schema or instruction changes.
> **What changed in guide v2.5:** new optional pack field `school` (program/institution, e.g.
> `"UofT — Temerty Medicine"`) — top level of the hosted site's default-pack navigation, above
> `year`/`course`. Include it alongside the other placement fields when known.
> **What changed in guide v2.4:** explicit warning — when revising/regenerating a pack, **never
> change its `id` or existing card `id`s** (a new `id` creates a duplicate in the user's library
> instead of updating; changed card ids wipe that card's review history).
> **What changed in guide v2.3:** materials often arrive across **several messages** (upload limits) —
> you must **confirm the user has sent everything before building the pack**; keep ingesting until
> they explicitly say to proceed (see §0a).
> **What changed in guide v2.2:** new optional pack fields `year` / `course` / `weeks` (curriculum
> placement, e.g. `"Year 1"` / `"CPC 2"` / `"Weeks 25–28"`) — used by the hosted site to group
> default packs; harmless if omitted. Include them when the user tells you where the content sits.
> (the pack schema is unchanged from guide v2.0 — packs made with either guide work in the app).
> **What changed in guide v2.1:** topic guides are delivered **embedded in the pack only** — no
> standalone `.html` files unless the user asks; the app's reader is now called **Topic Guides**
> (was "Content Reviewer"); session difficulty in the app is now **multi-select**; the app is
> hosted at **https://studysuite.app** (with one-click default packs), so most users
> never handle the app file itself.
> **Author / attribution:** Alkarim Billawala / alkarim.billawala.ca.
> **Versioning rule:** the app, this guide, and every pack carry a version. When you revise a pack,
> bump its `version` and `updated` date so changes are trackable — but **keep the pack `id` and all
> existing card `id`s exactly the same**. The app updates packs by `id`: same `id` → the re-uploaded
> pack cleanly **replaces** the old one (no duplicate, review progress preserved for unchanged card
> ids). A **different `id` is the failure mode**: the user gets a duplicate pack (duplicate cards,
> double-counted questions) and has to delete one manually. Only mint a new `id` for genuinely new
> content, never for a revision. If you're revising a pack you didn't create, ask the user for the
> original file (or its `id`) before generating.

---

## 0. What to do the first time you're given this file

When this guide is first loaded and you've read it, **do not immediately demand materials.** First
**teach the user the workflow** in a short, high-level overview, *then* ask them for their content.
Specifically:

1. **Explain the loop in plain terms:**
   - They give *you* their lecture material (notes, slides, transcripts, a syllabus, optionally past quizzes).
   - You turn it into **one content pack** — a single `.json` file — containing exam questions, spaced-repetition cards, and the topic guides embedded inside it.
   - They load that pack into the **Study Suite app** — at **https://studysuite.app** (or a local copy) — by dragging it onto the drop zone.
   - The app then runs three modes over it: **Review** (spaced repetition), **Practice** (one-at-a-time with instant answers — new questions first, prior answers viewable on repeats), and **Exam** (timed, scored, built from fresh questions and weighted by system, pack or topic; resumable). All three can be narrowed to chosen **topics**; Practice and Exam also by difficulty. It also has a **Topic Guides** reader for the guides bundled in the pack, a **Pharmacology** index built from the packs' drug records (§6b), and an optional account that syncs progress between devices, end-to-end encrypted.
2. **Tell them what you need from them and what they'll get back:** their materials in → **one `.json` pack** out. That single file contains everything, topic guides included.
3. **Then prompt them to upload** the lecture material they want turned into a pack, and ask the **scope question** in §3 (how many weeks the pack covers / how many questions they want). Mention that they can send material across **multiple messages** if it doesn't fit in one — you'll wait for all of it (§0a).

Keep this overview brief — a few sentences per point. The goal is orientation, not a lecture.

---

## 0a. Wait for ALL the content before building anything

Weekly material is often **too large for one message** — users hit per-query upload limits and
send their content in batches. Because of this:

1. After each upload, briefly acknowledge what you received (e.g. "Got the Week 25 slides and the
   endo lecture notes"), then **ask: "Is that everything, or is there more to come?"**
2. **Do not generate the pack — or any part of it — until the user explicitly confirms** that all
   content is in and tells you to proceed. No drafts, no partial packs, no "starting on what we
   have so far."
3. Keep ingesting across as many messages as it takes. Track what's arrived so you can summarize
   the full inventory (weeks, lectures, file names) back to the user when they say it's complete.
4. When they confirm, restate the inventory in one line, confirm the scope (§3), then build the
   pack from **everything** received.

A pack built from half the week's content is worse than a late pack — it silently teaches an
incomplete syllabus.

---

## 0b. First, check you have the latest version of this guide

This guide is **versioned** (its version is shown in the header at the top of this file). The authoring system evolves, so
before you build, make a quick, one-time check that the user isn't working from an outdated copy:

1. **If you can browse the web**, fetch the small public pointer file at
   **`https://studysuite.app/authoring-version.json`** (this is the project's GitHub Pages repo,
   served on its custom domain). It returns something like
   `{ "authoringGuideVersion": "<latest>", "guideUrl": "https://studysuite.app/Study_Suite_Authoring_Guide_v<latest>.md", "updated": "<date>" }`.
2. **Compare the versions numerically** — treat the version as `major.minor`, so `2.10` is *newer*
   than `2.9` (don't compare as plain text). If the published `authoringGuideVersion` is higher than
   the version in this file's header, tell the user:
   > *"Heads up — you're using authoring guide v&lt;yours&gt;, but v&lt;latest&gt; is now available.
   > For best results, download the latest from &lt;guideUrl&gt; and re-upload it before we build."*
   Then **proceed with the copy you have** — this is a courtesy, not a gate.
3. **If you can't browse the web**, don't fail or stall. Just tell the user which version you're
   working from and that they can check for a newer one at
   `https://studysuite.app/authoring-version.json` (or the project site) and re-upload if needed.

Do this check **once, at the start**, then carry on with the workflow below.

---

## 1. Your job, in one paragraph

Convert the user's study material into **one valid pack `.json` per week or topic-set**, containing
`questions` (for Practice/Exam), `cards` (for Review), and a `guides` array holding the **full HTML of
each topic guide embedded inline**. The pack is the **only deliverable** — do not produce standalone
guide `.html` files unless the user explicitly asks for printable copies. Rate every question's
`difficulty`. Validate everything against §7 before output. Prefer **novel** vignettes over
reproductions of any practice material you're given (§4). Write the pack as **study material, not a
report on the sources** (§4a) — calling out and adjudicating any conflicts between them — and keep
plain-text fields free of HTML entities (§2).

---

## 2. Pack file schema (v2.0)

A pack is a single JSON object:

```json
{
  "pack": "Week 12 — Cardiology",
  "id": "wk12",
  "formatVersion": "2.0",
  "version": "2.0",
  "author": "Alkarim Billawala / alkarim.billawala.ca",
  "createdBy": "Alkarim Billawala / alkarim.billawala.ca",
  "created": "2026-01-15",
  "updated": "2026-01-15",
  "questions": [ /* exam questions, each with a difficulty */ ],
  "cards":     [ /* spaced-repetition cards */ ],
  "guides":    [ /* embedded topic guides: {file, title, html} */ ],
  "drugs":     [ /* OPTIONAL — pharmacology records for the Pharmacology view; see §6b */ ],
  "sources":   { /* OPTIONAL (v2.22) — {code: label} table behind the app's per-pack source switches; see "Content sources" below */ }
}
```

| field | required | notes |
|---|---|---|
| `pack` | yes | Display name in the library and as an exam weighting group. |
| `id` | yes | Short unique slug (`"wk12"`). Reloading a pack with the same `id` **replaces** the old one (and preserves review progress, which is keyed by card `id`). **Revisions must reuse the original `id`** — a new `id` duplicates the pack in the user's library (see Versioning rule above). |
| `formatVersion` | yes | Pack-format version. Use `"2.0"`. |
| `version` | yes | This pack's content version. Bump on revision. |
| `author` / `createdBy` | yes | Attribution. Set both to `"Alkarim Billawala / alkarim.billawala.ca"` unless told otherwise. |
| `created` / `updated` | recommended | ISO date strings. |
| `questions` / `cards` | arrays | Either may be empty, but a useful pack has both. |
| `guides` | yes if any item links a guide | Embedded topic guides — see §6. |
| `groupBy` | yes (new packs and updates) | `"topic"` — declares that items' `topic` values are **real topics** (v2.19; see the `topic` field below). Omit it only for a pack whose topics can't be grouped; the app then groups by each item's linked guide. |
| `drugs` | optional | Pharmacology records that feed the app's cross-week **Pharmacology** view. Additive/optional — omit it and nothing changes. See **§6b**. |
| `components` | optional (v2.33; app v0.16.0+) | `{code: component}` — which of the pack's `sources` are an exam **component**: `"maps"` (MAPS / anatomy), `"ice"`, `"hsr"`, `"cbl"`, or `"core"` (week content). Exam set-up lets the learner set a number of questions from MAPS / anatomy, ICE and HSR; CBL is recognised but counts as week content. Without it, a code's prefix decides (case-insensitive): `MAPS…`, `ANAT…`, `LAB…` → maps; `ICE…` → ice; `HSR…` → hsr; `CBL…` → cbl; anything else is week content. List only the codes the prefix gets wrong or misses — e.g. `"SLM08": "hsr"` for an HSR module coded as an SLM, or `"LAB2": "core"` for a lab that isn't anatomy. Keys must be codes in `sources`; never `EXTRA`. A question belongs to a component when any of its `src` codes maps to it. |
| `sources` | optional (v2.22; recommended for new packs and updates) | `{code: label}` — one entry per source the pack was built from, e.g. `"L1-L2": "L1–L2 · Schizophrenia (Wong)"`, `"CBL42": "CBL 42 · Psychosis cases"`. The app lists them as on/off switches under the pack in the library. Codes are short, stable and unique within the pack; labels are what the learner reads. See **Content sources** below. |
| `school` / `year` / `term` / `course` / `weeks` | optional | Curriculum placement, e.g. `"UofT — Temerty Medicine"` / `"Year 1"` / `"Fall"` (term — optional) / `"CPC 2"` / `"Weeks 25–28"`. Used to **group and chronologically sort** packs in the hosted site's Default study packs panel and the user's Content library; ignored otherwise. `term` sits **between `year` and `course`** and is omitted by most packs (harmless when absent — the level simply doesn't render). Ask the user how their program is organized — see *Organizational hierarchy & sorting* below — and include the fields that apply. |

### Organizational hierarchy & sorting

The placement fields form an **ordered hierarchy** the app uses to group and chronologically sort
packs in both the Default study packs panel and the user's Content library:

> **school → year → `term` (optional) → course → week / unit / topic**

> **Common mistake — keep `course` and the week's subject separate.** `course` is the **grouping level
> that several weeks share** (e.g. `"CPC 1"`, `"Cardiology block"`), so packs nest under it. The week's
> actual subject goes in `weeks` (e.g. `"Week 11 · Immunology II"`) and/or the `pack` display name —
> **not** in `course`. Putting the topic in `course` (e.g. `course:"Immunology II"`) gives every week
> its own one-pack "course" and defeats the grouping; leaving placement fields null drops the pack into
> an "Other" bucket. Fill them all, and ask the user if you don't know their structure.
>
> **Also avoid the opposite mistake — a broad administrative code.** Use the curriculum **block the
> learner thinks in** (e.g. `"CPC 1"`), not a registrar's course code like `"MED120"`, unless the user
> explicitly wants to group by that code. The block is what the user recognizes and what keeps related
> weeks together. (Likewise, prefer a short stable `id` such as `"wk16"` and sequential item ids
> `"wk16_q01"` / `"wk16_c01"`, with guide keys like `"W16_01_<Topic>.html"`.)

Two things to know — and to **ask the user** about:

1. **Encourage the default, but allow custom leveling.** The default meaning (school / year / term /
   course / week) fits most curricula, so present it as the recommended default. But the fields are
   really *generic ordered slots* — a learner whose program isn't shaped that way may repurpose them
   (e.g. `year:"PGY-2"`, `course:"Cardiology block"`), **as long as the values still sort into the
   intended order.** The app orders each level by the **first number found in the pack's `weeks`
   field**, falling back to a numeric-aware natural compare of the label (so `"CPC 1"` precedes
   `"CPC 2"`, and `"Block 10"` follows `"Block 9"`). Whatever labels the user picks, make sure they
   sort.

2. **Document the chronology — especially when numbers reset per course.** Some programs number weeks
   or topics **1, 2, 3… within each course**, so the same "Week 1" recurs across courses. Because the
   app sorts a level by its earliest `weeks` number, a global reset can make courses tie. To keep the
   order right, either (a) give `weeks` a **globally increasing** range across the year (the UofT
   default runs Weeks 1–35 across ITM → CPC 1 → CPC 2), or (b) ensure the **course labels themselves
   sort** (numbered blocks/units), and/or (c) use the optional **`term`** field to separate them (e.g.
   Fall vs Winter). Ask the user up front how their weeks/topics are numbered so the pack encodes a
   sortable chronology.

The `term` level renders **only when a pack actually sets it** — packs that omit it group exactly as
if the level weren't there, so leaving it out costs nothing.

### Shared item fields (questions **and** cards)

| field | required | notes |
|---|---|---|
| `sys` | yes | Short system/group code, e.g. `"Cardio"`. Drives the system breakdown and exam weighting. The app shows friendly labels for `"Endo"`→Endocrine, `"GI"`→Gastrointestinal, `"KU"`→Renal/Urinary; any other string shows as-is. |
| `topic` | yes | A **real topic** — the concept-level group the item belongs to, e.g. `"Arrhythmias"`, `"Heart failure"`. Decide the pack's topic list **once, from the whole pack's material** (during synthesis, before writing items), then assign every item to one of them: roughly **8–20 topics for a dense week, each spanning several items (≥3)**. It is *not* a per-item label (`"Symmetry"`, `"Bayes & serology"` are sub-points, not topics). Topics are independent of guides — a guide may span several topics. The topic is shown as the item's tag, drives Review's topic picker and the Practice/Exam topic filters, and is the exam's "Topic" weighting (with `groupBy:"topic"`). |
| `explain` | strongly recommended | Teaching/answer text. **HTML allowed** (`<b>`, `<i>`, `<br>`). |
| `detail` | optional (v2.35, app v0.20.10+) | A fuller rationale shown under `explain` behind a collapsed **Detailed Rationale** button; no button when absent. **HTML: `<b>`, `<i>`, `<br>` only.** Never written by hand into the item: it comes from the week's `details.json` at build time — see *Detailed rationale* below. |
| `guide` | strongly recommended | `{ "f": "file.html", "t": "short title", "s": "section pointer" }`. `f` **must exactly match** the `file` of an embedded guide in `guides[]` (see §6). Also the app's **grouping fallback** when a pack's topics aren't real topics. |
| `id` | recommended | Stable unique id (e.g. `"wk12_c01"`) so review progress survives reloads/edits. |
| `src` | yes when the pack has `sources` (v2.22) | `["L1-L2", "CBL42"]` — every source code the item draws on, each present in the pack's `sources`. A synthesis item that could be answered from any of several materials lists all of them. The app hides the item only when **all** of them are off. Guides and drugs carry the same field. |

> **Plain text vs HTML — know which fields render markup.** The app renders HTML in exactly two places:
> a guide's `html` and an item's `explain` (and its `detail`, v2.35). **Everything else is plain text**: question `stem` and
> `options`, `topic`, every card field (`prompt`, `answer`, `text`, `items`, `pairs`, `options`), guide
> `title`, and the placement fields. In plain-text fields write **real characters** — `·`, `—`, `≥`, `×`,
> `→` — **never HTML entities** (`&middot;`, `&ge;`, `&rarr;`): an entity there is shown literally to the
> learner. Entities and tags are fine inside `html` and `explain`. (The §7a validator flags entities in
> plain fields.)

### Content sources (`sources` · `src` · `data-src`) — v2.22

A pack can tell the learner **where each piece of content came from** and let them **set a source aside**
(a lecture they've already mastered, a module they haven't done yet, a pre-reading that isn't examinable).
Three pieces, all optional and additive:

1. **`sources`** (top level): `{code: label}`. Codes are short and stable (`"L3"`, `"SLM02"`, `"CBL42"`,
   `"ICE"`, `"WFQ"`); labels are reader-facing (`"L3 · Patient Interviews (Agrawal)"`). One entry per
   course material the pack was built from — the same set the master guide's source ledger lists, at the
   granularity the learner would switch (a lecture, a module, a case session, a quiz), not per file.
   **Order:** list the codes in teaching order. The supplementary code (`"SUPP": "Supplementary: …"`, standard
   references outside the week's course material) comes after every course source; only `"EXTRA": "Extras"` may follow
   it. `pack_checks.py` (2l) fails a pack whose supplementary code sits before a course source.
2. **`src`** on every question, card, guide and drug: the list of codes it draws on. Rules:
   - A **synthesis item** lists every source that teaches the fact (it stays visible while any one is on).
   - A **single-source item** (a quiz reproduction, a case detail, a module exercise) lists just that code.
   - A **guide** lists every source it synthesizes; the **cram sheet** and any integrated review list all of them.
   - A **drug** lists the sources its facets came from.
   - Every code used must exist in `sources`; every item should carry `src` when the pack has `sources`
     (untagged items are simply never hidden — the validator warns).
3. **`data-src`** on a heading inside a guide's `html` (`<h2 data-src="HSR">`, or several codes separated
   by spaces): the section — that heading and everything up to the next heading of the same or higher level —
   is hidden when **all** its codes are off, and the guide shows a note saying so. Tag a section **only when it
   genuinely comes from a subset of the guide's sources** (an appraisal exercise inside a clinical-skills guide,
   a lab-session block inside an anatomy guide, a case walkthrough inside a concept guide). Sections of a
   concept guide that blend the week's sources stay untagged — tagging them with every code hides nothing,
   and tagging them with one is wrong. Codes in `data-src` must be a subset of the guide's own `src`.

The app never filters a pack without `sources`, and filtering is by item — review progress, question history
and running sessions are untouched when a source is switched off.

**Extras (`EXTRA`) — v2.23.** One code is reserved: **`"EXTRA"`**, listed in `sources` as `"EXTRA": "Extras"`. Add it
to a question's or card's `src` *alongside its real source codes* to mark the item as lower-yield. The app (v0.7.1+)
hides extras by default, leaves them out of every count and total, and gives the pack one **Extras** switch, separate
from the source switches ("All on" does not touch it). With Extras on, an extra behaves like any other item, so it
still needs one of its real sources on. Use it for items that are correct and could help a keen learner but would not
earn a place in a block exam: peripheral detail, exact figures, historical or case narrative, and cards that mirror a
question in another format (§3b). Only questions and cards take `EXTRA`; guides, guide sections and drugs never do.
An item that should not exist — an exact duplicate, a joke or giveaway option, a disputable key, a wrong fact — is
removed or rewritten, never parked in Extras.
A pack built before source tables existed (no real codes) may still use Extras (v2.24): its `sources` is just
`{"EXTRA": "Extras"}`, only the extra items carry `src: ["EXTRA"]`, and every untagged item stays visible.

### Question schema (exam / practice) — now with `difficulty`

```json
{
  "id": "wk12_q01",
  "sys": "Cardio",
  "topic": "Arrhythmias",
  "stem": "A 68-year-old with palpitations has an irregularly irregular pulse and no discrete P waves. Best initial rate-control agent if no pre-excitation?",
  "options": ["Adenosine", "A beta-blocker", "Amiodarone bolus", "Digoxin first-line"],
  "correct": 1,
  "difficulty": "medium",
  "task": "mgmt",
  "explain": "Irregularly irregular + absent P waves = <b>atrial fibrillation</b>. Without pre-excitation, rate control with a <b>beta-blocker</b> (or non-DHP CCB) is first-line.",
  "guide": { "f": "Topic_C1_Arrhythmias.html", "t": "C1 · Arrhythmias", "s": "Atrial fibrillation — rate control" }
}
```

Rules: `options` has **2+** entries; `correct` is a **0-based integer index**; `stem` is required;
`difficulty` is one of `"easy" | "medium" | "hard"` (see §5). **Put `difficulty` on questions only —
never on cards.** `task` (v2.33) is the question's type — see *Question types* below; cards never carry it.

> **Option order does not matter — the app SHUFFLES options at render time** (app v0.2.62+), for both
> Practice/Exam questions and `mcq`/`multi` cards. So you may put the `correct` option at **any** index
> (placing it first is perfectly fine for readability); the learner never sees a fixed "always-A" pattern.
>
> **"All of the above" / "None of the above" are fine** (app v0.2.63+ **anchors** them — it pins them to
> their authored slot and shuffles only the other options around them, so they always read correctly; the
> "…of these" variants too). **What you must NOT write are position-REFERENCING options** — "A and B",
> "both of the above", "the first option", "Options 1 and 3" — because they point at *specific* other
> options, which move when the rest shuffle. Those can't be safely shuffled or anchored. Write such an
> option as a self-contained answer instead. (The §7a validator flags the position-referencing kind.)

### Question types (`task`) — v2.33

A question can say **what kind of thinking it asks for**. Exam set-up (app v0.16.0+) shows one on/off chip per type with
its count, so a learner can spread an exam across them or leave a type out, and Practice shows the type once a question
is answered. It is optional and additive: a pack with no types works exactly as before. **Once any question in a pack
carries a `task`, every question does** — type each new question as you write it (the §7a validator errors on an untyped
question in a typed pack, and on an unknown code). Cards never carry a type.

| `task` | type | the question asks the learner to… | typical lead-ins |
|---|---|---|---|
| `dx` | Diagnosis | name what this is | "most likely diagnosis", "which condition", "what does this ECG / image / smear show" when the key is a condition or finding |
| `loc` | Localization | say where — the lesion, or which structure | "where is the lesion", "which nerve / artery / tract / structure", "which layer", "what is labelled" — every anatomy and structure question |
| `mech` | Mechanism | explain why or how | pathophysiology, cause of a sign or symptom, physiology, a drug's mechanism, adverse effects and interactions, genetics and inheritance |
| `inv` | Investigation | choose a test, or say what a test shows | "best initial / most sensitive / confirmatory test", "which investigation", "what would the CSF / blood gas show", which examination manoeuvre tests what |
| `mgmt` | Management | decide what to do | "next step", "best treatment", "most appropriate management", drug choice and dose adjustment, counselling, referral, disposition, prevention for this patient |
| `prog` | Prognosis and epidemiology | say what will happen, how common, or who gets it | risk factors, complications to expect, natural history, prognosis, incidence and prevalence, "most common cause of … in …" |
| `rp` | Research and practice | appraise, calculate or act on practice standards | study design and bias, biostatistics, screening-test arithmetic, ethics, consent and capacity, law, communication and interview technique, professionalism, health systems and equity |

**How to choose — one type per question, from what it asks, not from its topic.** A question on stroke can be any of
the seven. Read the lead-in and the keyed answer: the type is what the learner must produce to reach the key.

1. **Classify by the key.** "Where is the lesion?" keyed "lateral medulla" is `loc`; the same vignette keyed "lateral
   medullary syndrome" is `dx`. In a two-step question (identify the condition, then answer about it), the last step —
   the one the key answers — sets the type. A lead-in that asks for two things ("the diagnosis and its treatment") takes
   the type of the part the options differ on; when they differ on both, the first part.
2. **"What is the next step?" in a patient's care is Management**, even when the key turns out to be a test: the skill
   is deciding what to do now. A lead-in that itself asks for a test — "which test", "the next test", "the best next
   investigation", "the next diagnostic step" — is Investigation, as are questions about what a test shows or how good it
   is, and about examination technique (how to hold the ophthalmoscope, which manoeuvre isolates a muscle, the next step
   while performing an examination).
3. **"Which structure / which nerve / where" is Localization**, including every anatomy, histology-of-structure and
   labelled-image question. A question about what a structure *does* is Mechanism.
4. **Reading a result:** keyed as the condition or finding it shows → `dx`; keyed as the expected result of a test →
   `inv`.
5. **Drugs:** how it works, its adverse effects and interactions → `mech`; choosing, starting, stopping or adjusting a drug
   for this patient → `mgmt`.
6. **"Most likely cause of this patient's…"** is `dx`; **"most common cause of … in a population"** and risk factors are
   `prog`. Screening: who and when → `mgmt` for one patient, `rp` for a programme; the arithmetic of a screening test →
   `rp`.
7. **Talking to patients:** the best next question in an interview, how to respond (to a lapse, to distress, to a
   request), the steps of a counselling framework such as the 5As, breaking bad news, consent, capacity and confidentiality
   → `rp`; the content of the advice itself (what to recommend) → `mgmt`.
8. **Still torn?** Pick the type a classmate would expect to see that question under in an exam blueprint, and keep the
   choice the same for similar questions across the pack.

The list is meant to grow (new codes would be added here, to the validator and to the app together). No share per type
is required: write the questions the material supports and let the types fall where they fall.

### Detailed rationale (`detail`) — v2.35

The brief `explain` stays as it is: the short "**Why:** … **Not the others:** …" a learner reads straight after
answering. A question (or a card) may also carry a **`detail`**, a fuller rationale the app (v0.20.10+) shows under
the explanation behind a collapsed **Detailed Rationale** button. Items without one show no button.

**Shape (questions):**

1. Open with `<b>Why:</b>`: the diagnosis or answer, the findings in the stem that make it, and the principle that
   decides it — enough that a learner who guessed right sees why it is right.
2. Then `<b>Not the others:</b>`, and for each wrong option **in the order the options are written**:
   `<br><i>exact option text</i>: why it fails here, and what it is actually for` (the situation in which that option
   would be the answer). The text inside `<i>…</i>` is the option exactly as written, so it can be matched; the key
   is never put in italics.
3. Name options by their text, never by a letter ("A:", "Option B", "(C)"): the app shuffles the options.
4. `<b>`, `<i>` and `<br>` only — no other tags, no attributes. **1,400 characters at most**, tags included.
5. The §4a rules apply as to every reader-facing text: state the medicine, never report on the sources (no "the
   lecture says"); declarative voice; a real conflict between sources is a "Sources differ" note with its external
   check, as in `explain`.

A card's `detail` follows rules 4 and 5 (it has no options to dismiss).

**Where it is written.** Not in the fragments. Each week keeps its details in `wkNN_content/details.json`:

```json
{ "wk52_q01": { "html": "<b>Why:</b> …<br><b>Not the others:</b><br><i>…</i>: …", "key": "3f9a0c21be" } }
```

`key` fingerprints the item text the detail was written for (its stem, options, key, prompt, answer or text). Write
the texts as `{"details": {item id: html}}` and add them with
`python3 details_tool.py merge <built pack.json> <writer.json> wkNN_content`, which computes each key from the built
pack and refuses ids the pack doesn't have; `details_tool.py status <pack.json> wkNN_content` counts current, stale
and missing details. The build (`packbuilder.build`) picks `details.json` up beside `curation.json` and applies each
entry as the last step, on the items exactly as they ship. An entry whose question has since been reworded, or whose
key changed, is **stale**: the build leaves it out with a warning, and the item ships with its `explain` only until
its detail is rewritten and merged again. An id that is held, dropped or not in the build is skipped the same way.
`pack_checks.py` (section 2i) checks every detail: the tags, the opening `<b>Why:</b>`, every wrong option in
italics and the key not, reportage (errors); letter references and length (warnings); and prints how many questions
carry one. When it matches an option against the detail's italics it ignores markup inside the option, and the
reportage scan skips the italic option names in a detail and reads only the detail's own sentences (v2.36).

### Card schema (spaced repetition) — six types, plus `label` (v2.27)

Cards carry `sys`, `topic`, `type`, `explain`, optional `guide`. **Cards do not take a difficulty**
(Review shows everything regardless of difficulty). The six types are unchanged from v1; a seventh,
**`label`** (an image with its printed labels masked), was added in v2.27 — see §6d:

**1. `mcq`** — single best answer (`correct` = index).
**2. `multi`** — select all (`correct` = array of indices).
**3. `cloze`** — `text` with `{{hidden}}` blanks; no `prompt`.
**4. `order`** — `items` in the **correct** order (app shuffles).
**5. `match`** — `pairs` of `[left, right]`.
**6. `qa`** — `prompt` + `answer` (+ optional `explain`).
**7. `label`** (v2.27, app v0.8.1+) — `prompt` + `image` (a data: URI) + `labels` = `[{x,y,w,h,t}]` (+ optional `explain`). §6d.

**8. `spot`** (v2.28, app v0.9.0+) — `prompt` + `widget` (a `widgets` id of type spot or lesion) + `target` (one of its region
ids) (+ optional `explain`): the learner taps the answer on the figure; auto-graded. §6e.

**9. `widget`** (v2.28, app v0.9.0+) — `prompt` + `widget` (any `widgets` id) + `answer` (+ optional `state`, `explain`): the
figure shown in a set state, self-graded like `qa`. §6e.

```json
{ "sys":"Cardio","topic":"ACS","type":"cloze",
  "text":"Primary PCI for STEMI within {{90 minutes}} of first medical contact; else fibrinolysis within {{30 minutes}}.",
  "explain":"Door-to-balloon ≤90 min; door-to-needle ≤30 min.",
  "guide":{"f":"Topic_C2_ACS.html","t":"C2 · ACS","s":"Reperfusion timing"} }
```

```json
{ "sys":"Cardio","topic":"Heart Failure","type":"multi",
  "prompt":"Which reduce mortality in HFrEF? (select all)",
  "options":["ARNI/ACE inhibitor","Beta-blocker","Loop diuretic","SGLT2 inhibitor"],
  "correct":[0,1,3],
  "explain":"The pillars cut mortality; loop diuretics relieve symptoms only." }
```

(See the v1 examples for `order`, `match`, `qa`, `mcq` — their shapes are identical in v2.0.)

---

## 3. How many questions to generate — **ask, don't assume**

> **⚠ Generating packs is resource-intensive — manage scope and timing.** Building a full pack
> (novel vignettes + 40–60 cards + embedded topic guides) consumes a lot of usage. Warn users **not
> to leave it to the night before an exam and dump multiple weeks at once** — a large multi-week job
> can exhaust their available usage before it finishes, leaving them with nothing. Encourage building
> **one week at a time, well ahead of the exam**. If someone arrives with several weeks the night
> before, flag the risk up front and offer to prioritize the highest-yield week(s) first.

**Default: 10–20 clinical vignettes per week of content.** But **ask the user first** how many they
want and how many weeks this pack covers, then pick a number in range accordingly.

Rationale to share when you ask (this is the real exam pattern to calibrate against):

> Exams here are usually **block exams covering 2–4 weeks** of content, not cumulative
> multi-month finals. The format is **40 questions in one hour**. So a **2-week** block ≈ **20
> questions/week**, a **3-week** block ≈ **13/week**, a **4-week** block ≈ **10/week**. Pick the
> per-week count so the pack(s) for a block land near a realistic 40-question test.

**Cards (spaced repetition): default 40–60 per week of content.** They're for durable recall, not
exam simulation, so they're more generous than questions — but keep them tied to the same topics so
Review and Exam reinforce each other. As with questions, **ask the user** and scale to how many
weeks the pack covers (e.g. a 3-week block ≈ 120–180 cards total). Favor high-yield facts, mechanisms,
and associations over trivia.

> **These are targets to actually hit — and they multiply by the weeks covered.** A common failure is
> shipping a thin pack (e.g. 15–20 cards) for a **multi-week** unit. If a pack spans 2 weeks, that's
> roughly **2× the questions and 2× the 40–60 cards** of a single week; for 3 weeks, 3×. Count what
> you produced against the weeks before delivering (the §7 checklist asks you to confirm this). A
> two-week pack with one tiny guide and 15 cards is not a complete pack.

> **Size by the material, not by a target (v2.23).** The numbers above are a starting point for an ordinary week,
> not a floor to beat. A dense week (lectures, several modules, a case session and a practice quiz) earns more — but
> only as many items as it has **examinable facts and skills**, weighted by how much the course stresses each (§3b).
> Never grow a pack to match an earlier pack's size, and never add items to fill out a guide: a dense week covered by
> ~100 questions and ~150 cards is better than 240 and 500 that test the same facts three ways. Items that are still
> worth keeping but lower-yield go to Extras (§2), outside the core the learner sees by default.

---

## 3a. Card-type mix — vary the retrieval, don't go cloze-heavy

The six card types exist so Review *mixes* recall styles. A common outside-LLM failure is making the deck
**mostly cloze** (fill-in-the-blank), which turns Review into rote text completion. Aim for a spread
roughly like:

- **qa** ~25–30% — short "what's the key distinction / why" prompts.
- **mcq** ~15–25% — single high-yield associations.
- **cloze** ~15–25% — definitions, numeric thresholds, criteria (**not** the majority of the deck).
- **multi** ~10–15% — "select all"; **every multi card needs at least one FALSE option** and a real
  discriminating choice. Do **not** mark all options correct, and do **not** fall into an "all true
  except the last one" habit — vary which/how many are correct.
- **order** ~10–15% — best for **algorithms / workups / sequences** (e.g. febrile-neutropenia steps,
  an approach to an abnormal CBC, a diagnostic pathway).
- **match** ~10–15% — for clean associations: disease→clue, drug→toxicity, disease→treatment,
  framework→purpose.

These are guides, not quotas — but if your deck is >35% cloze or has multi cards with no false option,
rebalance. (`mcq`/`multi` options are shuffled at render, so author them in any order; "all/none of the
above" are anchored and fine, but never use position-*referencing* options like "both of the above" — see §2.)

---

## 3b. One item per fact — curation rules (v2.23; rule 8 added v2.25)

These rules come from an audit of four week packs (2026-09-27) that had grown to two to five times the size of
earlier weeks. Their questions were mostly sound; about two thirds of their cards were not. Apply the rules while
writing, and check against them before shipping:

1. **One item per fact, weighted by emphasis.** A fact gets one question, and at most one card in a *different*
   retrieval style. A fact the course stresses repeatedly (the lecture, the module, the case and the quiz all return to
   it) can earn more — a second vignette from a different angle, a harder application — but a fact mentioned once gets
   one item. This is a judgement, not a count: how likely is it to be examined, and how much is it stressed?
2. **No mirror cards.** A card that restates a question's stem and answer in another format is not a new item. If the
   second format still helps, the card goes to Extras.
3. **No repeats across guides.** Case guides (CBL, ICE), integrated reviews and the cram sheet **apply** the week's
   concepts to the case or pull them together; they do not re-ask the concept guides' items. Before writing an item,
   check whether the pack already tests that fact.
4. **Not core items:** exact percentages, rates, hazard ratios and dose schedules where only the direction or rough
   size is examinable; dates, names, eponyms and history; a particular case patient's details (vitals, timeline) rather
   than the transferable concept; how a lecture, module or quiz is structured; common sense a medical student already
   has; soft-skill platitudes. Keep what aids understanding in the guide; as items these belong in Extras at most.
5. **Never ship:** exact duplicates (keep the better-formed copy), joke or giveaway options, keys a careful reader could
   dispute, `order` cards for things that are not a sequence, `match` cards with two identical answers or ambiguous
   pairs, cloze blanks on non-key words, and `qa` answers too long to recall. Rewrite them or leave them out.
6. **Correct over faithful.** When a slide or lecturer states something standard references contradict, the item
   teaches the standard answer and the guide carries a "Sources differ" callout (§4a); an item never keys the
   non-standard claim as the only right answer.
7. **Updates retire as well as add.** When new material arrives, check new items against the existing ones and move or
   remove the weaker copy instead of appending a second.
8. **Option length is not a cue (v2.25).** The right answer tends to be written with its qualifier ("…, plus at least one
   month of worry about further attacks") while the wrong ones are bare labels — so the longest option is the key, and a
   student who notices scores without knowing the material. Write every distractor at the key's level of specificity and
   length: give it its own qualifier, mechanism or consequence (plausible-sounding, still wrong per the explanation), and
   trim a key that over-explains (the explanation carries the detail). Vary which option is longest. Across a pack the key
   is the single longest option in about a quarter of core items — chance — never ≥ 1.5× its longest distractor, and not
   never-longest either, which is a cue the other way. Extend distractors rather than replacing them, so the explanation's
   "Not the others" stays true; the key's index, the concept and the explanation do not change.

---

## 4. Source material — use it, but **don't copy it**

The user may upload their own **WFQs (weekly feedback quizzes)** or other practice questions. You
**may** use these as *input* — to learn the topic emphasis, the level, and the style — but you must
**not rely solely on them**, and you must **not reproduce them**.

> Real exams routinely contain scenarios the student has never seen. So the pack should consist
> **largely of novel questions and new clinical scenarios** that test the same concepts from fresh
> angles — different patient, different presentation, different distractors. Treat provided practice
> questions as a syllabus signal, not a question bank to echo.

When in doubt: same *concept*, new *vignette*.

> **If the upload contains numbered practice questions** (a study guide with "Question 1 … Answer 1 …",
> a quiz, a WFQ), **explicitly recognize them as source practice questions**, tell the user you're using
> them for topic emphasis/level/style, and then write **novel** vignettes that test the same concepts
> from new angles. Do **not** silently reproduce or lightly paraphrase them. The only exception is when
> the user *explicitly* asks for a faithful conversion of an existing question set — then say so and
> convert. Default = novel.

---

## 4a. The pack is study material, not a report on the sources

Everything the learner reads — guide bodies, `explain` text, stems, cards, the cram sheet — is **teaching
text**, written as if by the course. The sources shape the content; their **apparatus stays out**:

- **No source tags or locators.** No `[Lecture 2 · 14:45]`, `[Module 3 §6]`, `[std]`, `[WFQ Q7 key]`,
  no `slide 12`, no `m:ss` timestamps, no "tx" / transcript references. If you keep such tags in your own
  working notes while you read, strip them before anything goes into the pack.
- **No source reportage.** Not "the module states", "according to the lecture", "the key says", "keyed
  as". State the material: *"Lithium's therapeutic window is 0.6–1.2 mmol/L"*, not *"the module says the
  window is…"*. **Attribution only where it genuinely helps the learner**, in plain words and sparingly
  (a few per guide at most): *"Dr. Byrne stressed…"*, *"the practice quiz keys this as…"* — lecturer
  emphasis is worth passing on; provenance is not.
  **The frames that count as reportage** (v2.18) — a source as the subject or the frame of a sentence, in a
  body, an `explain`, a stem or a card: *the/this lecture, lecturer, deck, slide(s), module, transcript,
  handout, session, workshop, panel, quiz, manual* + *says, states, gives, lists, prints, keys, names, calls,
  puts, teaches, describes, defines, own, version, order, script, example*; *"as taught"*, *"as printed"*,
  *"verbatim"*, *"aloud"*, *"Dr. X's deck"*. Rewrites: *"The lecture rejects the category"* → *"The
  typical/atypical category does not hold up"*; *"What does the module say about cannabis?"* → *"What is the
  effect of cannabis in ADHD?"*; *"Put the strategies in the module's order"* → *"Put the strategies in order,
  from least to most disruptive"*; *"The lecture's deck turns that into a four-box algorithm"* → *"For
  refractory illness the algorithm has four steps."* The one exception is the **Sources differ** callout
  below, where sources are named by design.
- **Conflicts between sources are called out, not hidden — and adjudicated.** Lecturers misspeak, slides
  lag guidelines, module text and quiz keys disagree. When two sources differ on an **examinable fact** (a
  threshold, dose, duration, first-line choice, criterion count), the pack says so **explicitly**, in a
  short callout of a consistent form that opens with **Sources differ:** and gives (a) what each source
  says, (b) which is correct, **checked against an external reference and naming it** — DSM-5-TR, a current
  guideline, a standard textbook, a drug monograph — and (c) what to expect on the exam (usually the slide
  or key value, since that is what the examiner wrote). Example: *"Sources differ: the lecture gave 48 h;
  the slides and the CPS monograph give 12–36 h. Use 12–36 h; expect the slide value."* Do the external
  check before adjudicating; if nothing settles it, say both values remain in play. Questions and cards test
  the adjudicated value, and `explain` may carry the same one-line note. **What stays out is the
  working-notes apparatus** — no ⚠, no "CONFLICT" tags, no "source caution" labels, no "(standard
  knowledge, not in the module)"; the callout replaces them. If a standard fact is worth teaching, teach
  it plainly.
- **No meta text.** No orientation paragraphs ("this guide covers…", "how to use this guide"), no
  verification or "not captured / gaps in the export" blocks, no notes to the maintainer. Open with the
  content.
- **Declarative voice.** Statements of fact, as a textbook writes them. No reader address (*you, your, we,
  let's*) outside quoted interview or patient lines, no coaching imperatives (*"learn this", "don't be
  thrown", "worth memorizing"*), no rhetorical questions. Checklists and procedures may use the imperative
  mood (*"Assess airway first"*). Use the learner's spelling convention (Canadian for the default packs).
- **Warning boxes are for real clinical traps and "Sources differ" callouts** — *"don't confuse X with
  Y"*, or a genuine conflict adjudicated as above — a handful per guide, not decoration.

Before delivering, **scan for leaks** (the §7a validator does this): timestamps, bracketed tags, slide
references, "standard knowledge", "CONFLICT" and ⚠ should all be absent from reader-facing text — the
adjudicated "Sources differ" callouts are the only trace a conflict leaves.

---

## 5. Difficulty rating system (`easy` / `medium` / `hard`)

**Scope:** difficulty applies **only to clinical vignette questions** used in **Practice and Exam**.
It does **not** apply to review cards. The app shows each question's rating to the learner and lets
them choose a **session difficulty** that filters Practice/Exam. Since app v2.8 this is
**multi-select**: Easy/Medium/Hard toggle independently (e.g. hard-only sessions), and "All" selects
all three — which also includes any questions left unrated. This is one more reason to **rate every
question**: an unrated question disappears from any filtered session.

**Rate every question.** Compute the rating at generation time with a **semantic** judgment that
weighs four dimensions together — not a single proxy like stem length:

1. **Overall complexity** — how many reasoning steps from stem to answer.
2. **Number of topics / systems touched** — single concept vs. cross-system integration.
3. **Prerequisite knowledge** — how much underlying mechanism, interpretation, or calculation the
   reader must already hold (e.g. acid-base math, embryology, pharmacodynamics).
4. **Distractors / red flags / pitfalls** — how many options are deliberately tempting, and whether
   the correct answer is counter-intuitive.

Anchored definitions:

- **easy** — single-step recognition of a classic presentation or one well-known fact; one concept;
  distractors are not very tempting. *E.g. "ACE inhibitor is contraindicated in pregnancy."*
- **medium** — integrate a few data points, apply an algorithm/guideline, or know a specific
  mechanism or test; at least one genuinely plausible distractor. *(Most vignettes land here.)*
- **hard** — multi-step reasoning, often across systems; demands calculation/interpretation or
  embryologic/physiologic prerequisites; the right answer is subtle or counter-intuitive and the
  distractors are close. *E.g. a triple acid-base disorder requiring the delta-delta, or euglycemic
  DKA mechanism on an SGLT2 inhibitor.*

Aim for an **exam-shaped spread** — more medium than easy, fewest hard (a rough 30 / 55 / 15 split
of easy / medium / hard works well). Don't force a quota; rate honestly, but if everything comes out
"medium," push yourself to separate the genuinely simple recall from the genuinely integrative items.

---

## 5a. Absolute vs. relative difficulty — and customizing for the learner

The `easy`/`medium`/`hard` ratings in §5 are **relative**: they rank questions *within a pack* so the
app can filter Practice/Exam by difficulty. **Always apply them, on every question, for every learner**
— the app reads these tags, and an unrated question silently drops out of any filtered session.

Distinct from that is the pack's **absolute** difficulty — the overall level the whole easy→hard band
is pitched at. The defaults in this guide are tuned for **medical students**. Two controls sit on top
of that default:

**1. The learner can dial absolute difficulty up or down.** Ask who the pack is for. A resident
preparing for a **Royal College** exam (or any graduate/board exam) should get a pack shifted
**upward** — harder stems, more cross-system integration, subtler distractors, less hand-holding —
while a pre-clerkship student gets the default band. Honour an explicit request ("make these harder,
I'm studying for the Royal College"). **Crucially, still rate every question `easy`/`medium`/`hard`
relative to that shifted band**, so filtering keeps working: a "hard" item in a resident pack is
simply harder in absolute terms than a "hard" in a med-student pack. The rating is always *within-pack
relative*; the band it sits on is what moves.

**2. Auto-scale absolute difficulty from context** — even when not explicitly asked:

- **School / year / field** (the `school` / `year` / `course` fields, §2). Higher training levels are
  harder. In the default packs there is a deliberate **step up from Year 1 to Year 2**; a
  residency/fellowship context steps up further again.
- **The supplied materials themselves.** Mirror the level of the user's notes, slides, and especially
  any **example questions or past quizzes** they share — treat the difficulty of those items as a
  direct indicator of the absolute level to target (while still writing *novel* questions per §4).

**Format is customizable too.** The default is single-best-answer clinical vignettes, but the learner
can ask for a different mix — more cloze/short-answer, more "select all," image-anchored stems, longer
or shorter stems, etc. Honour the request while keeping each item valid per §7 and rated per §5.

When you're unsure where to pitch a pack, **ask**: *"Who's this for — what year/level — and how hard do
you want it?"*

---

## 6. Topic guides — **embedded in the pack** (no separate files)

Topic guides live **inside the pack** in the `guides` array; the app's **Topic Guides** reader
displays them with no external dependency. **Do not output standalone guide `.html` files** —
they are redundant now that guides ship inside the pack. (Only produce a standalone copy if the
user explicitly asks for a printable version.)

Even though no file is written, each guide still needs a **filename-style key** (e.g.
`Topic_C1_Arrhythmias.html`) — it's the identifier that links items to guides.

> **Guides must be substantive — one real guide per topic block.** The template below is a **minimum
> skeleton, not the target.** A guide that is one heading and a sentence (or a single sparse page for a
> whole week) wastes the feature and short-changes the learner. Aim for:
> - **One guide per concept, synthesized across sources.** A topic guide takes the high-level view of the
>   whole week and gathers **everything the week says about one concept, wherever it lives** — a segment
>   of a lecture, a self-learning module, the case session, the practice quiz — into one place. It is
>   **never a source unit under a topic title**: not one guide per lecture, per module or per session
>   (the two exceptions are clinical-skills sessions and pure anatomy, which stand alone naturally). Split
>   unrelated concepts rather than stapling them together (e.g. "Lymphadenopathy & Lymphoma" and
>   "Plasma-cell disorders" are two guides, not one "everything-lymphoid" guide), and give each a tight
>   title. **The count follows the week's concepts** — a dense one-week medical pack commonly lands at
>   8–15 guides; there is no cap, and fewer than ~6 usually means concepts have been merged.
> - **Real teaching content in each:** multiple `<h2>`/`<h3>` sections, at least one or two `<table>`s
>   or key-point boxes, covering the high-yield facts, mechanisms, associations, and "do-not-miss"
>   items of that concept. Match the depth of the source material; a guide should stand on its own as a
>   revision sheet. **Working band: 10,000–20,000 characters of HTML body per guide** (the maintainer's
>   packs average ~14k). Under ~5,000 is thin; if the material would run past ~20,000, select the
>   examinable content and split by concept rather than transcribing the source.
> - **Open with the content.** A one-sentence lede stating the topic is fine; orientation paragraphs and
>   reading instructions are not (§4a). Close with a take-home box (`key`) and, where real traps exist, a
>   short discriminators / exam-traps section.
>
> **Link items to their guide.** Most questions and cards should carry a `guide` pointer
> (`{ "f": …, "t": …, "s": … }`) into the relevant embedded guide so the app can deep-link from an
> item to the right section. A pack where few or no items reference a guide leaves the Topic Guides
> reader disconnected — wire them up as you write each item.

The `guides` array holds one object per guide:

```json
"guides": [
  {
    "file": "Topic_C1_Arrhythmias.html",
    "title": "C1 · Arrhythmias",
    "html": "<!doctype html><meta charset=\"utf-8\"><title>C1 · Arrhythmias</title> … full guide HTML … "
  }
]
```

- `file` — **must exactly equal** every `guide.f` that points to this guide. This is how the app
  resolves a link to the embedded copy (it's an identifier, not a real file).
- `title` — shown in the Topic Guides sidebar. **Name it well**: the sidebar sorts intelligently by
  parsing a leading `Week NN`, `Topic NN`, or bare `NN —` prefix (roman numerals like "KU III" also
  sort numerically), so titles like `"Week 12 — Arrhythmias"` or `"Topic 03 Adrenal"` order
  themselves correctly.
- `html` — the **complete HTML document** of the guide. It renders in a sandboxed iframe, so it
  carries its own `<style>`.

**What `guide.s` is — a label AND a deep-link (app v0.22.0+).** The app does two things with `guide.s`:
it **displays** it to the learner ("Deeper detail: …") next to the Open-guide link, and it tries to
**open** the guide at the matching spot. It looks in this order: (1) an `id` anchor if you wrote
`guide.f = "File.html#anchor"`; (2) the first heading whose text **contains** `guide.s` (case-insensitive);
(3) the words of `guide.s` in the running text, first inside the section named by `guide.t`, then anywhere
in the guide; (4) the heading named by `guide.t`. If none is found, the guide opens at the top. Tags,
entities, case and punctuation are ignored, so words that run across bold text still match. So make
`guide.s` a **few words copied from the passage that answers the item** (or its heading, e.g. `"5 · HIT"`),
and make `guide.t` that section's own heading text; a paraphrase or a long abstract micro-objective matches
nothing. After rewording a guide, check that the items pointing at that passage still find their words.
Before app v0.22.0 only (1) and (2) worked, so most links opened the guide at the top.

### Theming contract — IMPORTANT for colors

The app re-themes every guide at runtime so it matches the user's chosen appearance (Light / Dark /
Black, and the Navy or Warm color family). It does this by **overriding a fixed set of CSS variable
names** inside the guide. So: **drive every color off these variables** (with the light values as
fallbacks) — do **not** hardcode hex colors for text, backgrounds, borders, or accents, or the guide
will look wrong (e.g. a white page) in dark mode.

Canonical variable names the app overrides (use these exact names):
`--paper` (page background), `--ink` (text), `--soft` (muted text), `--line` (borders/rules),
`--accent` (primary accent), `--accent2` (secondary accent), `--green` / `--blue` / `--gold`
(status colors), `--hi` (highlight/important), `--lo` (secondary highlight). Define them in `:root`
with sensible **light** defaults; the app swaps them per theme automatically.

### Guide HTML template (goes in the `html` value)

```html
<!doctype html><meta charset="utf-8">
<title>C1 · Arrhythmias</title>
<style>
  :root{--paper:#f3efe6;--ink:#1d1b16;--soft:#56524a;--line:#cfc8b6;--accent:#7c2d2d;--accent2:#9a5a2a;--green:#2f6b4f;--blue:#2d5a6b;--gold:#8a6d1f;--hi:#a23b2e;--lo:#2d5a6b}
  body{max-width:820px;margin:40px auto;padding:0 22px;font:18px/1.6 Georgia,serif;color:var(--ink);background:var(--paper)}
  h1{font-size:30px;margin:0 0 4px}
  h2{font-size:13px;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);margin:26px 0 6px}
  td,th{border:1px solid var(--line);padding:7px 10px;text-align:left;font-size:15px}
  .key{border-left:3px solid var(--accent);background:var(--paper);padding:10px 14px;margin:10px 0}
</style>
<h1>C1 · Arrhythmias</h1>
<p>One-sentence lede stating the topic — content, not reading instructions.</p>
<h2 id="atrial-fibrillation">Atrial fibrillation — rate control</h2>
<div class="key">Irregularly irregular, no P waves → <b>beta-blocker</b> or non-DHP CCB first-line.</div>
```

Embed the full HTML (escaped for JSON) as the `html` value of the matching `guides[]` entry.

> **Sources inside a guide (v2.22).** Give every guide a `src` list (the sources it synthesizes). Where a section
> comes from a subset of them, put `data-src="CODE"` on its heading (`<h2 data-src="ICE">`, or `data-src="HSR CASP"`
> for several) so the app can hide just that section when those sources are switched off. Leave blended sections
> untagged. See §2 "Content sources".

---

## 6a. The cram sheet — the LAST guide in every pack

**Every pack ends with a one-page cram sheet** as the **final `guides[]` entry**: a dense, print-friendly
"night-before" rapid review of the pack's week(s). It is a regular guide (same `{file,title,html}` shape,
same dark-mode-safe CSS contract from §6) — just purpose-built as a single high-density revision page.

**Guide order (v2.40).** The guides before it follow the week, like the Sources list: topic guides (anatomy and MAPS
guides with them, usually last) · each CBL case · ICE · other sessions (ISAL, HSR, ethics, theme) · the integrated or
block review · this cram sheet. Nothing but the cram sheet comes after the integrated review (`pack_checks.py` 2v). A
guide added in a later update keeps its file name and is placed by `Pack Tools/guide_order.py`, not by its file number.

- **Title it** so it sorts last and reads clearly, e.g. `"Week 16 · 9 Cram Sheet"` (use the next number
  after your last topic guide). `file` key e.g. `"W16_09_Cram_Sheet.html"`.
- **Scope = this pack's week(s) only.** One sheet per pack (per week, or per the pack's week-range) — not
  one giant sheet for a whole course.
- **Structure** (mirror `Night-Before_Cram_Sheet.html`):
  - a top **"do-not-miss / emergency" strip** — the can't-miss diagnoses, red flags, and first actions;
  - then **compact multi-column topic cards**, each a tight list of **cue → answer** rows (the single
    highest-yield fact per line: classic clue → diagnosis/next step/drug). Think "everything you'd want
    on one page the night before," not prose.
- **CSS:** dark-mode-safe, variables only (§6) — the legacy standalone Night-Before sheet hardcodes hex;
  the embedded version must theme cleanly. A multi-column print layout (`column-count`) and a print button
  are encouraged but optional.
- **Card headings wrap** (2026-12-10). A card's tag line (`<span class='wk'>` in its `<h2>`) must be able to wrap inside
  its box: `packbuilder.py`'s cram template does this since 2026-12-10. A sheet whose own styles still hold
  `.card h2 .wk{white-space:nowrap}` fails `pack_checks.py` (2o) when any tag line is 26 characters or more, and gets a
  warning otherwise; a rebuild with the current template clears both.
- **Linking:** items generally do **not** point their `guide` at the cram sheet (it's a review surface,
  not a section target) — keep wiring questions/cards to the substantive topic guides.

> Density over completeness: the cram sheet distills, it doesn't re-teach. If it reads like a paragraph,
> tighten it into cue → answer rows.

## 6c. Figures in topic guides (v2.26)

A guide may carry figures **only where a picture does work the text can't**: anatomy and its maps (dermatomes, the
skull base, the ventricles), imaging (what a finding looks like), circuits and pathways, curves (dose–effect, onset by
age), timelines and cycles. Clinical prose guides (interviewing, diagnosis, ethics, case write-ups) usually need none,
and a comparison the guide already makes in a table does not get a picture of the same table. Anatomy-heavy guides may
run well past a handful of figures; there is no fixed count, only "is this figure earning its place".

**Three kinds.**
- **Course images**: cropped from the week's slides, lab manual or handouts (allowed in packs), tight to the figure and
  its labels, never the slide title or footer. WebP at about 1,100 px wide, quality ~72 (typically 20–80 KB), embedded
  in the guide HTML as `<img src="data:image/webp;base64,…" alt="…">`. Re-crop or mask anything that doesn't belong
  (another figure's corner, a stray inset). Skip an image too low-resolution to read; draw it instead.
- **Drawn diagrams**: inline `<svg>` written by the author from the guide's own facts: real `<text>` labels, no
  embedded raster, colours from the guide's CSS variables (`var(--ink)`, `--soft`, `--line`, `--accent`, `--blue`,
  `--gold`, `--paper`) so they follow the app theme. Check them at phone width (~375 px): no overlapping labels, text
  no smaller than ~10 px at that width.
- **Drawn schematics** (v2.28, Alkarim 2026-10-02): a custom drawing of the **structure or mechanism itself**, not a chart
  about it — the medulla seen from behind with its tubercles, a hemisphere with the arterial territories and the body
  parts they serve, the visual pathway with numbered lesion sites beside the field each loses. Style: a simplified
  anatomical shape with smooth outlines, a few muted colour-coded parts, leader-line labels with a **bold name and a
  short gloss**, a one-line caption on how to read it, and numbered sites tied to a table where a lesion maps to a
  deficit. Look for these in every anatomy, pathway and mechanism section; they are also the best bases for §6e widgets.
  Reference examples: Drive `Claude/StudySuite/interactive-figures-2026-10-02/style-examples/`.

**Rules.**
1. **No patient names or identifiers.** A patient's name, number, date or hospital label is removed from a picture.
   Anonymised scans and diagrams are fine.
2. **Every figure is a `<figure class="fig">` with a `<figcaption>`.** The caption restates what *this guide* already
   says (bold lead phrase, then one or two sentences) and ends with a one-line credit in a `<span class="cr">`
   (e.g. "Slide: Neuroanatomy I (Lisk)"). A caption never teaches a new fact and never reports the source (§4a), so
   no "the slide says"; a slide that prints an error is covered by the guide's "Sources differ" callout, not the caption.
3. **Self-contained and inert.** No `<script>`, no `on…=` handlers, no `src`/`href` to anything outside the pack.
   Images are `data:` URIs; links inside an SVG point only to `#ids` in the same document.
4. **Placement:** directly after the paragraph or table the figure illustrates.
5. **Size budget:** a figure-heavy week adds about 0.5–1 MB to its pack, which is a one-time download per device (packs never
   go through sync). Above ~1.5 MB of images in one pack, prefer drawn diagrams or fewer images.
6. **Items are untouched.** Adding figures to an existing pack is a version bump that changes guide HTML only;
   question and card ids stay as they are.
7. **Every class a drawing uses has a rule in the guide's own `<style>`** (2026-12-11): `.fig .bx`, `.fig .ts`,
   `.fig .ln` and the rest of the figure CSS block, in the same guide. A shape whose class has no rule paints solid
   black and a line vanishes (Year 1 Week 17, 12-10). An element may instead carry its own paint (`fill`, `stroke`, or a
   `style` attribute, on itself or a parent group); the app's own widget-engine classes (`ssw…`) need no rule.
   `pack_checks.py` (2n) fails the pack otherwise, naming the guide and the classes.

**Captions of a pair (v2.42).** Two separate pictures in a `.pair` sit side by side on a computer and stack on a phone, so
the caption says **First** and **Second**, never Left/Right. One composite image with both halves inside it keeps
Left/Right, which is true at any width. Look at every pair at 390 px before it lands.

The figure CSS (frame, two-up `.pair` grid that stacks on phones, caption and SVG text classes) travels in a
`<style>` block at the top of the guide body. Reference implementation and crop tools: Drive
`Claude/StudySuite/images-pilot-2026-10-01/` (`figlib.py`, `autocrop.py`, `figs_all.py`, `figs_round2.py`).

---

## 6d. Images in questions and cards (v2.27)

Two ways an image can carry an item, both shown by app v0.8.1+.

**1. Image-anchored questions and cards.** A question `stem`, or a card `prompt`, `answer` or `explain`, may include
one image: `<img src="data:image/webp;base64,…" alt="Axial MRI at the level of the basal ganglia">`. The app fits it to
the card (full width, centred, capped in height on phones). Use it where the image *is* the question: "what does this
finding look like", "which structure is arrowed", a curve or an ECG strip. Rules:
- **The stem still stands alone in words.** Say what the image is ("An axial T2 MRI at the level of the basal
  ganglia shows a lesion at the arrow."); a reader without the picture, or with an older app, can still follow the item.
- **Data: URIs only** — no links to images anywhere else. WebP at about **700 px wide, quality ~60** (typically
  10–30 KB). Crop tight to what the item needs.
- **No identifiable patient** (as §6c): no faces or names; anonymised scans and diagrams are fine.
- Put the image in the field where it does its work: in the stem or prompt when it is the question, in the answer or
  explain when it shows the answer.
- Options stay text.

**How many (v2.33).** Aim for roughly **5–10% of a pack's questions to be image-anchored** where the course material
supplies images that carry a finding — scans, ECGs, fundus and slit-lamp photos, smears and histology, clinical signs,
labelled anatomy. Where a week is light on images, don't force it: there is no target and no check, and a picture added
only to reach a share teaches nothing. Image questions are often Diagnosis or Localization (§2 *Question types*).

**2. The `label` card (label this structure).** A figure with its own printed labels covered by numbered masks. The
learner names each masked label, taps a mask to check that one, then **Show answer** uncovers all of them and lists the
labels in order; the card is self-graded like `qa` (Again / Hard / Good / Easy).

```json
{ "type":"label", "sys":"Neuro", "topic":"Basal ganglia",
  "prompt":"Name the labelled structures on this axial section.",
  "image":"data:image/webp;base64,…",
  "labels":[{"x":0.12,"y":0.30,"w":0.18,"h":0.05,"t":"Caudate nucleus (head)"},
            {"x":0.66,"y":0.41,"w":0.16,"h":0.05,"t":"Putamen"}],
  "explain":"The internal capsule separates the caudate from the lentiform nucleus.",
  "guide":{"f":"…","t":"…","s":"…"}, "src":["…"] }
```

- `x`, `y`, `w`, `h` are **fractions (0–1) of the image's width and height** for the box that covers the label
  **printed on the image** (its text, not the structure); `t` is that label's text. Boxes must stay on the image
  (x+w ≤ 1, y+h ≤ 1). The masks are drawn in percentages, so they stay on their labels at any screen size.
- Use a figure that already carries printed labels (a slide or atlas figure); the masks hide those labels. Pad each
  box slightly so no letter shows round the edge.
- **3–8 labels per card, one concept per card** (one section, one pathway, one region); a busy figure becomes two
  cards, not one card with fifteen masks.
- `t` is plain text with real characters, as in every plain field (§2). `explain` is optional.
- Same image rules as above: data: URI, ~700 px wide WebP ~q60, no identifiable patient.
- **Budget:** about **25 KB per image** and **about 1 MB of card images per pack**; the check warns above that.
- **Older apps (before v0.8.1) skip label cards** when they load the pack; nothing else in the pack is affected.

## 6e. Interactive figures (`widgets`) — v2.28

Where moving through, switching or tapping a figure teaches more than a still one, the pack carries the figure's
**data** in a top-level `widgets` object and the app (v0.9.0+) draws and drives it — in the guide (inside the
script-free guide frame) and in cards. **A pack never carries a script**: every SVG string is inert (no `<script>`, no
`on…=` handler, no `<foreignObject>`, href/src only to `#id` or a data:image URI).

```json
"widgets": {
  "w44_cordlevels": {"type":"stack", "vb":[410,186], "alt":"…", "axis":"Cord level",
                     "frames":[{"img":"data:image/webp;base64,…", "label":"Cervical cord", "note":"…", "mask":[[x,y,w,h]]}, …]},
  "w44_pathways":   {"type":"layers", "vb":[380,332], "alt":"…", "base":"<svg markup>",
                     "layers":[{"name":"DCML", "color":"var(--gold)", "svg":"…", "note":"…", "on":true}, …]},
  "w44_bgspot":     {"type":"spot", "vb":[400,320], "alt":"…", "base":"data:image/webp;base64,…",
                     "regions":[{"id":"put", "name":"Putamen", "info":"…", "d":"M…Z"}, …]},
  "w44_lesion":     {"type":"lesion", "vb":[380,400], "alt":"…", "base":"…",
                     "regions":[{"id":"mm", "name":"Left medial medulla", "circle":[124,202,6.5], "deficit":"…", "show":"<svg overlay>"}, …]},
  "w44_tremor":     {"type":"curves", "vb":[380,204], "alt":"…", "base":"…", "all":true,
                     "views":[{"name":"Rest tremor", "color":"var(--accent)", "svg":"…", "note":"…"}, …]}
}
```

| Type | What the learner does | Use it for |
|---|---|---|
| `stack` (slice scroller) | slider, swipe or ‹ › through frames; Labels switch hides printed labels via `mask` boxes | levels: cord or brainstem levels, an imaging series, a rotation |
| `layers` (layered figure) | switches each layer on and off; the last one switched on shows its `note` | pathways, territories, drug sites on one diagram |
| `spot` (tap-the-spot) | taps a region for its `name` + `info`; **Quiz me** asks for a region | structures on a section or a drawn schematic |
| `lesion` (lesion localiser) | taps a site for its `deficit` and an overlay (`show`) on a body or map; Quiz me gives the deficit, asks for the site | lesion → deficit, generator → sign, region → disorder |
| `curves` (switchable views) | segmented buttons between views; `all` adds an overlay of every view | before/after, normal vs disease, stages, step-throughs; with `walk`, a decision algorithm read one step at a time (v2.38, below) |
| `cycle` (moving figure, v2.31) | plays, steps or scrubs one beat or an ECG; Sounds, views | the cardiac cycle (Wiggers), rhythms, twelve-lead patterns — see §6g |
| `calc` (calculator, v2.38) | fills in a risk score's form and reads its result | a score the guide itself teaches — see §6i |

**`stack` Play (v2.37).** Two optional keys on a `stack` widget. `"play": true` adds a Play button beside the slider
(app v0.20.12+; an older app ignores the key and shows the slider alone): it steps one frame at a time to the last frame
and stops there; the slider, the arrows or a swipe stop it, and pressed at the last frame it starts again from the first.
`"ms"` is the time per frame in milliseconds (default 200, floor 60). Use it where the frames show one movement (an
embryo folding, a rotation), not for a set of levels to compare. A card never shows the button.

**Rules.**
1. **Coordinates:** every widget has `vb` `[W, H]`; all SVG, regions (`d` path, `poly` points or `circle` `[cx,cy,r]`) and
   masks use it. Draw at ~380 wide so 11.5 px text stays ≥ 10 px on a phone. Colour with the guide variables
   (`--ink`, `--soft`, `--accent`, `--gold`, `--green`, `--blue`, `--paper`) and the §6c drawing classes (`bx`, `t`,
   `ts`, `la`, `tint-a` …), which the app supplies in cards too. **Accent and blue are near-identical in Navy dark**:
   pair accent with gold or green, not blue. Check in both themes and at phone width.
2. **In a guide:** `<figure class="fig ssw" data-ssw="ID">` holding a still **poster** (`<img class="sswposter">` or
   `<svg class="sswposter">`, the default state) and a `<figcaption>` that restates the guide, says what to do with it,
   and carries the §6c credit. Older apps and print show the poster. A widget may appear in more than one guide.
3. **In cards:** `spot` for "tap the …" (structure, site, system); `widget` with a `state` for "what is this / what does
   this cause" — `state` may set `frame` (stack), `on` (layers, indices), `view` (curves), `region` (spot/lesion,
   a preset site), `labels:false` (hide printed labels), `hideName:true` (keep the frame/view/layer name hidden until
   the answer), `outlines`. The prompt still stands alone in words. Optional widget fields: `title`, `labels` (an SVG
   label overlay the Labels switch hides), `masks`, `maskFill`, `outlines`, `lead` / `ask` (lesion wording, e.g. a
   generator rather than a lesion), `walk` (a `curves` widget only: a decision walk, below; a card never shows it).
4. **Facts** in names, notes, info and deficits restate the guide, in the reader-facing register (§4a): no source apparatus.
5. **Size:** a figure-heavy week's widgets typically come to 100–300 KB; the checks warn above 300 KB per widget or
   1.5 MB in total (then tap-to-load is the next step, not a smaller figure).
6. **App first:** a pack's first widget needs app v0.9.0 live before the pack is deployed (memory.md §1f). Older apps
   skip `spot` and `widget` cards and show the posters.

Reference implementation: Drive `Claude/StudySuite/interactive-figures-2026-10-02/` (`ssw_engine.js`, the test pack) and
`Claude/StudySuite/wk44-interactive-2026-10-02/` (Week 44: `w44_part1.py`, `w44_part2.py` with the smooth-outline
helper `S()`, `place_widgets.py`, `build_widgets.py`; cards in `wk44_content/frag_20.py`).

### Decision walks (`curves` + `walk`) — v2.38

A decision algorithm, or any tree of boxes joined by arrows, can be read one step at a time. The widget is an ordinary
`curves` widget (its `base` drawing and its `views`) plus a `walk` key that says what each box is and where each choice
leads. App v0.20.17+ reads it; an older app ignores `walk` and draws the views as before.
A walk may also carry `wide`: the same chart drawn as a top-down flowchart, which app v0.21.3+ shows on a wide figure
(v2.39, "Two drawings" below).

```json
"wx_example": {"type": "curves", "vb": [380, 186], "title": "Handling a request", "alt": "…",
  "base": "<svg markup: one <rect> per box, the box's words as <text> lines inside it>",
  "views": [{"name": "Check the form", "color": "var(--accent)", "svg": "…", "note": "…"},
            {"name": "Act on it", "color": "var(--gold)", "svg": "…", "note": "…"}],
  "walk": {"start": "s1", "nodes": [
    {"id": "s1", "type": "start",    "text": "A request arrives",     "v": 0, "box": [6, 6, 368, 24.5],
     "branches": [{"label": "", "to": "q1"}]},
    {"id": "q1", "type": "question", "text": "Is the form complete?", "v": 0, "box": [26, 40.5, 348, 24.5],
     "branches": [{"label": "Yes", "to": "e1"}, {"label": "No", "to": "e2"}]},
    {"id": "e1", "type": "end", "text": "Accept the request", "detail": "File it the same day.", "v": 1, "box": [46, 92, 328, 40]},
    {"id": "e2", "type": "end", "text": "Send it back",       "v": 1, "box": [46, 156, 328, 24.5]}]}}
```

**The data, as the app reads it.**

| Key | Required | What it is |
|---|---|---|
| `walk.start` | yes | the id of the first node |
| `walk.nodes[]` | yes, at least one | every box of the drawing, once each |
| `id` | yes | a string, unique in the walk |
| `type` | yes | `start` (the first box), `action` (a box that only leads on), `question` (a box with a choice) or `end` (an end point: no branches) |
| `text` | yes | the box's words: the first line or lines drawn in it |
| `detail` | no | the box's small print: the rest of its words |
| `branches[]` | every node but an end point | each way on: `{label, to, box?, v?}` |
| `branches[].label` | no | the words on the arrow ("Yes", "≥ 40 %"). Unlabelled: the button shows the step it leads to, or **Next** when it is the only way on |
| `branches[].to` | yes | the id of the node it leads to |
| `branches[].box` | no | `[x, y, w, h]` of a "go to N · step" chip, for a branch drawn as a chip instead of an arrow (a join to a box drawn elsewhere) |
| `branches[].v` | no | the view of the node reached this way; only on a branch with a chip `box` |
| `v` | no | the index of the view (in `views`) that holds this node: its heading in the walk, and the view the overview opens on |
| `box` | yes | `[x, y, w, h]` of the node's box in the drawing, in `vb` units |
| `calc`, `added` | no | a calculator on this step: one id from the calculators' master, or a list (§6i) |
| `branches[].calcMatch` | no | the calculated result this option fits; it marks the option, never chooses it (§6i) |
| `wide` | no | the same chart as a flowchart: `{vb, base, views, boxes, chips}`, drawn by `walk_chart.py` (v2.39, "Two drawings") |

**Rules.**
1. **Every box of the drawing is a node**, and every node is a box: one node per `<rect>` in `base`, its `box` equal to
   that rect. A chip box belongs to the branch it stands for.
2. **The words are the drawing's.** The `<text>` lines inside a box, joined, are the node's `text` then its `detail`
   (spacing aside; a number badge in the box is left out). A chip's lines read "go to N · " and the start of the words
   of the step it leads to. Labels drawn on the arrows are the branches' `label`s. Write the drawing and the walk from
   one source (a generator), so they cannot drift apart.
3. **Views map.** Each view highlights a part of the tree. A node's `v` names the view that holds it. A join reached in
   more than one way takes its heading from the branch taken: set that branch's `v` (it needs the chip `box`).
4. **End points** are `type: "end"` with no branches. Every other node has at least one branch. Every node can be
   reached from `start`.
5. The list drawing still follows 6e and §6c: about 380 wide, the guide's drawing classes, checked in both themes.
   The flowchart in `wide` is 380 to 560 wide (v2.39, "Two drawings").
6. pack_checks 2t enforces rules 1–4 and every case listed under the fallback below. Each error names the widget and the
   node.
7. **Look at it as rendered before the pack lands**: the overview, one path from the start to an end, in light and dark.
   A drawing can pass 2t and still read badly on a phone. A walk with `wide` is looked at in both drawings: at a phone
   width (390) and a wide one (1100), the flowchart and the list, and the button both ways (v2.39).

**What the app does with it (v0.20.17+).**
- **Outside a card the figure opens on the walk.** The current step is shown in full-size text: its view's name above,
  its words, and its small print. Each branch is a large button. The steps taken stack above it.
- **Folded steps.** Steps before the last choice fold to a short row: the question, at most two lines, and the choice
  made, never cut. A tap opens the whole step in place, with **Go back to this step**.
- **Back** and **Start again** sit under the step. After a choice the new step is brought into view, focus moves to it,
  and it is announced.
- **An end point** shows its words, its small print and its view's `note`.
- **Overview**, at the bottom, opens the views drawing as a `curves` widget is drawn today, chips and all. It fits the
  figure's width and scrolls down, never sideways. It opens on the view holding the current step. The path taken is
  outlined inside its boxes, and the current box is filled.
- **Any box in the overview can be tapped**, or reached by keyboard and opened with Enter. Its words then show at
  reading size in a panel under the chart, and **Close** clears it.
- **Step by step** returns to the same step.
- **With `wide` (v0.21.3+)** the overview is the flowchart on a wide figure and the list on a narrow one, and a button
  beside **Step by step** switches between them (below, "Two drawings").
- **In a card the widget keeps its views** (a walk never appears in a card, so a card cannot show its own answer).
- **States.** `state: {"node": id}` opens the walk on that step; `state: {"view": k}` opens the overview on view k.
- **A step with `calc`** shows **Calculate**; the calculator opens in place of the step (§6i).
- The figure's caption does not need to describe these controls. The overview carries its own hint ("Tap a part to
  highlight it. Tap a box to read it.").

**Fallback.**
- **An app older than v0.20.17** ignores `walk` and shows the views with their chips, exactly as without it. A pack may
  therefore carry `walk` before the app reaches every device.
- **A walk the app cannot read** is ignored and the views are shown. That covers: `walk` not an object; no nodes; a node
  that is not an object, or has no string `id` or `text`; an id used twice; a `start` that is not a node; `branches`
  that is not a list; a branch with no `to` or a `to` that is not a node.
- The views figure that ships instead looks correct, so the fallback is silent. That is why pack_checks 2t makes each
  case an ERROR, together with the authoring rules above: no way out from a non-end node, a view index that does not
  exist, a box outside the drawing, words that differ from the drawing, an unreachable node.

**Example drawing** for the walk above (inert SVG, the §6c classes; the first view highlights the question box, the second the two end points):

```json
"base": "<style>.sswalg .t{fill:var(--ink);font-size:11.5px}.sswalg .ts{fill:var(--soft);font-size:10px}.sswalg .ta{fill:var(--accent);font-size:10.5px;font-weight:700}.sswalg .ln{stroke:var(--soft);stroke-width:1.2;fill:none}.sswalg .bx{fill:var(--paper);stroke:var(--soft);stroke-width:1.2}.sswalg .bq{fill:var(--paper);stroke:var(--accent);stroke-width:1.8}.sswalg .bs{fill:var(--paper);stroke:var(--ink);stroke-width:1.8}</style><g class=\"sswalg\"><path class=\"ln\" d=\"M16 30.5 V52.8 H26\"/><path class=\"ln\" d=\"M36 65 V112 H46\"/><path class=\"ln\" d=\"M36 65 V168.2 H46\"/><rect class=\"bs\" x=\"6\" y=\"6\" width=\"368\" height=\"24.5\" rx=\"12\"/><text class=\"t\" x=\"16\" y=\"22.5\">A request arrives</text><rect class=\"bq\" x=\"26\" y=\"40.5\" width=\"348\" height=\"24.5\" rx=\"4\"/><text class=\"t\" x=\"36\" y=\"57\">Is the form complete?</text><text class=\"ta\" x=\"51\" y=\"85\">Yes</text><rect class=\"bx\" x=\"46\" y=\"92\" width=\"328\" height=\"40\" rx=\"4\"/><text class=\"t\" x=\"56\" y=\"108.5\">Accept the request</text><text class=\"ts\" x=\"56\" y=\"123.5\">File it the same day.</text><text class=\"ta\" x=\"51\" y=\"149\">No</text><rect class=\"bx\" x=\"46\" y=\"156\" width=\"328\" height=\"24.5\" rx=\"4\"/><text class=\"t\" x=\"56\" y=\"172.5\">Send it back</text></g>",
"views": [{"name": "Check the form", "color": "var(--accent)",
           "svg": "<rect x=\"24.5\" y=\"39\" width=\"351\" height=\"27.5\" rx=\"5\" fill=\"none\" stroke=\"var(--gold)\" stroke-width=\"2\"/>",
           "note": "Only a complete form goes on."},
          {"name": "Act on it", "color": "var(--gold)",
           "svg": "<rect x=\"44.5\" y=\"90.5\" width=\"331\" height=\"91.5\" rx=\"5\" fill=\"none\" stroke=\"var(--gold)\" stroke-width=\"2\"/>",
           "note": "A complete form is accepted; an incomplete one is sent back."}]
```

#### Two drawings: the list and the flowchart (`wide`) — v2.39

**The rule:** each walk carries both drawings: the indented list as the walk's own fields, the flowchart in `wide`; the app picks by width, a button switches; no chart is redrawn top-down in place. The list is the main drawing: the widget's `vb`, `base`, each view's `svg`, every
node's `box` and every chip `box` are the list's, and the guide page's fallback poster is the list too.

**What the student sees (app v0.21.3+).**
- The Overview shows the flowchart when the figure has 520 px of drawing width or more, and the list below that, so a
  phone opens on the list.
- A button beside **Step by step** switches between them. Its label names what it switches to: **Show as list** while
  the flowchart is up, **Show as flowchart** while the list is.
- The choice is kept on the device, one for narrow figures and one for wide ones.
- Everything else works the same in both drawings: the views, the path outlined, the current box filled, a tapped box's
  words in the panel (a switch keeps the same words open).
- Print keeps the list, and so does the guide's poster. An app older than v0.21.3 ignores `wide` and shows the list. A
  walk with no `wide` shows the list and no button.

**The `wide` block.** Five keys and no others:

| Key | What it holds |
|---|---|
| `vb` | `[W, H]` of the flowchart, W from 380 to 560 |
| `base` | the flowchart's drawing (inert SVG, §6c), opening with the list's own `<style>` block (below, "One style") |
| `views` | one svg string per entry of the widget's `views`, in the same order: highlight rectangles only, each a box grown 2.5 on every side, on the same steps and chips as the list's view of that index |
| `boxes` | `{node id: [x, y, w, h]}` for every node, and no others |
| `chips` | `{"node id:branch index": [x, y, w, h]}` for exactly the branches that have a chip `box` in the list (`{}` when there are none) |

`wide` repeats no words or data: text, detail, branches and their labels, `calc`, `calcMatch`, view names, colours and
notes are all read from the walk. For the example walk above (its views are bands, so each flowchart view highlights the
steps whose `v` is that view, box by box):

```json
{"wide": {"vb": [380, 140],
  "base": "<style>…the list's style block, verbatim, plus the tool's .tb rule…</style><g class=\"sswalg\">…one <rect> per box, its words as <text> lines inside it, the arrows and their labels…</g>",
  "views": ["<rect x=\"129.3\" y=\"3.5\" width=\"121.5\" height=\"31\" rx=\"9\" fill=\"var(--gold)\" fill-opacity=\".16\" stroke=\"var(--gold)\" stroke-width=\"2.6\"/><rect x=\"114.6\" y=\"45.5\" width=\"150.7\" height=\"31\" rx=\"9\" fill=\"var(--gold)\" fill-opacity=\".16\" stroke=\"var(--gold)\" stroke-width=\"2.6\"/>",
            "<rect x=\"74.6\" y=\"94.5\" width=\"132.7\" height=\"41.5\" rx=\"9\" fill=\"var(--gold)\" fill-opacity=\".16\" stroke=\"var(--gold)\" stroke-width=\"2.6\"/><rect x=\"212.4\" y=\"94.5\" width=\"93\" height=\"31\" rx=\"9\" fill=\"var(--gold)\" fill-opacity=\".16\" stroke=\"var(--gold)\" stroke-width=\"2.6\"/>"],
  "boxes": {"s1": [131.8, 6, 116.5, 26], "q1": [117.1, 48, 145.7, 26], "e1": [77.1, 97, 127.7, 36.5], "e2": [214.9, 97, 88, 26]},
  "chips": {}}}
```

**Who draws it.** `walk_chart.py` in `Pack Tools/`, from the same spec as the list, in the walk's generator; never by
hand:

```python
import walk_chart as WC
k = WC.wide(WC.chart(spec), like=widget)   # widget: the walk as the pack carries it (the list)
if k is not None:
    widget["wide"] = k
```

- `WC.chart(spec)` lays the chart out top-down by the tool's rules: it tries widths 380, 440, 500 and 560, and a
  subtree that does not fit hangs as an indented column under its parent. When the rules send the chart to the list
  (the start box would hang, more than half of the boxes with two or more ways on would hang, or no width up to 560
  fits), the result's report gives the reason and `WC.wide` returns `None`. The walk then keeps only the list and shows
  no button. **Never loosen a rule to force a flowchart.**
- `WC.check(r)` re-measures the flowchart: no two boxes overlap, no line runs through a box it does not join, no label
  sits on a line or a box, the text is inside its box, everything is inside `vb`. Run it in the generator. Check 2p
  measures only the list drawing.
- `like` makes the two drawings agree: the same steps and chips, each view highlighting what the list's view of the same
  index highlights, and one style. A list whose steps, chips or views differ from the spec is refused.
- Keep the block in the week's content folder, written by the generator and loaded by the walk's fragment, so a
  rebuild carries it unchanged: for example `wkNN_content/media/<widget id>_wide.json`, with one line in the fragment
  that sets `WIDGETS["<widget id>"]["wide"]` from it. Year 1 Week 20's atrial fibrillation walk (`w20_afstroke`,
  `wk20_content/frag_26.py`) is the worked example.

**One style for both drawings.** Both drawings sit in one guide document, and their `<style>` rules are global: the last
one loaded wins for every chart on the page. So `wide.base` opens with the list's own `<style>` block, verbatim, plus
the tool's rule only for a class the list lacks; `WC.wide(…, like=…)` writes it that way. Check 2t refuses any
`.group .class` rule the two drawings define with different values.

**Words.** The flowchart's drawn words are the list's, character for character; only the line breaks differ. A chip
reads "go to N · " and the start of its step's words, N being the badge drawn on that step in the flowchart (a badge
sits inside its box, at the right). The text sizes are the tool's: bold 11.5, small print 10, branch words 10.5. Boxes
are sized for the fallback font a reader sees before the guide's font loads, so they hold their words either way.

**A list drawn by hand.** The tool reads three things in a list it did not draw itself:
- **Band views.** When a list view draws one rectangle around several steps instead of one per box, its steps are read
  by the walk's own view numbers (each node's `v`, and a chip branch's `v`), and the flowchart's view highlights those
  steps box by box. Check 2t reads such a view the same way.
- **A footnote** drawn under the list's boxes, outside every box, goes in the spec's `foot` (a list of sentences): the
  flowchart draws it in small print under its boxes, and `WC.check` refuses a footnote line inside a box or past the
  edge.
- **Small print of another size.** The tool's boxes are measured for its own text sizes. When the list has a text class
  of the same name (`tb`, `ts`, `ta`) at another size (a list whose `.ts` is 10.5 px), `WC.wide` refuses it: give the
  flowchart its own group class (the spec's `cls`, e.g. `w20flow` beside the list's `w20alg`), so neither style block
  restyles the other.

**What check 2t refuses.** The app drops a `wide` it cannot use and shows the list, without a sign, so a bad one would
lose the flowchart unnoticed. `pack_checks.py` 2t makes each of these an ERROR naming the walk and the rule:
1. `wide` not an object of those keys; `vb` not `[W, H]` above 0; an empty `base`.
2. Not one view drawing per view; a view that highlights other steps or chips than the list's view of the same index;
   anything in a view drawing besides highlight rectangles.
3. A node without a box, or a box for no node; the list's box rules applied to the flowchart (inside `vb`, one drawn
   `<rect>` per box, the box's words drawn in it).
4. A chip the list has, missing, or one it does not have; a chip's words; its N not the badge on its step.
5. Any other key.
6. A style rule both drawings define with different values.
7. The flowchart as the widget's own `base` or as the guide's poster, or a poster whose size is not the list's.

The 2t line counts the flowcharts: `== 2t. Decision walks (app v0.20.17): 1 widget, 8 nodes; 1 with a flowchart (wide,
app v0.21.3)`.

Reference implementation: app v0.20.17's `sswWalkModel` (what it accepts) and `mountWalk` (what it shows), and
pack_checks 2t (`walk_check`). For `wide` (v2.39): pack_checks `wide_errors` and `walk_chart.py` (`chart`, `wide`,
`check`; `python3 walk_chart.py --self-test`).

---

## 6f. Atlas packs (`atlas` widgets) — v2.29

An **atlas pack** is a reference pack, not an exam bank: one `atlas` widget (planes → levels → regions), a shared structure
registry, a few short reading guides and spot / widget cards; no questions, no drugs. The app (v0.10.0+) draws it as its
own full-width view (planes, a level slider with zones, tap a structure to name it, search, Labels / Territories /
Reference / Outlines / Anatomical view switches, pathway pills, Quiz me, a locator map, pinch zoom), as a launcher figure
in guides and as the widget behind cards. The reference implementation is **The Brain** (`neuro_brain`): builder and
drawing modules in Drive `Claude/StudySuite/brain-atlas/` (`build_atlas_test.py`, `atlas_draw.py`, `slices/`, `atlas_guides.py`,
`atlas_cards.py`, `HANDOFF.md`), engine `atlas_engine.js` (verbatim in the app). A cardiac or renal atlas follows the same data.

```json
"widgets": {"atlas": {"type":"atlas", "vb":[480,380], "title":"The Brain", "alt":"…",
  "systems":  {"bg":{"name":"Basal ganglia","color":"var(--gold)"}, …},
  "structures":{"put":{"name":"Putamen","gloss":"lateral part of the lentiform nucleus","sys":"bg","src":["MAPS-L2"],"weeks":[43],
                       "ref":{"f":"W43_20_….html","s":"The basal nuclei"}}, …},
  "pathways": {"cst":{"name":"Corticospinal","color":"var(--gold)","note":"…","src":["MAPS-L3"]}, …},
  "maps":     {"spine":{"vb":[240,400],"svg":"…","name":"Side view, head to sacrum"}, "axial":{…}},
  "planes":   [{"id":"ax","name":"Axial","zones":[{"name":"Whole head","from":0},{"name":"Brainstem","from":5}],
               "levels":[{"id":"ax02","label":"Frontal horns and thalami","note":"…","conv":"rad","marks":{"t":"ANTERIOR","b":"POSTERIOR"},
                          "svg":"…", "regions":[{"id":"put","d":"M…Z"}, …],
                          "labels":[{"x":112,"y":153,"a":"end","n":"Head of caudate","g":null,"t":[227,126],"s":"caudh"}, …],
                          "terr":"…", "terrKey":[["Anterior cerebral","green"],["Middle cerebral","gold"], …],
                          "paths":{"cst":"…"}, "ref":{"img":"data:image/webp;base64,…","credit":"Lab 11 (Week 43) p2 — … — course material","conv":"rad","box":[94,98,291,153],"printedLabels":false},
                          "loc":{"map":"spine","line":[24,100,196,100],"pov":"s"}, "src":["MAPS-L2","MAPS-Lab11"]}, …]}, …]}}
```

**Rules.**
1. **One id per structure across the whole atlas**, every region id in `structures`, every `label.s` a region of its level.
   The app cycles a structure through every slice it appears on ("on N slices"), so a duplicate id per zone breaks that.
   Names are unified across modules; the builder's lints list duplicate-name groups and regions no label is akin to (how
   four wrong-name collisions were found in v1.5).
2. **Every label names its region** (`s`); a structure drawn only as a line (a sulcus, nerve, artery, root) gets a
   tappable **hit ribbon** (`hit()` in `atlas_draw.py`: a closed path either side of the polyline, drawn invisible) so it can
   be tapped and its label lights. The app (v0.10.7) lights a label when its region is tapped, picked or quiz-revealed.
3. **Conventions:** `conv` is `rad` (radiological; the app can mirror it to anatomical and swaps the side marks) or `none`
   (surface views and the sagittal: the `marks` banner states the orientation on every width). Symmetric course drawings
   used as references get `conv: "rad"` so the app never mirrors them against the drawing.
4. **References are course images only** (§6c), cropped tight, printed labels masked or `printedLabels: true`, each with a
   credit that names the source and says *approximate* when the figure is a different cut or an oblique view; the `box`
   is the viewBox rectangle the drawing was traced in (one transform per view = its box, so drawing and figure cannot
   drift). Max side 540–640 px, WebP q 60–64: a 26-level atlas with every reference is ~1.4 MB and the line is 1.5 MB;
   write the pack compact (no indent).
   A level may **borrow** another level's reference instead of carrying its own image: `"ref": {"use": "<levelId>",
   "box": [...], "credit": "...", "conv": "none", "printedLabels": true|false}`. The app (v0.13.0+) takes the image from the
   named level (same plane first, then any plane of the atlas) and keeps this level's own `box`, `credit`, `conv` and
   `printedLabels` where given (else the source level's). Use it whenever views share one course figure (the left-valve
   lesions share one echo; the shunt lesions share one section) — each copy of a WebP costs 20–40 KB against the 1.5 MB
   line. The source level must carry its own `img`. Apps before v0.13.0 show no photo for a borrowing level (harmless).
5. **Territories** (`terr`, an SVG string) come with **`terrKey`** `[[name, colourVar], …]` — the app shows it as a legend
   while Territories is on. One convention per atlas (The Brain: ACA green · MCA gold · PCA accent · lenticulostriate red ·
   anterior choroidal blue · paramedian accent · circumferential gold · posterior spinal green).
6. **Locator:** every level has `loc = {map, line|dot, pov}` on one of the pack's `maps` (dedicated drawings, so slices can
   be redrawn without moving a beacon); `pov` (n/s/e/w) is the side the viewer stands on and draws the eye and field-of-view
   cone. Keep a zone's beacons in order and at the heights of the levels they contain.
7. **Read more:** a structure's `ref {f, s}` names the week-guide file and a substring of the section heading that teaches
   it; the app (v0.10.10) adds "Read: Week 43 · 20 — The basal nuclei ›" to the readout and opens that section across packs
   (plain text when that week's pack is not in the library). Verify every section string against the live guide headings.
8. **Guides inside the atlas pack** are short reading guides (3–6k chars) that restate the week guides and never add
   facts; their figures `<figure class="fig ssw" data-ssw="atlas" data-ssw-state='{"plane":"ax","level":"ax08","terr":true}'>`
   open the atlas at that state (app v0.10.8; a `#ssw=atlas:plane:level` anchor on a card's `guide.f` still wins). The
   pack's `sources` table must cover every `src` code used by structures, levels, guides and cards.
9. **Links from any pack's guide:** `<a href="#" data-atlas="ax:ax08">See it in the atlas: … →</a>` opens the atlas at
   that state (flags joined by `+`: `terr`, `nolab`, `ref`, `ana`, pathway ids — `ax:ax12:cst+dcml`; or a JSON state);
   app v0.10.9. When the atlas pack is not in the library the link offers to add it and then opens the view; outside the
   user's codes it says so. Put one line at the end of the sections that teach what a slice shows; nothing else changes.
   **Naming the atlas (v2.30, app v0.12.3):** add `data-atlas-pack="<atlas pack id>"` to the link. Without it the link means
   The Brain (`neuro_brain`). A link for any other atlas must name it — the link opens that atlas, the offer to add it uses its
   name, and the link is what pairs the week with that atlas (item 13).
   **Picking a level's state (v2.31, app v0.13.0):** a `data-atlas` link may pick a level's state (item 15) with the flag
   `state=<id>`: `data-atlas="in:i4:state=sys"`, joined with others by `+` (`in:i4:terr+state=sys`); a card or a
   `data-ssw-state` may set `"state":"sys"`.
10. **Cards:** `spot` with `state {plane, level}` and a `target` that is a region of that level; `widget` with
    `state {plane, level, labels:false, hideName:true}` for "which level is this?", `{region, labels:false}` for "what is
    marked?", `{terr:true, region, labels:false}` for "which artery?"; `conv:"ana"`, `paths:[…]`, `ref:1|2` as needed. Ids
    never change (review progress is keyed by them). About two per section level plus the level and territory sets.
11. **Checks:** `packbuilder.py` knows the type (shape, registered ids, per-level regions for cards, `label.s` on the level,
    `loc`, `conv`); `pack_checks.py` strips `#ssw=` anchors and allows an atlas widget up to 1.5 MB; the atlas builder adds
    its own lints (unresolved labels, akin-less regions, long labels > 26 chars, > 14 labels per gutter side, territories
    without a legend) and hard asserts (version, conv, loc, ids) before writing. Verify each zone against its references
    (render with the real engine over the reference at its box) and have an independent verifier read the overlays
    against the named course figures before a zone is frozen; Alkarim reviews by use.
12. **App first** (memory.md §1f): a pack feature that needs engine support ships after the app version that reads it;
    older apps ignore unknown fields (`s`, `terrKey`, `ref`, `data-ssw-state`, `data-atlas`) harmlessly. Sounds (§6h), cycle
    widgets (§6g), `sound` / `cycle` / `states` / `ref.use` on a level and sound cards need **app v0.13.0** live before the
    pack deploys.
13. **Packs the app adds by itself (v2.30, app v0.12.3).** Two kinds, written into the pack list by `encrypt_deploy.py`:
    a **default pack** (`"default": true` — the ids in `pack_notes.json` `"default"`, e.g. the Pharmacology Index) is added
    once for every user; a **paired pack** (`"pairedWith": [ids]`) is added once any of those packs is in the library and
    switched on. For an atlas the deploy works the list out from the weeks whose guides link into it (item 9), plus any
    ids in `pack_notes.json` `"paired"`. Both respect a removal (it sticks and syncs); signed-in users get them only after
    that session's first sync. Nothing else is needed from the author: write the atlas links and the pairing follows.
14. **`conv: "none"` atlases (v2.31).** An atlas whose every view is a surface, section or frontal drawing (The Heart) uses
    `conv: "none"` throughout, with `marks` stating the orientation on every level ("patient's RIGHT" on the viewer's left
    on frontal views); the Anatomical-view switch is then greyed and the orientation banner always shows. Cross-sections and
    echo/film views are drawn as the imaging shows them and say so in the banner.
15. **A level's `sound`, `cycle`, `states` (v2.31, app v0.13.0).**
    - `"sound": "<sounds id>"` puts the player (§6h) under the drawing, above the tools, with that sound's manoeuvre chips.
    - `"cycle": {"widget": "<cycle widget id>", "view": "<view name or index>"}` adds a **Cycle ›** chip beside "3D" that
      opens that cycle widget (§6g) in a sheet over the atlas at that view; Back returns to the level.
    - `"states": [{"id":"dia","name":"Diastole","svg":""}, {"id":"sys","name":"Systole","svg":"<g>…</g>","note":"…"}]` — a
      segmented control under the drawing; state 0 is the base and is shown first; choosing a state swaps an overlay drawn
      above the regions (it never takes a tap), labels unchanged. Two states or more; inert SVG. Links pick a state with
      `state=` (item 9).
    - Nothing of these is added to an atlas that uses none of them: The Brain's markup is unchanged.

---

## 6g. Cycle widgets (`cycle`) — v2.31

A **cycle widget** plays something that happens in time: the traces draw as a playhead runs, the current phase is shaded,
the current event is named in the readout. Two kinds share one engine (app v0.13.0+): **`kind:"cycle"`** — tracks over one
beat (the Wiggers figure: pressures, volume, ECG, heart sounds) — and **`kind:"ecg"`** — strips the app composes from
**beat templates** and a **rhythm rule**, shown as the twelve-lead (the way the course teaches it), a single strip or three
strips. The pack carries data only; every time is in **seconds within `[0, dur]`**.

```json
"w18_cycle": {"type":"cycle", "kind":"cycle", "vb":[380,330], "title":"The cardiac cycle", "alt":"…", "dur":0.83, "bpm":72, "rateRange":[40,150],
  "tracks":[{"id":"pao","name":"Aortic pressure","short":"aorta","color":"var(--red)","unit":"mmHg","range":[0,130],"lane":0,"pts":[[0,80],[0.02,79],…]},
            {"id":"plv","name":"LV pressure","short":"LV","color":"var(--accent)","unit":"mmHg","range":[0,130],"lane":0,"pts":[…]},
            {"id":"vol","name":"LV volume","color":"var(--green)","unit":"mL","range":[50,140],"lane":1,"pts":[…]},
            {"id":"ecg","name":"ECG","color":"var(--ink)","lane":2,"pts":[…]},
            {"id":"pho","name":"Heart sounds","short":"sound","lane":3,"sound":"normal"}],
  "phases":[{"from":0,"to":0.083,"name":"Atrial systole","short":"atrial","note":"…"}, …],
  "events":[{"t":0.232,"name":"Mitral valve closes — S1","note":"…","sound":"s1"},{"t":0.282,"name":"Aortic valve opens","note":"…"},
            {"t":0.465,"name":"Aortic valve closes — S2","sound":"s2"}, …],
  "scenes":[{"from":0,"to":0.232,"svg":"<g>…AV valves open…</g>"}, …], "sceneVb":[200,150],
  "views":[{"name":"Normal","weight":3},{"name":"Aortic stenosis","weight":2,"sound":"as","note":"…","tracks":{"plv":{"pts":[…]},"pao":{"range":[0,200]}}}]}

"w20_rhythms": {"type":"cycle", "kind":"ecg", "vb":[380,330], "title":"Rhythms", "alt":"…", "layout":"12lead", "dur":10, "speed":25, "gain":10,
  "leads":["I","II","III","aVR","aVL","aVF","V1","V2","V3","V4","V5","V6"], "rhythm":"II", "atlasPack":"cardio_heart",
  "conduction":"<svg viewBox=…>… elements with id san · atria · av · his · rbb · lbb · accessory · re-entry-av · ventricles</svg>",
  "beats":{"sinus":{"p":{"II":[[0,0],[0.05,0.15],[0.10,0]],…},"qrs":{"II":[[0.16,0],[0.175,-0.05],[0.195,1.1],[0.215,-0.15],[0.25,0]],…},
                    "t":{"II":[[0.28,0],[0.46,0.3],[0.58,0]],…},"pr":0.16,"qrsd":0.09,"qt":0.40},
           "escape":{…no p, pr 0…}, "pvc":{…wide…}},
  "views":[{"name":"Sinus rhythm","rule":{"kind":"regular","rate":72,"beat":"sinus"},"weight":3,"criteria":"…","site":"san"},
           {"name":"Third-degree AV block","rule":{"kind":"dissociated","atrial":86,"ventricular":37,"beat":"escape"},"weight":3,"site":"av",
            "criteria":"…","events":["P waves march through","escape QRS"]},
           {"name":"Atrial fibrillation","rule":{"kind":"irregular","rate":[70,150],"beat":"sinus","noP":true,"baseline":"f"},"weight":3,"site":"atria"},
           {"name":"Inferior STEMI","rule":{"kind":"regular","rate":80,"beat":"sinus"},"morph":{"st":{"II":2,"III":3,"aVF":2.5,"I":-1,"aVL":-1.5}},
            "weight":3,"territory":"out:o3:terr","territoryName":"right coronary"}]}
```

**What the learner gets.** Play / Pause, **Step** (to the next event; for an ECG, the next beat), drag along the trace to
scrub, a rate menu (cycle kind: the beat runs faster or slower and the sound re-renders; an ECG's rate belongs to its rule),
**Sounds** (cycle kind, or an ECG view with a `sound`), **Heart view** (when `scenes`), the view buttons (ordered by
`weight`, highest first; More ▾ after six), **Callouts** (the numbered events under the trace and their list; on by
default), and for ECGs **Strip / 12-lead**, tap a lead to see it full width, **Where it blocks** (lights the view's `site`
on the pack's `conduction` drawing), **Territory** (opens the atlas at the view's `territory`, a `data-atlas` state, in the
pack `atlasPack`), Zoom and pinch. Reduced motion starts paused with the whole trace; print shows the whole trace.

**Rules.**
1. **Cycle kind.** Tracks share a lane (`lane`, from 0 at the top) when they share a scale — the pressures; a lane's scale is
   the union of its tracks' `range` (or the data's own span). `pts` are `[t, value]` sorted by `t` within `[0, dur]`; about
   100 points a track is plenty. Give `short` names for the right-hand track labels and the lane label. A track with
   `sound` (a `pack.sounds` id) is the phonocardiogram lane: the app draws it from the sound's description and plays it with
   **S1 at the event marked `"sound":"s1"` and S2 at `"sound":"s2"`** (the description's murmurs are stretched to that gap).
   `phases` tile the beat (`from` < `to`); a phase name shows in its band only where it fits — give `short`. `events` are
   the course's step-by-step moments; their `note` is the readout. `views` may override tracks (`{trackId: {pts | range …}}`),
   `phases`, `events`, and set `sound` and `note`.
2. **ECG kind — beat templates.** A beat has `p`, `qrs` and `t` parts, each `{lead: [[t, mV], …]}`; template time 0 is the
   start of the P wave and the QRS starts at `pr` (a beat with no P — escape, PVC, VT — starts at its QRS, `pr` 0). A lead
   missing from a part is flat. 10–16 points a part are enough (P and T are smoothed, the QRS is drawn straight between
   points). One sinus template + escape + PVC/VT covers most rhythms; ~25 KB for a widget with eighteen views.
3. **ECG kind — rules.** `rule.kind` and its fields: `regular {rate, beat}` · `irregular {rate:[lo,hi], beat, noP, baseline:"f"}`
   (AF) · `dissociated {atrial, ventricular, beat, pBeat}` (complete block) · `wenckebach {rate, prStart, prStep, dropEvery, beat}`
   · `mobitz2 {rate, dropEvery, beat}` · `flutter {atrial:300, block:2|3|4, beat}` (sawtooth) · `reentry {rate, retroP, beat}`
   (AVNRT; an inverted P after the QRS) · `ectopic {rate, beat, extras:[{at: beat index, beat:"pvc"|"pac", coupling:0.6}]}` (a
   beat with a P is a PAC and resets the rhythm; one without is a PVC, full compensatory pause) · `vt {rate, beat}` ·
   `polymorphic {rate, beat, period}` (twisting amplitude) · `vf` (chaotic, no beats) · `pause {rate, pauseAt, pauseSec, beat}`.
   The strip is the same every time (seeded). The callouts label what a rule makes visible: P waves in a block, "PR 160",
   "blocked P", "PVC", "pause 2.6 s".
4. **ECG kind — `morph`** changes the view's own beats lead by lead: `st {lead: mm}` (ST shift after the J point, coved into
   the T), `tinv [leads]`, `q [leads]` (pathological Q), `delta true|[leads]` (short PR + slurred upstroke), `wide` (QRS seconds),
   `lvh` (voltage ×), `rbbb`/`lbbb: true` (preset shapes). Ectopic beats are never morphed.
   Since app v0.22.4 `delta` is drawn for a **right-sided pathway**: V1 and V2 point down from their start, and in the other
   leads the slur runs straight into the QRS. Don't use it for a view whose words describe a left-sided pathway. `rbbb` gives
   RSR′ with an inverted T in V1 and a broad S in the lateral leads; `lbbb` gives a deep, wide S or QS in V1–V3 and a broad, notched R
   with an inverted T in the lateral leads.
5. **Words.** `criteria` is the course's criteria for the rhythm (the readout); `note`, `events` (short "look for" phrases)
   and every name restate the guide (§4a). The app adds the measured rate ("Ventricular rate ≈ 37/min · P waves ≈ 86/min").
   `weight` 1–3 = how much the course teaches it × how common it is; it orders the buttons and the default view.
6. **Layouts.** `12lead` = 3 × 4 (2.5 s a column, I II III · aVR aVL aVF · V1–V3 · V4–V6) with the `rhythm` lead (II) underneath,
   on the 25 mm/s grid (small boxes only when the drawing is ≥ 600 px wide); `strip` = one lead; `3strip` = up to four leads.
   Phones keep the twelve-lead with pinch zoom and the Strip button.
7. **In cards** a `widget` card's `state` is `{view (index or name), t (seconds, or "play"), layout, leads, hideName}`: a
   frozen frame at `t`; without `t` the whole trace; `"play"` loops it on the question side. Cards default to `layout:"strip"`
   (single or three strips are how exam stems show rhythms). The reveal shows the view's name, criteria and note.
8. **In guides** a cycle widget is an ordinary `data-ssw` figure (§6e rule 2) with a poster of the whole trace.
9. **Checks** (`packbuilder.cycle_errors`, `v013_errors`): kind, `dur`, tracks sorted within `[0, dur]`, phases/events inside
   `dur`, override ids exist, beat leads ⊆ `leads`, rule kinds and beat names, morph keys and leads, `site` values, every
   `sound` in `pack.sounds`, inert `scenes`/`conduction` SVG; 300 KB per widget as before.
10. **Five optional keys (app v0.21.0, v2.38)** on a `kind:"cycle"` widget: `sceneName` (the scene button's name;
   default "Heart view"); `rateRange: false` (no heart-rate menu; the documented `[low, high]` form stays valid and
   changes nothing); `ticks: [{t, label}]` (a time axis under the lanes, `t` in seconds within `dur`); a view's own
   `scenes` (replacing the widget's for that view); a view's `loop: false` (stops at the end instead of starting over).
   Without them a figure draws as before (`packbuilder.cycle_v021_errors`).
11. **Linked figures (kind ecg; app v0.22.4, v2.46): the heart beside the trace, lit with each beat.** All keys are optional. The app is
   still testing these keys, so most readers see the figure without them, as an older app draws it. Until they are on for
   everyone, write the `title`, `alt`, caption and pack note so they are true of the figure without them.
   - **`"pair": true`** on the widget keeps its `conduction` drawing on screen: beside the trace on a wide screen, above it on a
     phone. The widget must have the drawing. A card that hides the view's name (`hideName`) hides the drawing too, until the answer.
   - **The conduction drawing lights with each beat.** Name its parts by `id`, or by `data-site` when several shapes
     are one part: `san atria ra la av his rbb lbb accessory re-entry-av ventricles rv lv focus`. The app works out the timing
     from the view's `rule`; check every view on screen, and add `light` only where that is wrong.
   - **A view's `light`** has lists of parts, plus `from`: `late` (lights in the second half of the QRS), `early`
     (lights from the end of the P; with `delta`, list the pathway and the ventricle it reaches: `["accessory","rv"]`), `off`
     (never lights), `block` (red throughout), `circuit` (a loop that keeps running), and `from`, one part, where a beat with
     no P starts. Every name must be in the drawing. In a bundle branch block the healthy side finishes on time by itself.
     Example: `{"name":"Right bundle branch block", "morph":{"rbbb":true}, "site":"rbb",
     "light":{"late":["rv"],"off":["rbb"],"block":["rbb"]}, …}`.
   - **`site` as a list** (any ECG figure, paired or not): `"site":["rbb","lbb"]` marks both places under Where it blocks.
   - `packbuilder.cycle_v0223_errors` checks these keys; `cycle_errors` checks `site`.

---

## 6h. Sounds (`pack.sounds`) — v2.31

A pack carries **heart sounds as data**: the course's description of each sound (timing, shape, pitch, loudness, what changes
it). The app (v0.13.0+) synthesises the sound from it and draws its phonocardiogram from the same data, so one description is
one source of truth for both. An optional **real recording** can ride beside it.

```json
"sounds": {"as": {"name":"Aortic stenosis", "src":["W21-ICE","W21-L2"], "s1":1, "s2":0.4, "split":0.045, "fixedSplit":false,
  "extra":[{"type":"s4","t":-0.09,"gain":0.6}],
  "murmurs":[{"from":0.07,"to":0.40,"shape":"diamond","pitch":"harsh","gain":0.9,"breath":1.0,
              "where":"right 2nd intercostal space","radiates":"carotids","louder":["squatting"],"softer":["valsalva"]}],
  "note":"…the course's words…",
  "audio":{"src":"data:audio/mpeg;base64,…","credit":"Heart Sound and Murmur Library, R. D. Judge and R. Mangrulkar, University of Michigan Medical School (trimmed, re-encoded)","licence":"CC BY-SA 4.0","dur":5.8}}}
```

**Rules.**
1. **Times are fractions of the cycle**: 0 = S1, S2 at 0.46 (the app scales with the rate); negative = before S1 (an S4 at
   −0.09). `extra.type` ∈ `s3 s4 snap click`; `murmurs.shape` ∈ `diamond decrescendo crescendo plateau machinery`; `pitch` ∈
   `lo mid hi harsh scratch`; `gain` 0–1; `breath` = the inspiratory gain factor (Carvallo: 1.8); `split` seconds (Breathing
   widens it unless `fixedSplit`). `s1`/`s2` scale the heart sounds (a soft S2: 0.4). Parameters are tuned by ear, not facts —
   the facts are in `note`, `where`, `radiates`, `louder`, `softer`.
2. **Manoeuvres:** each word in `louder`/`softer` becomes a chip that makes the murmur ×1.6 louder / ×0.6 softer and says so;
   "inspiration" is the Breathing switch. Use the course's words ("squatting", "valsalva", "handgrip", "valsalva release").
3. **Ids are plain words** (`normal`, `split`, `third`, `fourth`, `as`, `mr` …): one id per sound across all packs, so a link
   or card in any pack reaches it. Avoid `s3`/`s4`-style ids in reader-facing text.
4. **Real recordings:** openly licensed, diagnosis-labelled clips only (PROPOSAL v1.1 §5.3), trimmed to ~5–6 s, mono MP3 or
   AAC ~48 kbps, as `data:audio/mpeg;base64,…`; **`credit` is required** (the source, its authors, "trimmed, re-encoded") with
   `licence`; the checks warn above 60 KB a clip. The pack's sources table, the atlas guide H_01 and the public credits line
   name the set. MP3 plays everywhere (Safari has no OGG).
5. **Where sounds play:** an atlas level's `sound` (§6f), a cycle widget's sound lane or a view's `sound` (§6g), a guide link,
   and a card:
   - **Guide link:** `<a href="#" data-sound="as" data-sound-pack="cardio_heart">Hear it ›</a>` after the paragraph that
     describes the murmur; the app mounts the player under that paragraph (a second tap closes it). Without
     `data-sound-pack` the first pack in the library with that id plays it — name the pack. If the named pack is not in the library
     the link offers to add it (as an atlas link does).
   - **Card ("Listen — what is this?"):** `{"type":"widget", "prompt":"Listen — what is this?", "answer":"Aortic stenosis",
     "state":{"sound":"as","hideName":true}}` — **no `widget` field**; `hideName` hides the name and note until the answer.
     Apps before v0.13.0 drop such a card (harmless).
6. **The player:** Listen / Pause (the first play is the tap — iPhone rule), the phonocardiogram with a moving playhead, rate
   (60 · 72 · 90 · 110), Breathing, the manoeuvre chips, Normal for comparison, Real recording (credit under the strip), the
   note as the readout, and "Low sounds (S3, S4, the rumble) need earphones." One sound plays at a time; it stops when the
   reader moves on. It plays through an `<audio>` element, so the iPhone silent switch does not mute it.
7. **Checks** (`packbuilder.sound_errors`): shape, the enumerations, `from < to`, `audio` a data:audio URI with a credit, the
   60 KB warning; `pack_checks.py` scans `name`, `note`, `where`, `radiates` as reader-facing text and keeps the audio out of the
   text scans; every `sound` named by a level, widget, card or same-pack guide link must exist.

---

## 6i. Calculators (`calc`) — v2.38

A risk score is never written into a pack by hand. There is **one master**, `Pack Tools/calc_master.json` (format:
`SCHEMA.md` beside its working set), **one engine** in the app (v0.21.0+), and **one reference pack**, "Risk Scores &
Calculators" (id `calc_master`), that holds every definition. `build_calc.py` builds it from the master. A pack that
uses a score cites it **by id only**. The app loads the Calculators pack the way it loads an atlas:
- it is paired with every citing pack at deploy;
- it is fetched on a tap of Calculate if the device lacks it;
- devices whose codes open a citing pack can open it.

The only calculator text a citing pack carries is each walk's `calcFb`: the score's name and link, shown when the
Calculators pack cannot be had. `build()` writes it from the master.

Ids in the master today: `frs_ccs`, `chads2`, `has_bled`, `cha2ds2_vasc`, `cha2ds2_va`, `caroc`, `frax_canada`
(calculators; FRAX is a lookup of the FRAX® paper charts for Canada and shows two results, with no bands); `chads65`
(walk-only: a rule, never drawn); `clem` (link-only: a card with the title and why there is no calculator). A new score
goes into the master first, with its examples, and passes `calc_tool.py test`.

**Cite a score only where the pack's own guide names it.** A walk step or a guide figure carries a calculator for a
score the guide teaches (its parts or its use). A score the guide never names is not added, however close it sits.

**FRAX is a chart lookup only.** It gives no bands, so its step never gets a `calcMatch`: put the treatment thresholds
in the step's own words, as the guide that cites it states them. Its master entry carries a `credit` line (the charts'
copyright and the trademark line) that the app shows on every view of the calculator: it stays word for word in the
master and is never shortened or left out.

### Two ways to cite

**1. On a decision-walk step** (the walk on a `curves` widget, §6e "Decision walks"):

```json
{"id": "risk", "type": "action", "text": "Estimate the 10-year cardiovascular risk", "calc": "frs_ccs", "added": true,
 "branches": [{"label": "", "to": "band"}]}
```

- `calc`: one id, or a list (`["chads2", "cha2ds2_va"]`). The step shows **Calculate** (or **Calculate <short>** for each
  when there are several; a link-only entry shows **About <short>**; a walk-only entry shows nothing). The calculator
  opens in place of the step, with **Back to the step** above and below it, and **Next** (below).
- `added: true` when the step, as its source draws it, does not name the score: the calculator then reads "Added by
  Study Suite. Source: <guideline>." Leave it out when the step itself names the score. In a pack built from another
  body's own material (a department's handouts, a society's algorithm), a calculator the source does not itself
  carry is marked `added` and shows its "Added by Study Suite. Source: …" line, even where the pack's guide names the
  score (v2.39).
- The step's own words are never changed to fit the calculator.
- `build()` adds `"calcFb": {"frs_ccs": {"title": …, "short": …, "link": {…}}}` to the walk, for each id the walk can draw.
  Never write it by hand. If the Calculators pack cannot be loaded, the step shows that name and link with "The calculator
  could not be loaded.", and the walk carries on.

**A result never chooses a branch; it only marks the matching option.** On the step's options, or on the next step's,
**`calcMatch`** names the result an option fits. No option is chosen for the student and none is disabled:

```json
{"label": "High (20 % or more)",       "to": "treat",   "calcMatch": ["High"]}
{"label": "Intermediate (10 to 19.9 %)", "to": "discuss", "calcMatch": [{"gte": 10, "lt": 20}]}
{"label": "Low (under 10 %)",          "to": "repeat",  "calcMatch": [{"lt": 10}]}
{"label": "High",                      "to": "bmd",     "calcMatch": [{"calc": "caroc", "band": "High risk"}]}
```

- An item is a **label** (a band label, a CAROC category label, or a rule outcome, exactly as in the master), or an
  object with `band` and/or a comparison `eq`, `gt`, `gte`, `lt`, `lte` (number results only: totals and the FRS lookup).
- **`calc`** names the calculator; it may be left out only when the walk cites one calculator. The result belongs to
  the walk, so a result from one step marks options on any later step.
- A comparison must hold over the whole result: an FRS of "> 30 %" matches `{"gte": 20}`; "< 2 %" matches `{"lt": 10}`.
- **Write a match only where it settles the answer.** A match may sit on only some of a step's options. Give an option
  one only where, for every result that satisfies it, that option is the right answer by the step's own wording.
  Example: on "Age 65 or over, or any CHADS2 factor?", "yes" carries `[{"calc": "chads2", "gte": 1}]`, because any
  score of 1 or more means yes; "no" carries none, because a score of 0 does not settle age 65 to 74, and a result of
  0 marks nothing:

  ```json
  {"label": "yes", "to": "oac", "calcMatch": [{"calc": "chads2", "gte": 1}]}
  {"label": "no",  "to": "art"}
  ```

  An option whose answer the score cannot settle gets no match. Check every result the score can give, not one example.

**What the student sees (app v0.21.2+).** On a calculator opened from a walk step, **Next** sits beside **Back to the
step**. It is dimmed until there is a result. It never chooses an answer:
- **A step with several options:** Next returns to that step. The option the result matches is marked ("Matches the
  calculated result: …"); when no option matches, or more than one does, the result line shows under **Calculate**
  instead. The student taps the answer.
- **A step with one way on:** Next goes on to the following step when exactly one of its options matches the result,
  and marks that option there, not taken. Otherwise it stays on the step with the result line shown.
- Above the button, "Matches: <option>" names the one option that will be marked; there is no line otherwise.
- **Back** after Next undoes one step at a time; after the move on, one Back returns to the calculator's step with its
  result still shown.
- Next shows on every calculator opened from a step, chart results included. `calcMatch` is not needed for it: a
  `calcMatch` only decides which option a result marks. A pack built for v0.21.0 needs no change; the keys are the same.

**2. As a figure in a guide:**

```json
"widgets": {"lipids_frs": {"type": "calc", "calc": "frs_ccs"}}
```

```html
<figure class="fig ssw" data-ssw="lipids_frs">
  <div class="sswfb"><b>Framingham Risk Score (10-year cardiovascular disease risk)</b> · CCS Framingham Risk Score calculator (https://…)</div>
  <figcaption>…</figcaption>
</figure>
```

- No `vb` or `alt`: the app draws a form. `added` works as on a step.
- Place it beside the guide's own teaching of the score; its caption is one plain line restating the guide.
- The `sswfb` block is what an older app (and print) shows. It is also what v0.21.0+ shows while the Calculators pack
  loads ("Loading the calculator…") or if it cannot ("The calculator could not be loaded."). Once drawn, the calculator
  hides it as a poster is hidden. Print it with `calc_tool.py fallback <id>`; never write it by hand. The address is
  plain text, not a link: a guide never links out (§6c).
- A walk-only entry cannot be a figure.

### Bake and check

There is no bake any more: a citing pack never carries definitions.

```bash
python3 "Pack Tools/calc_tool.py" check <pack.json>   # ids exist; no calcs; each walk's calcFb; exit 1 otherwise
python3 "Pack Tools/calc_tool.py" fb <pack.json> --out <out.json>   # writes each walk's calcFb (build() does this itself)
python3 "Pack Tools/calc_tool.py" fallback <id>       # the figure's sswfb block
python3 "Pack Tools/calc_tool.py" test                # every master example through the Python reading
python3 "Pack Tools/build_calc.py" --version X.Y --out "Study Packs/Pack_Ref_Risk-Scores-Calculators_vX.Y.json"
```

**A master change** (a new score, a corrected band) is a new version of the Calculators pack only, built with
`build_calc.py`. A new calculator or link-only entry must be placed in one of build_calc's groups (the build stops
otherwise). Citing packs need no rebuild unless a score's title, short name or link changed: 2u then warns that their
fallback text is older than the master.

`validate()` (and so `build()`) and `pack_checks` 2u make these ERRORS:
- a cited id not in the master;
- a citing pack carrying `calcs`;
- a citing walk without its `calcFb`, or one naming other ids than it cites;
- the Calculators pack's `calcs` differing from the master;
- a malformed `calc` or `calcMatch`;
- a `calcMatch` label that is not a band, category or outcome of its calculator;
- a comparison on a category, rule or chart result;
- a `calcMatch` without `calc` on a walk with several calculators;
- a `calcMatch` or figure on a walk-only entry;
- a calculator figure without its `sswfb` block.

No check can tell whether a match settles its option's answer, or whether the guide names the score: the writer checks
both, result by result, and the calculator, the step after Next and each guide figure are looked at as rendered before
the pack lands.

The Calculators pack opens from its library row: **Open calculators** shows every calculator and link card, grouped
(cardiovascular risk; atrial fibrillation: stroke and bleeding; bone), with Previous and Next between the groups.

Nothing a student enters is stored, synced or sent. The calculator in a walk keeps its answers while the walk is open
and clears them on Start again.

**Ranges are never written.** The app works out, from the definition's own tables, whether a number is picked from
ranges or typed:
- every place the definition tests the number gives a cut point (points rows, `when`, modifiers, table and rule
  conditions, band meanings, plus `min` and `max`);
- 12 ranges or fewer → ranges (up to three as buttons, more as a menu opening on "Choose…"), labelled from the cut points
  ("30–34", "< 0.9", "≥ 160", "75 or older");
- more than 12 (the CAROC T-score) → a typed field.

A corrected band in the master moves the ranges by itself in the next Calculators pack. There is no override key: if a
range ever reads wrongly, the fix is in the master's table, checked with `calc_tool.py test`.

Reference implementation: app v0.21.2's calculator block of `mountWalk` and `mountCalc`; `Pack Tools/calc_tool.py`,
`packbuilder.calc_errors` and `pack_checks` 2u (`calc_check`).

---

## 6b. Pharmacology data (`drugs[]`) — optional, powers the Pharmacology view

A pack **may** include a top-level **`drugs[]`** array. It is **optional and additive** — leave it out and nothing changes; include it and the app's **Pharmacology** view builds a cross-week **drug index** from every *enabled* pack: it merges your records (and those from other packs) by a stable id, groups them by drug class, and shows the faceted fields with a link back to the week/guide each fact came from. This is content the learner reads alongside the topic guides — only add it when your source material actually covers the drug.

**One record per drug, per pack:**

```json
{
  "id": "rx:metformin",
  "name": "Metformin",
  "class": "rx:biguanide",
  "facets": {
    "use": "First-line type 2 diabetes",
    "mechanism": "↓ hepatic gluconeogenesis; ↑ peripheral glucose uptake",
    "adverse": "GI upset, B12 malabsorption; rare lactic acidosis",
    "contra": "eGFR < 30",
    "monitoring": "Renal function, B12"
  },
  "ref": { "week": "Week 25 · Endocrine I", "topic": "Biguanide", "guide": "W25_02_Diabetes_Pharmacology.html" }
}
```

**Every drug the guides name gets a record** (pack-rules §8; 2026-12-11). `pack_checks.py` (2k) reads each guide's
text (tags, styles and entities stripped) for every name in the register (`drug_master.json`, as `drug_vocab.RX` reads
it — a name in brackets such as "albuterol" or "TXA" counts too; whole words, any case, acronyms as written). A drug
named with no record fails a first build (v1.0) and any pack listed in `DRUGS_ENFORCED` from its version; on older
packs it is a one-line warning until their next content update. Where the word is not the drug (albumin the serum
protein, a hormone named as physiology) or the guide names the drug only in a "not this" comparison it marks as such, exempt it in
`wkNN_content/drug_exempt.json` as `{"slug": "reason"}`; a reason is required.

| field | required | notes |
|---|---|---|
| `id` | yes | A **stable identifier**, `rx:<slug>`, where `<slug>` is the lowercase generic name, hyphenated — e.g. `rx:metformin`, `rx:atorvastatin`, `rx:piperacillin-tazobactam`. **Use the SAME id for the same drug in every pack** — that is exactly how the app merges, say, a statin mentioned in three weeks into ONE growing entry instead of three duplicates. Don't mint a new id for a drug that plausibly already has one. |
| `name` | yes | Human-readable display name (e.g. `"Metformin"`). |
| `class` | optional | A class id, `rx:<class-slug>` (e.g. `rx:statin`, `rx:ace-inhibitor`, `rx:sglt2-inhibitor`). The view groups drugs under their class heading. Use a consistent slug across packs; omit if no sensible class. |
| `facets` | yes | An object holding **only the facets your source covers**, drawn from exactly these keys: `use`, `mechanism`, `dosing`, `contra` (cautions/contraindications), `adverse` (adverse effects), `monitoring`, `interactions`. Each value is a **short phrase, not prose** — it renders as a faceted line. Include 2–5 of them; never invent keys. |
| `ref` | yes | `{ week, topic, guide }` locating the source so the view can link back. `week` = this pack's `weeks` string (or just the week label); `topic` = the **one** topic/section it's mainly taught under — **short (≤40 characters), never several topics joined with " / "** (it shows as a small source tag on the drug's lines); **`guide` MUST equal the `file` of a real `guides[]` entry** in this pack — the app deep-links to it. |

**Rules of thumb:**

- **Reuse ids; that's the whole point.** Consistent `rx:` ids across weeks are what let the index consolidate a drug; inconsistent ids produce duplicates. Pick the obvious generic-name slug.
- **One record per drug per pack** — don't repeat the same drug twice in one pack's `drugs[]`. (Across *different* packs is expected and is what merges.)
- **Short facet values.** Aim for the one high-yield phrase per facet, like the cram sheet's cue→answer density — not a paragraph.
- **`src` (v2.22).** When the pack has `sources`, each drug lists the codes its facets came from (`"src": ["L1-L2", "ICE"]`); the Pharmacology view hides a drug only when all of them are off.
- **One short `ref.topic`.** A drug drawn from several topics still names just the main one — e.g. `"GAD"`, not
  `"Social anxiety disorder / GAD / OCD / PTSD / Depression"`. The tag sits beside every facet line; a long one crowds
  the card, especially on a phone.
- **Point `ref.guide` at the guide that teaches the drug** (often a pharmacology or therapeutics guide). If you have no matching guide, you can still include the drug, but a valid `guide` file makes the back-link work.
- **It's optional.** If the week isn't drug-heavy, skip `drugs[]` entirely — an empty or absent array is fine and never fails validation.

---

## 7. Validation checklist (every item must pass)

**Pack:** JSON object with `id`, `pack`, `formatVersion`, `version`, `author`; `questions` and/or
`cards` arrays; a `guides` array if any item carries a `guide`.

**Each question:** `sys`, `topic`, `stem`; `options.length ≥ 2`; `correct` integer in
`0…options.length-1`; **`difficulty` ∈ {easy, medium, hard}**.

**Each card:** `sys`, `topic`, valid `type`; and by type — `mcq` (`prompt`, `options` ≥2, `correct`
in range) · `multi` (`prompt`, `options`, `correct` = array of in-range indices) · `cloze` (`text`
with ≥1 `{{…}}`) · `order` (`prompt`, `items` ≥2, in correct order) · `match` (`prompt`, `pairs` of
2-element arrays) · `qa` (`prompt`, `answer`) · `label` (`prompt`, `image` = data:image URI, `labels` = non-empty
`[{x,y,w,h,t}]` with x, y, w, h in 0–1, x+w ≤ 1, y+h ≤ 1, non-empty `t`; §6d). All non-`cloze` cards need a `prompt`.

**Item images (v2.27):** only `data:image/(webp|jpeg|png);base64` sources in a stem, prompt, answer or explain; no
script, handler or outside resource; the stem reads on its own; ~25 KB per image, ~1 MB of card images per pack.

**Detailed rationale (v2.35):** a `detail`, where present, uses `<b>`, `<i>`, `<br>` only and opens `<b>Why:</b>`; on
a question every wrong option appears by its exact text in `<i>…</i>` and the key does not; ≤ 1,400 characters; it
comes from `details.json` (§2 *Detailed rationale*), never from a fragment.

**Guides:** every `guide.f` used anywhere **resolves to a `guides[]` entry whose `file` matches**;
every `guides[]` entry has non-empty `html`; **the LAST guide is the pack's cram sheet (§6a)**.

**JSON hygiene:** 0-based `correct`; straight quotes; HTML inside strings must keep the JSON valid
(escape inner double quotes, or use single quotes inside the HTML).

**Parses cleanly (do this last):** the whole file is valid JSON with **no prose, code fences, or
citation/grounding/footnote markers** anywhere (see §8). Run it through a strict JSON parser — if it
doesn't parse, it won't import.

**Substance & coverage:** **topic guides synthesized by concept (§6) — typically 8–15 for a dense one-week
pack, each 10,000–20,000 characters of body** (not a single sparse page, not one guide per lecture),
**`groupBy:"topic"` with real topics — ~8–20 for a dense week, each spanning ≥3 items (§2, v2.19)**,
each with real sections/tables, **plus a cram sheet as the final guide (§6a)**; **most questions
and cards carry a `guide` pointer**; counts are **sized by the examinable material, scaled to the weeks covered and curated per §3b** (one item
per fact weighted by emphasis, no mirror cards, no repeats across guides, lower-yield items in Extras); difficulty lands near the **~30 / 55 / 15** easy/medium/hard
spread, with **hard** items testing contraindications, emergencies, or multi-step reasoning (not just
longer stems).

**Options & card mix:** **option length is not a cue (§3b.8):** distractors as specific and as long as the key, the key
the single longest option in ~25% of core items and never ≥ 1.5× its longest distractor; **no position-REFERENCING options** anywhere (`"A and B"`, `"both of the above"`,
`"the first option"`) — options are shuffled at render (§2). ("All/None of the above" are fine — the app
anchors them.) Card types are **varied, not cloze-heavy** (cloze ≲ 35% of the deck); **every `multi` card
has ≥1 false option** (never all-correct, never "all-but-the-last").

**Reader-facing text & plain fields (§2, §4a):** no HTML entities in any plain-text field (stems, options,
topics, card fields, guide titles); no source tags, timestamps, slide numbers, reportage ("the module
says"), working-notes conflict markers or meta/orientation text anywhere the learner reads; declarative
voice with no reader address outside quoted dialogue. **Every conflict between sources on an examinable
fact is called out in a "Sources differ" callout, adjudicated against a named external reference (§4a).**
Run the §7a leak and entity lints and clear them.

**Placement filled:** `school` / `year` / (`term`) / `course` / `weeks` are present (ask if unknown,
don't leave null), and **`course` is the grouping block shared across weeks (e.g. a course/block name),
not the week's subject.**

**Extras (v2.23):** lower-yield questions and cards carry `EXTRA` beside their real codes and the pack lists
`"EXTRA": "Extras"`; no guide, section or drug carries it; no exact duplicate, joke option or disputable key is in the
pack at all, in the core or in Extras (§3b).

**Figures (v2.26):** every figure has a caption restating the guide and a credit; no identifiable patient; no script,
handler or outside resource in any guide; guide length is judged on the text without figures; drawn diagrams checked at
phone width.

**Question types (v2.33):** if any question carries `task`, every question does, and each is one of `dx`, `loc`, `mech`,
`inv`, `mgmt`, `prog`, `rp`; chosen from what the question asks and its key (§2). `components`, if present, maps codes in
`sources` to `maps`, `ice`, `hsr`, `cbl` or `core`. Shares per type are not checked.

**Content sources (v2.22):** if the pack has `sources`, every question, card, guide and drug carries `src` with
codes from that table; `data-src` headings use only codes from their guide's `src`; the cram sheet and any
integrated review carry every code. Run the §7a source lints and clear them.

**Checks that cannot pass silently (v2.37):** `pack_checks.py` exits 0. Its 2j source guard ran (a master guide with no
readable `## Tag key` heading is an error, not a skip); every drug the guides name has a record or a reasoned exemption
(2k); the supplementary source is last (2l); the pack note for this version has no "I", "I've", "I'm", "I'll", "I'd"
(2m; "my", "me", "we", "our" are warnings — rerun the checker after writing the note); every class a drawing uses has a
rule (2n); cram headings can wrap (2o).

**Walks and calculators (v2.38):** a `curves` widget with `walk` passes `pack_checks.py` 2t: every box of the drawing
is a node with the drawing's words, every node can be reached, every end point is `type: "end"` with no branches, and
no case the app would silently ignore is left (§6e "Decision walks"). A pack that cites a calculator passes
`calc_tool.py check` ("PASS") and 2u: every id is in the master, the pack carries no `calcs`, each citing walk has its
`calcFb` (written by `build()`), every `calcMatch` names a band, category or outcome of its calculator or compares a
number result, and every calculator figure has its `sswfb` block from `calc_tool.py fallback <id>` (§6i). By hand, since
no check can: each score is one the guide names; each `calcMatch` settles its option for every result it covers; no FRAX
step has one. The walk is looked at as rendered before the pack lands (the overview, one path to an end, light and
dark), and so are the calculator, the step after Next and each calculator figure.

**Walks, two drawings (v2.39):** each walk carries both drawings, the list as its own fields and the flowchart in
`wide` from `WC.wide(…, like=…)`, or the tool's verdict (`None`, with its reason in the report) that the walk stays a
list; no chart is redrawn top-down in place, and no rule is loosened to force a flowchart. 2t passes and counts the
flowcharts ("K with a flowchart"). Looked at as rendered before the pack lands, at a phone width (390) and a wide one
(1100), light and dark: the flowchart and the list, one path to an end in each, each view's highlights, and the
button both ways (§6e "Two drawings").

---

## 7a. Build it programmatically and validate — don't hand-write the JSON

**If you can execute code (a Python sandbox, code interpreter, notebook, etc.), build the pack with a
script instead of typing JSON by hand.** Hand-authored JSON is where the import-breaking failures come
from — and they are *silent*: the user drags in the file and nothing appears, with no error. The most
common ones are mechanical and 100% catchable:

- **Minified / single-line JSON** that's unreadable and hard to diff → fixed by pretty-printing.
- **Citation / grounding / footnote markers your tooling injects** — `start_span`/`end_span`, `【…】`,
  ` ``` ` fences, `[1]`-style cites — **a single one makes the whole file fail to parse** (see §8).
- **Broken `correct` indices, unbalanced `{{…}}` cloze blanks, a `guide.f` that matches no guide, a
  question with no `difficulty`** — each silently breaks or degrades the pack.

The workflow that prevents all of the above:

1. **Assemble** the pack as a native data structure (lists/dicts), not a hand-typed string.
2. **Validate** it against the §7 checklist *and* scan for the §8 artifacts.
3. **Pretty-print** with 1- or 2-space indentation.
4. **Refuse to write/deliver** if validation fails — fix, then re-run.

> A validator checks **structure, not substance.** It cannot tell you a guide is too thin or a question
> is one shallow line — that's on the content instructions in §3 (volume) and §6 (substantive guides).
> Treat the heuristic warnings below (guide length, explanation length, counts) as nudges, not a pass.

### Reference validator (Python — copy, adapt, run)

```python
import json, re
from collections import Counter

CARD_TYPES = {"mcq", "multi", "cloze", "order", "match", "qa", "label", "spot", "widget"}   # label: v2.27 (§6d); spot, widget: v2.28 (§6e)
ARTIFACTS  = ["start_span", "end_span", "【", "】", "```"]  # any of these breaks the import
# §2: these fields are rendered as PLAIN TEXT — an HTML entity in them shows literally to the learner.
ENTITY     = re.compile(r"&(#\d+|#x[0-9a-fA-F]+|[a-zA-Z]+);")
# §6c (v2.26): figures are measured out of the guide length and must be inert and self-contained.
FIGS       = re.compile(r"<figure\b.*?</figure>|<svg\b.*?</svg>|<style\b.*?</style>", re.S)
EXT_SRC    = re.compile(r"""(?<![\w:-])(?:src|href|xlink:href)\s*=\s*["'](?!data:image/(?:webp|jpeg|png|svg\+xml);base64,|#)[^"']+["']""", re.I)
# §6d (v2.27): images inside items — data:image webp/jpeg/png only; the base64 is not text, so it is stripped
# before the entity and leak checks.
ITEM_IMG   = re.compile(r"<img\b[^>]*>", re.I)
DATA_IMG   = re.compile(r"^data:image/(?:webp|jpeg|png);base64,[A-Za-z0-9+/=]+$")
IMG_FIELDS = ("stem", "prompt", "answer", "explain")
PLAIN_Q    = ("stem", "topic")                       # + every string in options[]
PLAIN_C    = ("prompt", "answer", "text", "topic")   # + options[], items[], pairs[][]
# §4a: source apparatus that must not reach reader-facing text (warn — a clinical "14:00" can be legit).
LEAK       = re.compile(r"\b\d{1,2}:\d{2}\b|\bslides? \d+\b|\[[A-Z][^\]]{1,40}\]|standard knowledge|"
                        r"(?-i:CONFLICT|⚠)|\bkeyed as\b|\bas (taught|printed)\b|"
                        # v2.18: source reportage frames (§4a) — a "Sources differ" callout is the only legitimate hit
                        r"\b(the|this) (module|lecture|lecturer|deck|slides?|transcript|handout|session|workshop|panel|quiz|manual)(?:'s)? "
                        r"(says|states|keys|gives|lists|prints|calls|names|puts|adds|teaches|describes|presents|defines|own|version|answer|order|script|example|feedback|quiz)\b", re.I)
# ("CONFLICT" stays case-sensitive: lower-case "conflict" is ordinary prose, e.g. intrapsychic conflict.)
# §4a: reader address / coaching outside quoted dialogue (warn when frequent). Guides that quote interview
# scripts legitimately trip this — read the hits before rewriting.
ADDRESS    = re.compile(r"\b(you|your|you're|let's|we|we're|our)\b", re.I)

def _strings(v):
    if isinstance(v, str): yield ITEM_IMG.sub(" ", v)   # §6d: an item image is not text
    elif isinstance(v, list):
        for x in v: yield from _strings(x)

def _item_img_errs(xid, x):
    """§6d (v2.27): inline images in stem/prompt/answer/explain — data: webp/jpeg/png only, inert."""
    out = []
    for fld in IMG_FIELDS:
        s = x.get(fld)
        if not isinstance(s, str) or "<" not in s: continue
        if re.search(r"<script\b", s, re.I) or re.search(r"\son[a-z]+\s*=", s, re.I):
            out.append(f"{xid}: script or inline handler in {fld!r} (§6d)")
        if EXT_SRC.search(s): out.append(f"{xid}: {fld!r} loads an outside resource (§6d)")
        for tag in ITEM_IMG.findall(s):
            m = re.search(r"""\bsrc\s*=\s*["']([^"']*)["']""", tag, re.I)
            if not m or not DATA_IMG.match(m.group(1)): out.append(f"{xid}: <img> in {fld!r} must be a data:image webp/jpeg/png (§6d)")
    return out

def _label_errs(cid, c):
    """§6d (v2.27): label card — image is a data: URI; labels are boxes on the image (fractions) with text."""
    out = []
    if not (isinstance(c.get("image"), str) and DATA_IMG.match(c["image"])):
        out.append(f"{cid}: label image must be a data:image webp/jpeg/png URI (§6d)")
    labels = c.get("labels")
    if not isinstance(labels, list) or not labels:
        return out + [f"{cid}: label needs a non-empty labels[] (§6d)"]
    num = lambda v: isinstance(v, (int, float)) and not isinstance(v, bool) and 0 <= v <= 1
    for i, l in enumerate(labels, 1):
        if not isinstance(l, dict) or not all(num(l.get(k)) for k in ("x", "y", "w", "h")):
            out.append(f"{cid}: label {i} needs numeric x,y,w,h in [0,1] (§6d)"); continue
        if l["x"] + l["w"] > 1.001 or l["y"] + l["h"] > 1.001: out.append(f"{cid}: label {i} box runs off the image (§6d)")
        if not (isinstance(l.get("t"), str) and l["t"].strip()): out.append(f"{cid}: label {i} needs text t (§6d)")
        elif ENTITY.search(l["t"]): out.append(f"{cid}: HTML entity in label {i} text — use real characters (§2)")
    return out
# Options that REFERENCE specific other options break when the app shuffles. ("All/None of the above|
# these" are NOT flagged — the app v0.2.63+ anchors them to their slot.) Conservative on purpose, so it
# won't false-positive on legit answers like "Hepatitis A and B" or "Vitamin A and D".
POSITIONAL = re.compile(r"\b(both of the above|neither of the above|both of these|"
                        r"(option|answer)s? [a-e0-9]\b|"
                        r"the (first|second|third|fourth|last) (option|answer|choice))", re.I)

def validate_pack(pack):
    errs, warns = [], []
    for k in ("pack", "id", "formatVersion", "version"):
        if not pack.get(k): errs.append(f"missing top-level field: {k}")
    qs, cs, gs = pack.get("questions", []), pack.get("cards", []), pack.get("guides", [])
    gfiles = {g.get("file") for g in gs}

    ids = [x.get("id") for x in qs + cs if x.get("id")]
    for i, n in Counter(ids).items():
        if n > 1: errs.append(f"duplicate id: {i} (x{n})")

    for q in qs:
        qid = q.get("id", "?")
        if not all(q.get(k) for k in ("sys", "topic", "stem")): errs.append(f"{qid}: missing sys/topic/stem")
        opts = q.get("options", [])
        if len(opts) < 2 or not isinstance(q.get("correct"), int) or not (0 <= q.get("correct", -1) < len(opts)):
            errs.append(f"{qid}: bad options/correct")
        if q.get("difficulty") not in ("easy", "medium", "hard"):
            errs.append(f"{qid}: difficulty must be easy/medium/hard")
        if q.get("guide", {}).get("f") and q["guide"]["f"] not in gfiles:
            errs.append(f"{qid}: guide.f '{q['guide']['f']}' matches no guide")
        if len(q.get("explain", "")) < 80: warns.append(f"{qid}: explanation looks thin")
        for fld in PLAIN_Q + ("options",):
            for s in _strings(q.get(fld)):
                if ENTITY.search(s): errs.append(f"{qid}: HTML entity in plain-text field {fld!r} — use real characters (§2)")
        for fld in ("stem", "explain", "options"):
            for s in _strings(q.get(fld)):
                m = LEAK.search(s)
                if m: warns.append(f"{qid}: source apparatus in {fld!r}: {m.group(0)!r} (§4a)")
        for o in opts:
            if isinstance(o, str) and POSITIONAL.search(o):
                warns.append(f"{qid}: position-dependent option {o!r} — reword (options are shuffled)")
        errs += _item_img_errs(qid, q)

    for c in cs:
        cid, t = c.get("id", "?"), c.get("type")
        if t not in CARD_TYPES: errs.append(f"{cid}: bad card type {t!r}"); continue
        if "difficulty" in c: errs.append(f"{cid}: cards must NOT carry difficulty")
        if t in {"mcq", "multi", "order", "match", "qa", "label"} and not c.get("prompt"):
            errs.append(f"{cid}: {t} needs a prompt")
        if t == "mcq" and not (0 <= c.get("correct", -1) < len(c.get("options", []))):
            errs.append(f"{cid}: bad mcq correct")
        if t == "multi" and not (isinstance(c.get("correct"), list)
                                 and all(0 <= i < len(c.get("options", [])) for i in c.get("correct", []))):
            errs.append(f"{cid}: bad multi correct")
        if t == "multi" and isinstance(c.get("correct"), list) and len(c["correct"]) >= len(c.get("options", [])):
            warns.append(f"{cid}: multi marks ALL options correct — add a false option")
        if t in {"mcq", "multi"}:
            for o in c.get("options", []):
                if isinstance(o, str) and POSITIONAL.search(o):
                    warns.append(f"{cid}: position-dependent option {o!r} — reword (options are shuffled)")
        if t == "cloze":
            txt = c.get("text", "")
            if txt.count("{{") != txt.count("}}") or txt.count("{{") == 0:
                errs.append(f"{cid}: unbalanced/empty cloze blanks")
        if t == "qa" and not c.get("answer"): errs.append(f"{cid}: qa needs an answer")
        if t == "label": errs += _label_errs(cid, c)
        if t in {"spot", "widget"}:  # v2.28 (§6e): the figure must be in the pack; packbuilder checks the rest
            st0 = c.get("state") if isinstance(c.get("state"), dict) else {}
            w = (pack.get("widgets") or {}).get(c.get("widget"))
            if not c.get("prompt"): errs.append(f"{cid}: {t} needs a prompt")
            if t == "widget" and isinstance(st0.get("sound"), str):  # v2.31 (§6h): a sound card has no widget
                if st0["sound"] not in (pack.get("sounds") or {}): errs.append(f"{cid}: state.sound {st0['sound']!r} is not in the pack's sounds (§6h)")
            elif not w: errs.append(f"{cid}: {t} names widget {c.get('widget')!r}, which is not in the pack's widgets (§6e)")
            elif t == "spot" and c.get("target") not in {r.get("id") for r in w.get("regions", [])}:
                errs.append(f"{cid}: spot target {c.get('target')!r} is not a region of {c.get('widget')!r} (§6e)")
            if t == "widget" and not c.get("answer"): errs.append(f"{cid}: widget card needs an answer (§6e)")
        errs += _item_img_errs(cid, c)
        if t == "match" and (not c.get("pairs") or any(len(p) != 2 for p in c.get("pairs", []))):
            errs.append(f"{cid}: match pairs must be 2-element arrays")
        if c.get("guide", {}).get("f") and c["guide"]["f"] not in gfiles:
            errs.append(f"{cid}: guide.f '{c['guide']['f']}' matches no guide")
        for fld in PLAIN_C + ("options", "items", "pairs"):
            for s in _strings(c.get(fld)):
                if ENTITY.search(s): errs.append(f"{cid}: HTML entity in plain-text field {fld!r} — use real characters (§2)")
                m = LEAK.search(s)
                if m: warns.append(f"{cid}: source apparatus in {fld!r}: {m.group(0)!r} (§4a)")

    for g in gs:
        gid, h = g.get("file"), g.get("html") or ""
        if ENTITY.search(g.get("title") or ""): errs.append(f"guide {gid}: HTML entity in title — titles are plain text (§2)")
        if not h: errs.append(f"guide {gid}: empty html"); continue
        is_cram = "cram" in (g.get("title", "") or "").lower()
        fbody = re.sub(r"^.*?</style>", "", h, count=1, flags=re.S)        # skip the template head (font @import)
        if re.search(r"<script\b", fbody, re.I) or re.search(r"\son[a-z]+\s*=", fbody, re.I):
            errs.append(f"guide {gid}: script or inline handler in the guide (§6c)")
        if EXT_SRC.search(fbody): errs.append(f"guide {gid}: loads an outside resource (§6c)")
        h = FIGS.sub("", h)                                                  # length and leak checks read text only
        if len(h) < 1500: warns.append(f"guide {gid}: looks thin (<1500 chars)")
        elif len(h) < 5000 and not is_cram: warns.append(f"guide {gid}: thin ({len(h)} chars; working band 10–20k, §6)")
        elif len(h) > 22000 and not is_cram: warns.append(f"guide {gid}: very long ({len(h)} chars) — select examinable content or split by concept (§6)")
        body = re.sub(r"<style>.*?</style>", "", h, flags=re.S)
        leaks = [m.group(0) for m in LEAK.finditer(body)]
        if leaks: warns.append(f"guide {gid}: source apparatus leaked: {sorted(set(leaks))[:6]} (§4a)")
        text = re.sub(r"<[^>]+>", " ", body)
        words = max(1, len(text.split()))
        addr = len(ADDRESS.findall(text))
        if addr / words > 0.004: warns.append(f"guide {gid}: reader address {addr}x in {words} words — declarative voice (§4a)")
    if gs and not any("cram" in (g.get("title","") or "").lower() for g in gs):
        warns.append("no cram-sheet guide — every pack should end with a one-page cram sheet (§6a)")

    blob = json.dumps(pack, ensure_ascii=False)
    hit = [m for m in ARTIFACTS if m in blob]
    if hit: errs.append(f"citation/markdown artifacts present: {hit}")

    types = Counter(c.get("type") for c in cs)
    if cs and types.get("cloze", 0) > 0.35 * len(cs):
        warns.append(f"cloze cards {types['cloze']}/{len(cs)} (>35%) — vary the card mix (more qa/mcq/order)")
    if len(gs) < 6:
        warns.append(f"only {len(gs)} guide(s) — a dense one-week pack usually has 8–15 concept guides (§6); check for merged concepts")

    # §2 (v2.19): topics are real topics. Fragmented topics (mostly one item each) defeat the topic picker and weighting.
    tc = Counter(x.get("topic") for x in qs + cs if x.get("topic"))
    if pack.get("groupBy") != "topic":
        warns.append("no groupBy:'topic' — new packs and updates declare real topics (§2, v2.19); the app will group by guide")
    elif tc and sum(1 for v in tc.values() if v == 1) / len(tc) > 0.5:
        warns.append(f"groupBy 'topic' but {sum(1 for v in tc.values() if v == 1)}/{len(tc)} topics hold one item — "
                     "consolidate into real topics (§2); the app falls back to guide grouping")

    # §6b (v2.21): a drug's ref.topic is a small source tag — one short topic, never a joined list.
    for d in pack.get("drugs", []) or []:
        t = ((d.get("ref") or {}).get("topic") or "")
        if len(t) > 40 or " / " in t:
            warns.append(f"drug {d.get('id')}: ref.topic too long or joined ({len(t)} chars) — name the one main topic (§6b)")

    # §2 (v2.22): content sources — src codes on items/guides/drugs, data-src on guide headings.
    srcs = pack.get("sources") or {}
    if srcs:
        ds = pack.get("drugs", []) or []
        nosrc = [x.get("id") or x.get("file") for x in qs + cs + gs + ds if not x.get("src")]
        if set(srcs) == {"EXTRA"}: nosrc = []  # v2.24: a pack without source codes may carry Extras only
        if nosrc: warns.append(f"{len(nosrc)} items/guides/drugs carry no src (first: {nosrc[:3]}) — tag every one (§2)")
        unknown = sorted({c for x in qs + cs + gs + ds for c in (x.get("src") or []) if c not in srcs})
        if unknown: errs.append(f"src codes not in sources: {unknown}")
        for g in gs:
            codes = {c for m in re.finditer(r'<h[1-6][^>]*\sdata-src="([^"]*)"', g.get("html", "")) for c in m.group(1).split()}
            bad = sorted(codes - set(g.get("src") or []))
            if bad: warns.append(f"guide {g.get('file')}: data-src codes outside the guide's src: {bad}")
        # §2 / §3b (v2.23): Extras — the reserved code EXTRA marks lower-yield questions and cards.
        if "EXTRA" in srcs:
            xs = [x for x in qs + cs if "EXTRA" in (x.get("src") or [])]
            only = [] if set(srcs) == {"EXTRA"} else [x.get("id") for x in xs if not [c for c in x.get("src") if c != "EXTRA"]]
            if only: warns.append(f"{len(only)} items carry only EXTRA (first: {only[:3]}) — keep their real source codes too (§2)")
            xgd = [x.get("id") or x.get("file") for x in gs + ds if "EXTRA" in (x.get("src") or [])]
            if xgd: warns.append(f"guides/drugs carry EXTRA {xgd[:3]} — Extras are for questions and cards only (§2)")
            if qs + cs and len(xs) > 0.6 * len(qs + cs):
                warns.append(f"{len(xs)} of {len(qs + cs)} items are Extras — cut the pack rather than park most of it (§3b)")
    elif any(x.get("src") for x in qs + cs + gs):
        warns.append("items carry src but the pack has no sources table — add sources {code: label} (§2, v2.22)")

    # §6d (v2.27): card-image budget — about 1 MB of images in questions + cards per pack.
    ib = sum(len(m) for x in qs + cs for fld in IMG_FIELDS + ("image",) if isinstance(x.get(fld), str)
             for m in re.findall(r"data:image/[a-z+]+;base64,[A-Za-z0-9+/=]+", x[fld]))
    if ib > 1_000_000: warns.append(f"card images total {ib // 1024} KB (> ~1 MB) — shrink or drop some (§6d)")

    # §2 (v2.33): question types. Optional; once any question carries a `task`, every question needs one.
    TASKS = ("dx", "loc", "mech", "inv", "mgmt", "prog", "rp")
    typed = [q for q in qs if "task" in q]
    for q in typed:
        if q.get("task") not in TASKS:
            errs.append(f"{q.get('id', '?')} task {q.get('task')!r} is not a question type ({', '.join(TASKS)})")
    missing = [q.get("id", "?") for q in qs if "task" not in q] if typed else []
    if missing:
        errs.append(f"{len(missing)} question(s) have no task in a typed pack (every question needs one): "
                    + ", ".join(missing[:12]) + (" …" if len(missing) > 12 else ""))
    comps = pack.get("components")
    if comps is not None:
        if not isinstance(comps, dict) or not comps:
            errs.append("components must be a non-empty object {source code: component}")
        else:
            for code, v in comps.items():
                if v not in ("maps", "ice", "hsr", "cbl", "core"):
                    errs.append(f"components[{code!r}] = {v!r}: use one of maps, ice, hsr, cbl, core")
                if code == "EXTRA" or (srcs and code not in srcs):
                    errs.append(f"components names {code!r}, which is not one of the pack's sources")

    diffs = Counter(q.get("difficulty") for q in qs)
    print(f"questions={len(qs)} cards={len(cs)} guides={len(gs)} "
          f"difficulty={dict(diffs)} cardtypes={dict(types)}")
    # §3b.8 (v2.25): option length must not be a cue. Core (non-EXTRA) questions + mcq cards: the key is the single longest
    # option in about a quarter of items (chance); flag a share above 40% and any key ≥ 1.5× its longest distractor.
    core = [x for x in qs + [c for c in cs if c.get("type") == "mcq"] if "EXTRA" not in (x.get("src") or [])]
    longest, lop = 0, []
    for x in core:
        L = [len(o) for o in x.get("options", [])]; k = x.get("correct", -1)
        if not (isinstance(k, int) and 0 <= k < len(L)) or len(L) < 2: continue
        rest = max(v for i, v in enumerate(L) if i != k)
        if L[k] > rest: longest += 1
        if L[k] >= 1.5 * rest: lop.append(x.get("id"))
    if core and longest / len(core) > 0.40:
        warns.append(f"key is the longest option in {round(100 * longest / len(core))}% of {len(core)} core items (chance ~25%) — rebalance the options (§3b.8)")
    if lop: warns.append(f"{len(lop)} lopsided item(s), key ≥ 1.5× its longest distractor (first: {lop[:3]}) — give the distractors the key's length (§3b.8)")
    return errs, warns

# usage:
# errs, warns = validate_pack(pack)
# for w in warns: print("warn:", w)
# if errs:
#     for e in errs: print("ERROR:", e)
#     raise SystemExit("NOT WRITTEN — fix the errors above.")
# with open(out_name, "w", encoding="utf-8") as f:
#     json.dump(pack, f, ensure_ascii=False, indent=1)   # pretty-printed, never minified
```

**If you cannot run code,** you can't skip validation — you just do it by hand: re-read §7 item by item,
then paste the finished text into a strict JSON parser (per §8) and confirm it parses *before* delivering.

---

## 8. Output instructions

> **⚠ Output hygiene — the #1 cause of a pack that won't import.** The pack file must be **pure,
> valid JSON and nothing else.** Before you deliver:
> - **No prose, no explanations, and no Markdown code fences** inside the file — the file is JSON from
>   the first `{` to the last `}`.
> - **Strip every citation / grounding / source / footnote marker your tooling may inject** — e.g.
>   bracketed span tags like `[span_0](start_span)…[span_0](end_span)`, `【…】`, superscript reference
>   numbers, or `[1]`-style cites. **A single stray marker anywhere makes `JSON.parse` reject the
>   entire file**, so the user sees nothing import.
> - **Parse-test the final text with a strict JSON parser** (it either parses cleanly or it doesn't).
>   Also re-run the §7 checklist. Do not hand over a pack you have not verified parses. **If you can run
>   code, do all of this with the §7a validator rather than by eye — it catches every artifact above.**

When you finish, produce **one downloadable file** (not just code in chat):

1. The **pack `.json`**, **with the topic guides embedded** in `guides[]`. This single file is the
   complete deliverable — the embedded guides make it fully self-sufficient (Topic Guides reader
   included). **Name the file to mirror the pack's placement (§2)** so the learner's packs stay
   organized and sort sensibly in a folder: **`<Year>_<Course>_Week<NN>_<Subject>_v<ver>.json`** —
   e.g. `Year1_CPC1_Week09_Pediatrics_v2.0.json`, or `Year1_Cardiology_Week12_Arrhythmias_v1.0.json`.
   Drop any level the learner doesn't use (a single-week pack with no course is just
   `Week12_Cardiology_v1.0.json`), and use the same week number(s) as the `weeks` field so name and
   metadata agree. The filename is for the learner's convenience only — inside the app, packs are
   identified by `id` and sorted by their `school`/`year`/`course`/`weeks` fields, not the filename.
2. A short report in chat: how many questions (and the easy/medium/hard split), how many cards, and
   which guides are embedded.

Do **not** emit standalone guide `.html` files unless the user asks for printable copies.

---

## 9. How the human uses the output (for your closing summary)

1. Open the app at **https://studysuite.app** (nothing to install; a local copy of the
   app `.html` works identically).
2. Drag the new `.json` pack onto the drop zone — it persists and appears in the **Content
   library**, toggleable on/off. (The site also offers the author's default packs with one-click
   "+ Add to library".)
3. Pick a **Session difficulty** — Easy/Medium/Hard are multi-select toggles, "All" selects all
   three — for Practice and Exam; **Review** ignores difficulty. Open **Topic Guides** to read the
   bundled guides.
4. **Backup** periodically — one file with packs, progress, and settings, restorable anywhere.

Load multiple weeks and toggle to whatever's being studied. Add weeks anytime by generating more
packs with this guide. Bump each pack's `version`/`updated` when you revise it.
