# PFL Fitness Directive Builder

A single-page, no-backend tool for USAF Physical Fitness Leaders (PFLs), Unit
Fitness Program Managers (UFPMs), and Master Fitness Leaders (MFLs) to generate
exemption-aware training directives and track a roster's fitness-program
administrative status.

Grounded in **AFMAN36-2905 (24 March 2026)** and the **Warfighter's Fitness
Playbook 2.0 (February 2026)** — component scoring, PFRA Hold / Adaptive Fitness
Program logic, Exercise Modality vs. Component Exemption status, and exercise
prescriptions all trace back to those two documents rather than being invented.
Cardio/HIIT programming additionally draws on a unit-provided sprint pace
worksheet, the Gains Lab "Year of the Engine" rowing program, and Couch to 5K.
Pregnancy/postpartum programming is condensed from the official DAF Pregnancy &
Postpartum Performance Training Guide (P3T Program, June 2025).

Current version: **v1.1**. Versioning and release notes are tracked via GitHub
tags/releases (`v1.0`, `v1.1`, `v1.2`... — big changes warrant `v2.0`), not in
this file.

## Live site

Once GitHub Pages is enabled for this repo (Settings → Pages → Deploy from branch →
`main` / root), it will be available at:

`https://<your-github-username>.github.io/<repo-name>/`

## What it does

The tool has five tabs: **Administrative**, **Directive Builder**, **Run
Builder**, **Acronym Glossary**, and **Document Upload (Demo)**.

### Directive Builder
Enter a member profile — gender, age, height/weight, PFRA score band, objective,
per-component exemption status (Cardiorespiratory / Upper Extremity / Core, each:
not restricted / Exercise Modality Exemption / Component Exemption), Lower
Extremity restriction (None / Partial / Full — not an official PFRA component,
so it affects programming only, never PFRA Hold or the scoring matrix), pregnancy
(with a selectable trimester/postpartum stage), PFRA Failure/FRP status, WHtR
tracking, and available equipment — and generate a phased training directive.

- **303-exercise library**, filtered live by documented restrictions and
  equipment, with automatic fallback so no category ever comes up short.
- **Score-band rep scaling** (<75 / 75-90 / 90+) per the Playbook's progression,
  also driving the weekly Long Slow Run's distance target (with a Couch to 5K
  path for the lowest tier).
- **HIIT Run Day** — enter a 2.0-mile PFRA time and the tool computes paces for
  an 8-workout progression, scaled to fit the block length, with a mid-block
  2.0-mile reassessment option to re-anchor the second half.
- **Gains Lab alternate HIIT** — rowing-based intervals (with bike/run/ski
  substitution notes) for anyone with a cardio modality or component exemption.
- **HAMR** — its own callout, separate from HIIT, recommending at least 2
  practice sessions per month.
- **⟳ Swap** — substitute any single exercise for another from the same filtered
  pool without regenerating the whole directive.
- **PFRA Hold / Adaptive Fitness Program banner**, Reconditioning Period due-date
  calculation, and a full Component Status Matrix (EXEMPT / MODALITY / TESTED).
- **PFRA Failure / FRP enrollment** — a standalone flag, independent of any
  medical exemption, that never triggers PFRA Hold on its own.
- **WHtR / dietary tracking** — waist measurement with a monthly-due reminder,
  skipped for pregnancy, triggering a dietary-referral section at WHtR ≥ 0.55.
- **Pregnancy & Postpartum Programming** — select a trimester or postpartum
  stage for real, stage-specific exercises and safety guidance, plus the
  Return-to-Run screen where relevant.
- **Objective/status and gender/pregnancy consistency checks** — flags
  contradictions (e.g. "Preparing for Reassessment" on a member who's on PFRA
  Hold) rather than silently generating around them.
- **RPE effort reference** included on every directive, since loads are
  effort-based rather than fixed weights.
- **Collapsible phase headers**, open by default, forced visible when printing.
- **Print / Save as PDF**, with interactive controls hidden automatically.
- **Roster Preview (Demo)** — randomized synthetic members (with simulated
  progress history) or your exact current form profile; remove any member;
  save/load a roster to a file. Optional Name fields are demo labels only.

### Administrative
Reads live from whatever's currently in the roster.

- **Roster tracker** — status, next PFRA due date, and a color-coded AMRO Board
  referral flag, correctly excluding modality-only exemptions and pregnancy.
- **PFL roster** — add/remove PFLs (rank + name, full USAF rank structure
  including Warrant Officer tiers), assign a PFL to any member, and filter the
  tracker to just one PFL's assigned members.
- **Per-member progress log** — dated entries (date, optional waist remeasure,
  free-text note) per member, viewable and addable from the tracker.
- **Per-member action checklist** — real, checkable checkboxes, auto-built from
  exemption status, each citing the specific AFMAN paragraph.
- **PFRA Scoring Charts** — all 9 official age bands, max-points threshold per
  component (WHtR is not age/sex-dependent, so it gets a single simple table).
- **Environmental & Safety** and **Role Reference** — deliberately limited to
  verified content.
- **CSV export** and **print** of the roster summary.

### Run Builder
A goal-based cardio progression tool, separate from the full directive: enter a
current result and a goal (2.0-mile run or 20m HAMR), pick a block length, and
get a plan that interpolates toward the goal across the block. Reuses the exact
same verified pace-calculation engine as the Directive Builder's HIIT Run Day,
so the two can never give conflicting pacing advice. HAMR progression is this
tool's own general construction, not sourced from an official HAMR-specific
program, and is labeled as such.

### Acronym Glossary
47 terms used throughout the tool's own output, alphabetized, each tagged with
its source.

### Document Upload (Demo)
A visual-only shell for a planned future feature — drag-and-drop a file, select
a document type (dietitian program / medical waiver). **Not functional**:
nothing is read, parsed, or stored; a dropped file only triggers a filename
acknowledgment. Real document processing would need actual document-
understanding infrastructure, which is out of scope for this static, no-backend
tool until it moves to DAF-approved hosting.

## What this is / isn't

- **Is:** a training-programming and light administrative-tracking aid. Runs
  entirely client-side — no data is stored, transmitted, or logged anywhere
  automatically, including the roster and PFL/progress data (in-memory for the
  current tab only, unless you deliberately export it to a file).
- **Isn't:** an official myFitness tool. It does not calculate PFRA scores, and
  does not replace guidance from a medical provider, HAWC, UFPM, or a properly
  constituted AMRO Board. The exemption/component logic is this tool's own
  interpretation and should be verified by someone with current UFPM-level
  knowledge before relying on it for a real member.

## Usage

Open `index.html` in any browser — no build step, no dependencies, no server
required.

## Privacy note

Do not enter real names or other identifying information anywhere in this tool.
Name fields, if used, are for demo labeling only. Nothing is persisted
automatically — closing the tab clears everything, including any roster, PFL
list, or progress logs built up during that session, unless you deliberately
export the roster to a file first.

## Status

This is a personal prototype, not an approved or officially hosted DAF tool.
Before any real-member use: a Privacy Impact Assessment, a UFPM/subject-matter
review of the exemption logic, and hosting on DAF-approved infrastructure (not
personal GitHub Pages) would all be required. The Run Builder tab and Document
Upload tab are explicitly previews/demos, not yet reviewed.
