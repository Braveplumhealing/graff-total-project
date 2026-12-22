# NOW — where we are (Johnny's "You Are Here" note)

*The one place that answers **"where are we?"**. When Johnny says **"Mr Rogers, where are we?"**
— or any window opens — read this FIRST and hand him the current state + the next step in a few
warm lines. Mr Rogers keeps this current and **updates it at the end of every working session**.
A lost chat window loses nothing: the thread lives here and in the repo, never in the
conversation. His main window is the session titled **"Brave Plum Healing."***

**Last updated: 2026-12-22** (Johnny Bits only; other items as of September).

## 🌟 The North Star — "The Chair Test" (July 2027)
Brand established · a practice of **3–5 clients/week** · online workshops live · retreats
established & well run · a **healthy, non-overwhelming** social presence · organic growth
("dollars find me on purpose") · the **website as the engine** · the book **"We Endeavor
Forth"** published. Full plan: `docs/BUSINESS-PLAN-2027.md`.

## 🔭 In flight now
- **Johnny Bits** (NEW 2026-12-22) — short pieces and one-liners from the book, in Johnny's own words,
  at `/bits.html`, plus one quote on each of five service pages. All wording lives in
  `content/_data/bits.json`. **Johnny said yes to go live 2026-12-22.** The manuscript stays in the
  private vault; only bits he has approved come into this repo. **↳ NEXT:** add pieces as he picks them.
- **A Walk Around the Block** (the video show) — Ep 1 shipped; playbooks written (two-camera
  Mevo, Descript branding, show grammar); standing rule: **never filmed live**; the windy 9/1
  footage was dropped, so the next episode **starts clean**.
- **The Well Within** (self-love workshop) — built & live at **$22.80**; first circle
  **September 2026, evening still TBD by Johnny** (+ Zoom host).
- **Self Love is the Canon of our Times** — design v1 done 2026-09-09 (`brain/workshops/self-love-canon.md`
  + Artifact). Two products: a **$22.80 workbook** (TaT-branded) + a **$228 half-day virtual
  training** (= the workshop; workbook free with it). TaT to get a $228 training too.
  **$22.80 workbook ✅ drafted 2026-09-09** (`brain/workshops/canon-workbook.md` + Artifact) —
  needs Johnny's **crisis-support line** + go to ship (then print PDF + Stripe link). **Still to
  build:** the $228 training page + link — **need from Johnny:** training format (online/host) +
  first date. Nothing ships until he approves.
- **The Space Between Us** (couples workbook) — **Johnny's full rewrite is the master (v2)**; his words
  verbatim, we only brand/lay out. **North star: a GLOBAL, multilingual product** → no region-specific
  numbers. **DECIDED 2026-09-14: it's a PRINTED, pencil-and-paper workbook** (couples off screens); the
  web Artifact is a faithful *preview*, not typed in. **DONE 2026-09-14 (AM):** plum-blossom section
  dividers; moved "So, lover… Let's begin" to close the Welcome; and a full **workbook writing-space**
  build — ruled lines after every private prompt, a "Note what you heard" panel in each Come Together, a
  "Carry this" block in each To Carry, Part 8's agreement fill-in form, Part 10's create canvas; plus
  formatting mends (rejoined Word-split prompts, both bold-number styles, Part Two headings→Title Case).
  Builder at `brain/workshops/build-workbook-page.mjs`. **TRUE PRINT PDF DONE 2026-09-14:**
  `The-Space-Between-Us.pdf` — 69 pages, US Letter, ruled writing space throughout, **plum blossom in the
  bottom-right corner of every page** (delivered to Johnny). Made with the Mac's own Chrome via
  puppeteer-core + Chrome `footerTemplate` for the corner mark; recipe `brain/workshops/gen-pdf.mjs`
  (build the HTML, then run gen-pdf.mjs). **TWO-WORKBOOK SET DONE 2026-09-14:** delivered
  `The-Space-Between-Us-Partner-A.pdf` + `…-Partner-B.pdf` (69pp each, US Letter) — same workbook inside,
  covers differ (Partner A/B + "This book belongs to ___"). Builder takes `PARTNER=A|B`. **COVER LOCKED
  2026-09-14:** after several rounds (Johnny: not childish, more romantic, natural branch, "impressionistic"),
  the front cover is an **impressionist plum-blossom** painting on the plum ground — gradient-modeled petals
  with one shared light, lost-and-found edges dissolving into the plum, broken-color dabs + halation, depth
  hierarchy (ghost → mid-mass → few crisp heroes), a filled dark branch (SVG `coverArt()`; technique from the
  impressionist research workflow, recorded in decisions). **WHOLE SET UPDATED & DELIVERED 2026-09-14:** both
  partner PDFs (69pp, US Letter, 3.4MB — painterly cover rasterizes larger), web Artifact republished, and the
  **safety-page trim** folded in. **↳ NEXT:** set a **price for the pair** + a Stripe bundle link. Then:
  global helpline line, translations, optional POD bound edition.
  **↳ PRINTED 2026-09-15:** Johnny picked up the printed workbook from the printer ("looks amazing") — 2
  copies (one for him + wife, one for the friend who inspired it). More edits expected down the road.
