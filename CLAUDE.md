# Ravken Environmental Solutions — Claude Code project rules

This file is read automatically at the start of every Claude Code session in this repo.
It is the single source of brand, document-control and data-handling rules for code and
generated output. If a rule here conflicts with something in a chat, this file wins.

## 1. Who and what

- Company: Ravken Environmental Solutions Inc. (BC, incorporated Aug 2026), 100% Indigenous-owned.
  Environmental monitoring, mitigation, permitting/assessment, construction environmental monitoring,
  equipment rental. Northwest BC. Tagline: "Owned by the land we work on."
- Owner/decision-maker: Chaz Ware (CEO). Address the user as Chaz. Formal/legal name on documents: Chasz Jeremy Ware.
- System of record for documents: Google Drive (chaz@ravken.ca). The Mac mirror is
  `~/Documents/Ravken Environmental Solutions` — same tree, not authoritative.
- Ravken Ops (this codebase, if you are in it) is the system of record for field ops and
  compliance: FLHA/JSA, inspections, certifications, incidents, corrective actions, equipment.

## 2. Brand assets — where they are in this repo

All brand files live in `docs/brand/`. Use them; never re-create, restyle or approximate them.

| File | Use |
|---|---|
| `docs/brand/RAV-DC-MAN-001_Brand-Guide_Rev0.pdf` | THE authority on identity, colour, type, imagery and application. Read it before any visual work; §3–§4 below summarise it. |
| `docs/brand/logo/ravken-logo.svg` / `.png`, `ravken-navmark.svg` / `.png` (icon mark), `ravken-logo-white.pdf` for dark bands | Only approved logo files. No redraws. |
| `docs/brand/tokens.css` / `docs/brand/tokens.json` | Colour and type tokens for web/app UI. Import these; don't hard-code hex. |
| `docs/brand/RAV-DC-PRO-001_Document-Control_Rev*.pdf` | Numbering, naming, classification, register rules. |
| `docs/brand/templates/RAV-DC-TPL-004_Brochure-Template_Rev0.html` | Brochures, capability statement, project sheets → render to PDF. |
| `docs/brand/templates/RAV-DC-TPL-005_Marketing-One-Pager_Rev0.html` | Marketing one-pagers → render to PDF. |
| Word templates (TPL-001/002/003) | Not in this repo — they live in the Ravken Ops repo under `docs/brand/templates/` and in Drive `01_Document Control/Master Templates`. This repo produces web pages and HTML→PDF pieces only. |

If a file listed here is missing, stop and say so — do not substitute a look-alike.

## 3. Brand constants (apply everywhere: UI, PDFs, emails, generated docs)

Two surfaces, one brand. Web/app and printed documents use different type but the same palette.