- **Kittitas County Chamber of Commerce — staff-retreat discovery proposal** (NEW 2026-09-15). Johnny is
  proposing a neutral, confidential "discovery" phase (staff survey + a separate confidential leadership
  reflection with CEO Amy McGuffin) before designing the Chamber's annual retreat. Mr Rogers reviewed his
  draft and built a **polished, editable Word proposal** (`Chamber-Retreat-Discovery-Proposal.docx`,
  Brave-Plum-styled) with refinements folded in: warm credibility opener, kept the CEO's personal material
  OUT of the written doc, added a data-handling/deletion line, small-team-anonymity candor, and a
  **fixed discovery fee** framing (Johnny to set the $ — money is his call). Delivered to Johnny.
  **↳ NEXT:** Johnny sets the fee; then optionally draft the confidential survey + invitation message.
  Source (`build-proposal.cjs`/.docx) is in scratchpad, NOT committed (client-confidential) — commit to repo
  only if Johnny wants it stored there. Built via the docx skill (needed `npm i docx` in scratchpad; no
  LibreOffice/pandoc locally, so no rendered preview — content verified via the doc XML).
  **↳ ADDENDUM A DONE 2026-09-15:** built the matching **Staff Retreat Discovery Survey** Word doc
  (`Addendum-A-Staff-Retreat-Discovery-Survey.docx`) from Johnny's draft, refinements folded in (estimate →
  ~10–15 min; Q5 frequency scale cleaned; Q11 re-lists its options; Q1/12/13/15 optional; kept his neutral
  framing + mission/vision language verbatim — Johnny to confirm it matches the Chamber's official wording).
  Delivered. **OPEN:** the proposal still says the survey is "5–10 min" while the survey now says 10–15 —
  reconcile (offered to update the proposal). Source in scratchpad, not committed (client-confidential).
  **↳ RESOLVED 2026-09-17 — Amy's feedback addressed + priced:** Amy sent detailed notes; Mr Rogers revised
  the **survey to v2** (12 Qs: Q6 un-barreled into candor/follow-through/respect; "integrity" removed; Q13
  reworded to Amy's exact language; added her "topics for another process" guardrail; leadership reflection now
  answers the **same core questions** as staff; informal-instrument framing stated). Revised the **proposal to
  a single BUNDLE: discovery + a half-day retreat, flat $2,280** (no travel charge, 50/50, "confirmed later"
  ambiguity removed). **Johnny's pricing decision: $2,280 for the bundle, plus a gracious note asking Amy to
  give him serious consideration for her own leadership-growth support down the road.** Both revised docs +
  a ready-to-send reply delivered to Johnny. **NEXT:** Johnny sends to Amy; then build **Amy's
  leadership-reflection survey** (same 12 core Qs, framed for her). Client sources in scratchpad, not committed.
- **Personalized "We Endeavor Forth" coaching companions** (NEW 2026-09-16) — productize the book into
  per-client 12-week workbooks/courses (see decisions.md). **FIRST DRAFT BUILT overnight 2026-09-16→17:**
  **"The Eagle Course" — a 12-week self-worth workbook** drawn from the book (Intro→Know→Love→Be→Serve),
  designed by a 6-agent research+red-team workflow, written in Johnny's voice, built through the workbook
  pipeline (feather cover, teaching + ruled reflection space + weekly practice + "bring to your session" box
  each week, coaching-not-therapy care page). **Delivered to Johnny (PDF).** Files kept in the **private
  vault** (`~/Documents/BravePlum-Vault/eagle-course/`: the-eagle-course.md, build-eagle.mjs, gen-pdf-eagle.mjs,
  PDF) — NOT in the repo, because the course retells the vaulted book's stories (IP). **MUST-FILL before it
  ever reaches a client:** the crisis-support line (flagged `[Johnny to fill]` on the care page). **OPEN for
  Johnny (AM):** (1) confirm the 4-week self-worth heart vs a standalone midpoint pause; (2) make sure the
  course's 12-week arc lines up with his existing 1:1 program arc; (3) personalize for the client via the
  session seam, not on the page. Client details stay between Johnny + Mr Rogers (not committed).
- **Artist Grant** — "The Journey to Self Love" **submitted 2026-08-28** to the City of
  Ellensburg; awaiting response (follow up late September).
- **Speaking** — all four keynotes written (The Aligned Life · Conflict as Catalyst · Leading
  from the Inside Out · The Courage to Change). See `brain/speaking/`.
- **Brand** — Brand Pack + 8-page Guidelines out to the Marblism team; Facebook, Instagram,
  and LinkedIn dressed.

## 💳 Money (reference)
Sessions **$228 / 90-min** · full day **$2,280 + T&E** · coaching **6-wk $1,228 / 12-wk
$2,280** · micro-products **$2.28** (Mini Lesson, the Walk) & **$22.80** (Well Within).
LIVE Stripe links only — **only Johnny moves money.**

## 📍 Where we left off — 2026-09-09 (morning)
Merged three PRs (the multicam + video-branding playbooks and the windy-footage cleanup);
Johnny: *"we'll start clean with the next one"* — i.e., the next Walk episode begins fresh.
(Later that day: this window renamed to "Brave Plum Healing"; this NOW note created; confirmed the old
placeholder Stripe links **$450/hr and $5,000/day are still OFF** (deactivated 2026-08-11) — real $228/$2,280 links live;
Stripe bank/payouts **confirmed connected**; and **designed the flagship workshop "Self Love is the Canon of our Times"**
(brain/workshops/self-love-canon.md + Artifact) — awaiting Johnny's format/price/dates.)

## 👉 Next step (Johnny's pick)
The next Walk episode · lock The Well Within's first-circle evening · or whatever's on his mind.

## ✋ Waiting on Johnny (one tap / one word each)
- **Email deliverability (open 2026-09-13):** outlook.com business mail lands in recipients'
  **spam** (confirmed via Gmail test — sending works, filters quarantine it). Immediate:
  recipients mark "not spam" + add contact. Durable fix: move business mail to **domain email**
  (johnny@braveplumhealing.com, SPF/DKIM/DMARC — see docs/EMAIL-SETUP.md). Restore the signature
  (lighter). **Johnny sends one-to-one and chose ROAD A (2026-09-13): keep braveplumhealing@outlook.com,
  no new address** (domain-email/M365 paused — available anytime, `docs/EMAIL-SETUP.md`). Fix = reputation:
  recipients mark "not spam" + add contact; plain, few-link messages. **Signature: FULL branded one
  restored** — copy-paste source published at **braveplumhealing.com/email-signature.html** (noindex;
  `content/email-signature.njk`; images `/assets/emblem-email.png` + `/assets/signature-name.png`). The
  signature was NOT the spam cause (his signature-less test still hit spam), so the brand stays; a plain
  `signature-lite.txt` remains only as an optional hedge. Honest limit: @outlook.com can't carry its own
  SPF/DKIM/DMARC, so first mail to brand-new people may still occasionally hit spam (domain email fixes that).
- Pick **The Well Within's evening** (+ Zoom host).
- Grab the free **GoatCounter** code (analytics light up the moment it lands).
- **Pin** the "Brave Plum Healing" window to the top of the sidebar.
- **Grant** follow-up if nothing's heard by late September.