- Web and app UI (this repo's pages, Ravken Ops screens, HTML→PDF marketing pieces): typeface
  **Figtree** (loaded per `styles.css`); ground charcoal `#2E3133`; the gold pair and the
  WCAG-checked gold text tokens as defined in the site's `styles.css` — read that file, do not
  re-derive values. `docs/brand/tokens.css` mirrors the shared palette.
- Documents of record (Word reports, letters, memos, COR exports): typeface **Calibri**, with
  Carlito as the metric-compatible fallback where Calibri is unavailable. Body 11pt near-black.
- Two golds by design (Brand Guide §4): documents use Ravken Gold `#B8912F`; web/app uses the
  Web Gold family `#A8853F` / `#C4A15C` / text `#836629` / large `#9C7B3A`. Never swap them.
- Shared palette: document gold `#B8912F` (primary accent), gold-on-dark `#E8C971`, near-black `#1A1A1A`
  (document body text), grey `#444444` (secondary text), cream `#FBF6E9` (panels/alternate rows),
  hairline `#D8D8D8` (borders). No other accent colours without Chaz's sign-off.
- Tables: gold header row with white bold text; hairline grey borders; cream alternating rows.
- Callouts: single cream cell with an 18pt gold left rule and a bold gold lead-in label.
- Document headings: H1 16pt near-black with gold bottom rule; H2 13pt gold; H3 11.5pt grey;
  numbered 1.0 / 1.1 / 1.1.1.
- Tagline (Brand Guide §2.2): "Common Sense, Constructable Solutions" — beside/under the logo,
  hero, title slides, signatures. Positioning line: "Owned by the land we work on" — body copy
  and section openers only, never against the logo. Never both in one header, footer or banner.
  OPEN ITEM: the live site hero still shows the positioning line; swap at next deploy.
- Figtree weights (web): 900 headings, 400 body (16 px min), 700 eyebrows/buttons/nav. Photos:
  natural colour, no tints or overlays; text goes on solid panels. Clear space: half the lockup
  height on all sides. Full detail in the Brand Guide.

## 4. Logo prominence — non-negotiable

Chaz dislikes small logos. Minimums: report covers ~2.8" wide (template native); letterhead,
memos, one-pagers at least 2" wide in the header; designed HTML/PDF pieces at least 1" tall in
the top band; web/app header: the logo is the largest element in the header bar.
When space is tight, take it from margins, spacing or body text — never from the logo.

## 5. Document control (any file this repo generates that a human will read or file)

- Number: `RAV-<FUNC>-<TYPE>-<###>`. FUNC ∈ CR DC HS HR FIN BD PRJ EQ PN IT.
  TYPE ∈ MAN POL PRO PLN FRM REG RPT TPL AGR SUB. There is no MEM or STR type — memos are RPT.
- Controlled document filename: `<DocNo>_<Short-Title>_Rev<N>.docx`.
  Records: `YYYY-MM-DD_<Type>_<Subject>.pdf`. Hyphens inside a field, underscores between
  fields. Never "final", "latest", "v2" in a filename.
- Classification on every document: Public / Internal / Confidential / Restricted.
- Header: company name, document title, doc number, revision. Footer: classification,
  issue date, page x of y.
- Every new or revised controlled document gets a row in the Controlled Document Register
  (RAV-DC-REG-001). Numbers are permanent and never reused. Check the register before assigning
  a number — RAV-FIN-PLN-001 was once double-assigned.
- Drive tree `00_Company Records` … `99_Archive` is fixed. Never create new top-level folders.
- Reports/plans/manuals are built FROM `Ravken_Report_Template_v3.docx` so styles inherit —
  never restyled by hand. Letters from TPL-002, memos from TPL-003. Brochures and one-pagers
  from the TPL-004/005 HTML rendered to PDF (Letter, printBackground on, images as data URIs).
- The rate card (RAV-FIN-REG-002) is one page, Confidential, and is never emitted, exported
  or attached by any code path. Quote from it; never send it.

## 6. Data handling and security

- Never write personal, family, medical or legal-matter content into any Ravken output,
  fixture, seed data, test, log or commit. That material lives outside this repo and outside
  the Ravken Drive.
- Never place credentials or ID numbers in generated documents or code: SIN, bank/card
  numbers, WorkSafeBC account number, CRA business number, status-card registration numbers.
  Leave the field blank and marked "complete by hand".
- Secrets go in `.env` (git-ignored) or the platform's secret store, never in source.
- Client and Indigenous-governance data is Confidential by default. No third-party analytics
  or logging on pages/screens that show it without explicit approval.
- Compliance wording is stated exactly as it is: COR is "in progress" (answers "no" on yes/no
  prequalification fields, with target date in comments) until certified; insurance is
  "in placement" until bound. Never let a copy-edit upgrade compliance claims.

## 7. Verification before you call anything done

- Render generated PDFs and look at them: logo present and at minimum size, no bracketed
  placeholders, one-page limits respected, TOC populated where the format has one.
- For UI work: screenshot the header on desktop and mobile and confirm the logo rule in §4.
- Run the existing test suite and linter; do not skip them to save time.
- Summarise what changed in one short paragraph; no recaps of the process.

## 8. Working style with Chaz

Direct recommendation first, reasoning second, no padding. Verify current external facts
(pricing, regulations, program rules) rather than relying on memory. When a decision is
genuinely his (spend, brand change, compliance wording), ask once, concisely, then proceed.
