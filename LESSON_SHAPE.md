---
course: Statistical Analysis \& Algebraic Reasoning
prefix: saar
meeting_length: 60
reference_lesson: unit01/lesson02
components: [cover, warmup, notes, homework, slides]
keyed: [warmup, notes, homework]
one_page: [warmup]
doc_titles:
  warmup: Warm-Up
  notes: Guided Notes \& Practice
  homework: Homework
  activity: Group Activity
  experience: Experience \& Formalize
  exit_ticket: Exit Ticket
note_labels:
  warmup: Warm-Up
  notes: Guided Notes \& Practice
  homework: Homework
skeletons: templates/lesson
unit_tests: true
structure_source: standards
spec_dir: spec
course_index: spec/course_planning.md
check_target: true
point_size: 12
---

# Lesson Shape — Statistical Analysis & Algebraic Reasoning

This is the course profile the shared `lesson-planning` skill (`~/.claude/skills/lesson-planning/`)
reads before authoring anything. The skill carries the mechanism — build, LaTeX rules, workflow,
scripts; **this file carries the policy** — everything true of this course that is not
necessarily true of the others. Keep it current: when a convention changes, change it here first.
The frontmatter is machine-read by the scaffolder; the sections below are read by the skill at
Step 0. The skeletons, the per-component spec (`components.md`), and the standards-to-lesson
workflow (`course-workflow.md`) live in `templates/lesson/`.

## 1. The lesson shape

**This is a modeling- and applications-first secondary course** pairing statistical work with
algebraic reasoning, for a mid-track audience that has finished Algebra 1. Every component runs
the loop **compute → interpret → justify** ("what does this number mean here, and how do you
know?"): start from a context, compute, then interpret and justify — and cite the standard codes
the lesson covers. Scaffold heavily: a context first, small numbers, one new idea at a time, worked
examples, vocabulary support. Technology is assumed but pre-digested — calculator, Desmos, or
spreadsheet output is shown as a **pre-made figure to read**, and keystrokes belong in the Guided
Practice (teacher driving) or the homework.

**Every new lesson follows the PILOT shape (2026-09-06), modeled on AP Statistics lesson 1.4
minus its AP Practice page: a traditional gradual release — I do → we do → you do.** The teacher
delivers the vocabulary and the core idea directly in the guided notes, **row by row in one
Main Ideas / Notes table**; a **Guided Practice** problem is worked together with students holding the pen; a
whole-class debrief is a **spoken cold check**; and the homework is **assigned at the close and
done outside class** — the homework *is* the individual practice. There is no practice set at the
end of the notes.

| Phase | Minutes | Component |
| --- | --- | --- |
| Warm-Up | 5 | `warmup` |
| Guided Notes & Practice — I do / we do row by row (~25) + Guided Practice together (~20) | 45 | `notes` |
| Debrief — whole class, spoken: the cold check | 5 | — (in the plan and the deck only) |
| Close & Assign — launch the homework, preview | 5 | `homework` |

**The phases total 60 minutes — `\MeetingLength` (user decision 2026-09-06).** Earlier tables
(5/20/18/7/5, then 5/30/10/7/3, then the pilot's first draft 5/34/8/8) summed to 55 against a
60-minute macro; the user resolved it by allocating the whole period: **5 / 35 / 10 / 10**, with
the I do about 20 of the 35 and the Guided Practice about 15.

**From Unit 2 on the table is 5 / 45 / 5 / 5 (user decision 2026-09-29)** — the pace had to
rise, so the period trades the in-class homework start and half the debrief for ten more minutes
of instruction and practice: the I do about 25 of the 45, the Guided Practice about 20; the
debrief is the cold check and one board item; Close & Assign launches the homework (it is **not**
started in class) and previews. Unit 1 stays at 5 / 35 / 10 / 10 — it is taught and verified;
do not repace it. Author the table exactly so; if a phase does not fit, cut content — do not let
the table lie, and do not edit `shared/`.

**The packet budget — 10 printed pages from Lesson 2.3 on (user decision 2026-10-16),** the
length of the AP Statistics compact packets. The pagination pass starts every component on a
right-hand page, so an odd-length component costs a blank verso: cover 1 + verso, warm-up 1 +
verso, **notes 4**, homework 2 = 10. A 5-page notes component pads to 6 and makes a 12-page
packet (2.1–2.3 as first authored), so **4 pages is a hard ceiling, not a target range**. Fit it
by cutting, in this order: a redundant problem pair (a grid sub-row) in each instruction row, a
fifth vocabulary term the notes' printed sentences already define, then a merged problem —
never a standards-bearing row, the trap, the crux, or the Guided Practice's four problems, and
never by shrinking `\termrowheight`, a `\pcell`'s answer room, or the font. Lessons 2.1 and 2.2
are taught and stay at 12 pages; do not repace them.

**`notes` — *Guided Notes \& Practice* — is the in-class centrepiece (2026-09-12 shape, ported
from AP Statistics).** `\pageheader{…}` → `vocabbox` (4 fixed-height `\vterm` rows from Lesson 2.3, 4–5 before, filled *as each term is
named*) → `hookbox` (the claim, a circle-one vote, two lines of reason — **left unresolved**) → **one two-column *Main Ideas / Questions* | *Notes* table**
(`guidednotes` in `saar-boxes.sty`), **4 pages at 12pt from Lesson 2.3 on** (2.1–2.2 ran 4–5, Unit 1 3–4) — see *The packet budget* below. **There is no `objectivebox`** — the
cover carries the targets. Each **row** is one idea on the one worked context: a short label on
the left (`\mainidea[lead]{Label}`); on the right one or two **complete printed sentences** (the
definition or the general form, read — never a sentence with words punched out), **one large
pre-drawn display** (a graph, a table, the two things students conflate side by side) the
student reads or annotates with `\labelbox`, then a bold prompt and a **two-across grid of a few
numbered problems** (`probgrid` + `\pcell`, **2–3 cm of work room each**, algebra in `work`
blocks); a procedure uses `\stepnum{n}`, the sentence to land an *In your own words*
`\writespace`. Four instruction rows (three or four in Unit 1; 2.1–2.2 ran five) — the last carries the **target misconception as
problems**, the case where the two answers *disagree* — then the **Guided Practice row** (`\mainidea[Guided practice]{Title}`, a second context, four problems worked together with students holding the pen). **The notes end there.** **Density rules:** a `\blank{}` only where a single word or number *is* the answer (a table to fill, a display to name), never mid-sentence, a handful per lesson; 14–16 problems from Lesson 2.3 on (2.1–2.2 ran 16–24, Unit 1 12–19), two per grid sub-row, two across, never three; every row a picture; the plan names, by problem number, which problems the teacher works, which is the trap, which is the crux. A `\wordbank` strip only above a fill table. **Sequence the rows so the crux is earned:** the hook plants it and takes a vote, the first rows build the vocabulary against the warm-up's numbers, the last instruction row re-takes the vote and settles it with a correct computation, and the Guided Practice tests it again in a fresh context.
Lessons authored before 2026-09-12 use the boxed notes (`notesbox` sections + `practicebox`);
convert them by the recipe in `templates/lesson/components.md` when you touch them.

**The components:**

- **`cover`** — full-bleed cerulean banner **sized to the title block** (`\coverbanner{Unit N}{Lesson
  N.M \quad Title}`, a measured banner defined in the cover's own preamble because `saar-article`
  carries none — the fixed 0.9in band overflowed at 12pt), `\namedateperiod` (the one place it appears),
  `learningtargetbox` of "I can…" targets **naming the formal vocabulary outright**, a `tocbox`
  packet table of **three rows** (Warm-Up · Guided Notes & Practice · Homework) that is a
  **contents list only** (no Score column, no Total row, 2026-10-28), and a `remindbox` *Keep in Mind* carrying the lesson's **content
  takeaway** — the rule, the test to apply, the trap to avoid, in the formal vocabulary — never
  the lesson's process. Standard codes stay off the cover.
- **`warmup`** — 3 spiral items on *prerequisite* skills, **exactly one page** blank and key, at
  12pt with `\workrowsep` 50pt and item spacing 22pt (12pt replaces 1.1's `\large`-at-10pt trick). Each item
  is a **tool the notes pick up again**; the plan's Warm-Up box says what each item *seeds* and
  which notes section reuses it. Often the same numbers the notes open with.
- **`notes`** — as above. The table, its Guided Practice row last, nothing after it.
- **`homework`** — authored for **every** lesson, **two pages maximum** at 12pt (user decision 2026-09-06), and it is **the individual
  practice**: opens with a `remindbox` ("This is your graded homework…", identical in blank and
  key), then a context `scenariobox`, then ~6 items in a `notesbox` — the core procedure, a
  **deliberate contrast pair** (the pair that surfaces the target misconception), the crux head-on,
  an interpret-in-context item, a justification item, and **one spiral item** reaching back — split
  into `notesbox{…, continued}` boxes so no item breaks across a page, and closed by a `spiralbox`
  previewing the next lesson. Every answer is phrased in its context. From Unit 2 it is assigned
  at Close & Assign and done outside class (Unit 1 started it in the last ten minutes).
- **`slides`** — the required Beamer deck, ~14 frames: title → learning targets (with a *How
  today works* block) → warm-up → **hook, dark frame, left unresolved** → **I-do divider** → two
  or three frames per notes section (the crux frame flagged `\sectionlabel[redacc]{}`) → **Guided
  Practice, a live surface left un-answered** → debrief with the cold check → **You do: the
  homework** (Unit 2 on: assigned, not started — *You do: start the homework* in Unit 1) (context, item themes, the rule, the form — packet pages, a named Desmos activity, or named DeltaMath topics + the packet items turned in,
  due date, points) → close, dark frame.

**There is no spoiler rule.** The vocabulary is taught, not discovered: the cover, the warm-up,
the notes' `vocabbox`, and every slide may name the formal terms outright. Say the word, define
it, then use it.

**What this course does not have — do not re-add any of it:**

- **No group activity, no group work at all.** No groups, no tiers, no `activity/` component.
  Differentiation is in how the teacher circulates, not on the page.
- **No exit ticket.** The formative read is taken circulating during Guided Practice (and, in
  Unit 1, again during the supervised homework start) — and the plan says what to do with each of
  three piles of what the teacher sees. The debrief's whole-class cold check replaces the exit ticket.
- **No independent practice set in the notes, no closing `practicebox` of solo items, no `extensionbox` anywhere (retired course-wide, user decision 2026-09-06 — the environment still exists in `saar-boxes.sty`; never author one), no `reflectionbox`, no `objectivebox` in the notes.** The debrief is spoken; the individual
  practice is the homework. (The 2026-08-31 notes-only shape had a 10-minute solo practice box
  after a We Do section; the pilot retired it.)
- **The debrief is not a component** and gets no directory and no cover row.
- **No `\answerspace`.** It died with EFFL; answer space is `\writeline` / `\writelines{n}` /
  `\blank{}` (section 4). (Student components are 12pt since 2026-09-06 — section 4.)
- **No per-section I-do/we-do/you-do mini-cycles, no 4–6 short sections.** Two sections, each in
  two moves.

**History.** An "experience first, formalize later" (EFFL) trial ran 2026-08-29 → 2026-08-31 with a
single 12pt `experience/` component; students rejected it. Gradual release was restored 2026-08-31
with a separate 18-minute **group activity**, dropped the same day for a **notes-only** shape —
4–6 modeled sections, a We Do section, a 10-minute solo `practicebox`, a 7-minute debrief
(5/30/10/7/3) — in which lesson 1.1 was converted. On **2026-09-06 lesson 1.2 was regenerated as
the PILOT** on the AP Statistics 1.4 model (two long sections, Guided Practice, spoken debrief,
homework started in class; 5/35/10/10), and it is the shape every future lesson follows.

**`unit01/lesson02` is the reference implementation** (the pilot, 2026-09-06). Mirror its
preamble, box usage, pacing, and tone; the live lesson overrides every document, this one
included. **Lesson 1.1 is in the previous notes-only shape and is no longer the model** — its
warm-up sizing and its homework-format fixes still stand (section 4). **Lesson 1.0 is not a
model** — it still carries `activity/`. A lesson is current only when it has `notes/` with exactly
two numbered sections and a Guided Practice, **none of** `activity/`, `experience/`, or
`exit_ticket/`, and a plan whose *Lesson at a Glance* reads 5 / 35 / 10 / 10 (Unit 1) or 5 / 45 / 5 / 5 (Unit 2 on).

## 2. Grading and homework policy

- **The cover is a contents list** (2026-10-28, as in every course): no Score column, no Total
  row, nothing prints `NA`. The homework row says how it is scored in its description.
- **Homework is scored 1 to 5** (2026-10-28): 5 × earned / possible, rounded half up, never below 1
  for work turned in. A graded homework (one that loads `grading`) says **"scored 1 to 5"** on its
  cover row, its `remindbox`, the plan's Homework box, and the deck's *You do* frame; the points
  below are what the grader adds up.
- **Homework is authored for every lesson, it is scored, and it is the individual practice —
  assigned at Close & Assign and done outside class from Unit 2 (Unit 1 started it in class in
  the last ten minutes).** ~6 items
  in new contexts, each ending in an interpretation or a justification; the pilot scores 2 points
  per item (12 for six). Algebra 2 dropped homework entirely and AP
  Statistics keeps a separate unscored in-class practice set — **copy neither.** Scoring guidance
  goes in the plan's `\begin{teachernote}[Homework]`, never in the key.
- **The assignment's form is a per-lesson teacher decision, made at Close & Assign: packet,
  Desmos, or DeltaMath + justifications.** The packet pages are authored every time and are the
  default.
  - **Desmos** — Desmos Classroom's coverage of this course's standards is uneven (stronger on
    function modeling and regression, thinner on inference and study design), so it is checked
    lesson by lesson and never assumed. When a Desmos activity carries the lesson's skills, it
    replaces the assignment and students keep the packet pages as a worked reference.
  - **DeltaMath + justifications** (user decision 2026-10-01; reverses the 2026-08-31 "no
    DeltaMath" rule) — a DeltaMath assignment carries the homework's **computational** items,
    and students **turn in the packet's interpretation and justification items** (the crux item
    always among them), keeping the computational pages as a worked reference. DeltaMath grades
    computation, not written reasons, so it never replaces the justify items. Scoring stays 12:
    the turned-in items at 2 points each, the DeltaMath score scaled to the rest. Name the
    DeltaMath topics and the turned-in item numbers — **DeltaMath's exact topic names** from the
    teacher catalog, searchable by name in the assignment builder (catalog read 2026-10-14; the
    Unit 2 plans are the worked examples). **The catalog has gaps, and an item whose skill has no
    topic is turned in, not dropped:** there is no *sample* standard deviation (its only
    standard-deviation topics, *Find Population Standard Deviation* and *Analyze Datasets*,
    divide by n — never assign them in a course that teaches s), no 1.5 × IQR fence, and no
    cumulative relative frequency graph. More turned-in items shrink the DeltaMath share, never
    the 12.
  - **DeltaMath only** (user decision 2026-11-11; **Unit 3** — 3.1–3.5) — the whole assignment
    is a DeltaMath set and **nothing is on paper**: the lesson has **no `homework/` or
    `homework_key/` directory and no `rubrics/`**, so the packet is cover + warm-up + notes,
    **8 printed pages** (cover 1 + verso, warm-up 1 + verso, notes 4). The DeltaMath assignment is
    titled **`Lesson N.M: Lesson Title`**, made for the course's class in the **SAAR** folder,
    created *Hidden* and posted by the teacher with its due date. Scored 1 to 5 from the DeltaMath
    percent (5 × percent, rounded half up, never below 1 for an assignment completed), still due
    at the start of the first class after two study halls. The written crux check that the
    turned-in items carried moves to the spoken cold check and the next lesson's warm-up debrief —
    the plan says so. In this form, and only in it, the **cover's row 3 changes**: it reads
    *Homework (DeltaMath)*, names the assignment and its topics, and says how it is scored and
    due; the plan's Homework box and teacher note and the deck's *You do* frame name the
    assignment and its exact topics.
  For packet, Desmos, and DeltaMath + justifications, nothing about the student pages changes
  with the choice: the plan's Homework box and teacher note and the deck's closing frame say
  which form the assignment takes; the cover row and the homework's `remindbox` never change.
- **Homework is due at the start of the first class after two study halls** — never "due next
  class" (user decision 2026-09-06, the same convention as the AP Statistics course). Write it that
  way on the homework's `remindbox`, the cover row, the plan's Homework box and teacher note, and
  the deck's *You do* frame.
- The Guided Practice has no cover row of its own — it is inside the Guided
  Notes & Practice row, because it has no separate handout.

### Graded components

Scanned grading runs on `math-shared/grading.sty` (the submodule at the project root; see
`math-shared/README.md`). These components carry `\gradedblank` answer boxes, and nothing else
does:

- **Every homework** (`lessonYY/homework`). When the plan assigns **DeltaMath + justifications**,
  only the turned-in items are boxed; the items DeltaMath carries stay as a worked reference with
  their ordinary `\blank`s and answer lines (Unit 2's homeworks are the worked examples).
  A homework whose whole assignment is a DeltaMath set gets no boxes.
- **Every quiz and test**: `unitNN/quizNN/sample_quiz` and `actual_quiz`, and
  `unitNN/tests/practice_test` and `actual_test` (keys in `quizNN/*_key` and `test_keys/`).
- **Not** warm-ups, notes, experience pages, covers, slides, study packets and guides, or the
  review and catch-up packets. Units 3–8's homeworks and tests are unauthored scaffolds: box
  them when they are written.

Load the package after `saar-boxes`, identically in the blank and the key (`saar-key` switches
the key's boxes to print their answers):

```latex
\usepackage{grading}
\gradingassignment{saar-u01-l02-hw}
\gradingcourse{stats_analysis_algebraic_reasoning}
```

**Assignment ids:** `saar-u<NN>-l<NN>-hw` for a homework; `saar-u<NN>-<name>` for a unit
assessment, keeping its own name — `saar-u01-practice-test`, `saar-u01-actual-test`,
`saar-u01-sample-quiz1`, `saar-u01-actual-quiz1`. Every id is unique across the course.

**Boxes**, written identically in the blank and the key. math-shared draws every choice box
square (as tall as it is wide) and every rubric box at least 2in tall; short boxes are drawn as
written:

- a `\blank{W}` becomes `\blankbox{\gradedblank[...]{W}{H}}` (H 13.5pt in 12pt running text,
  10pt in a 10pt test's `\small` lines, a little more in stretched table rows);
- a multiple-choice item gets a right-aligned `Letter:~\gradedblank[type=choice, ...]{0.45in}{H}`
  on its option (A) line (quizzes and Unit 2 tests already had an `Answer:` slot, relabelled
  `Letter:`), and a matching term gets its choice box in front of it. A choice box is never
  `\smash`ed or wrapped in `\blankbox`: it is square, so its line must take its full height;
- a computed answer with no slot of its own gets a box at the end of its prompt's last line, or,
  when that line is full, hung into the right of the work area (`\llap{\raisebox{...}[0pt][0pt]{...}}`);
- a worked answer in a single blank is split: a shorter underline keeps the work (the key prints
  the working there) and the box holds only the final value;
- every written response (`type=rubric`) gets its own full-width box under its prompt:
  `\gradedresponse{\gradedblank[...]{\linewidth}{2in}}`, or `\gradedresponse[label]{...}` with
  a label line above it. Never hang a rubric box from ruled lines, smash it into a sentence, or
  put it in a table cell; two parts never share one box. In a document that loads `grading`,
  `saar-boxes.sty` keeps a prompt, its work block and its box on one page (see
  `\saar@gradedpaging`); check the breaks between the parts of an item by eye.

**Points:** homework 2 per item (12 for six; a DeltaMath + packet homework scores only its
turned-in items), which the grading report turns into the 1-to-5 score the page states; each test
or quiz part its printed total.
Rubric items are `type=rubric` with a YAML file named `<assignment>-<id>.yaml` in the lesson's
`rubrics/` folder, or for a quiz or test in the unit's `rubrics/` folder
(`rubric=../rubrics/...`). Quiz and test keys are still generated by
`templates/lesson/mkkey.py`: the boxes pass through it unchanged, and `answers.json` keeps only
the answers of slots that are not boxed.

**Checks:** `make -C unitNN/lessonYY manifest COMP=homework` (or
`make -C unitNN manifest COMP=tests/practice_test`) builds the blank and key, writes
`manifest.json`, and fails if the two disagree on any item.

**Names and printing.** A graded page carries only the tracking id (QR codes, and the strip
"ID: <id>"), never a student name: scans go to an outside API. For a lesson packet the name is
printed on the Name line of the lesson cover, which `make -C unitNN/lessonYY roster-packets
ROSTER=… [SECTION=…]` preprints; there is no separate name sheet (2026-10-28). Every graded
component in the packet is her personalized copy and starts on a fresh sheet, so she tears the
graded sheets out and turns them in without her name; the output is
`target/compiled/unitNN/lessonYY_roster.pdf`. A lesson with **no graded component** in its packet
(a DeltaMath-only homework, Unit 3) still gets roster packets (2026-11-11): each copy is the plain
student packet behind her named cover, and no manifest is built. For a quiz or test, `make -C unitNN roster-packets
COMP=tests/actual_test` (or `COMP=quiz01/actual_quiz`) puts math-shared's tear-off name sheet and
its blank back in front of her copy. Both build each graded component's manifest first, and fail
if any roster name reaches a graded page. From the root: `make roster-packets
LESSON=unitNN/lessonYY ROSTER=…`, `COMP=unitNN/tests/<name>`, and `make manifest
COMP=unitNN/lessonYY/homework`. See `README.md`.

## 3. Where structure comes from

**Structure** comes from **`spec/statistical_analysis_algebraic_reasoning.md`** — the design
notes and the **confirmed course map** (approved 2026-08-05): 8 units, 58 content lessons plus one
**Lesson 0** per unit (a unit-launch lesson — hook context, vocabulary preview, prerequisite
review — that sits outside the eight-content-lesson cap), **66 lesson directories** in all;
semester split after Unit 4 (S1 *data and chance*, S2 *models and decisions*); projects with real
data in Units 1, 5, 6, and 8 (lessons 1.8, 5.7, 6.8, 8.6). Units are standard clusters; lessons
are groups of a standard's lettered Knowledge & Skills. **Consolidations since the map (user
decisions): Unit 2 to four lessons, no launch (2026-09-29); Unit 3 to five lessons, no launch, at
the 10-page packet budget (2026-11-09).** **AFDA.AF.3 (linear programming) is
excluded; there is no trigonometry.** `spec/unit_lesson_breakdown.md` is the per-lesson index and
status table (it still describes the EFFL component set — two redesigns stale; fix it on the next
run that touches it).

**Content** comes from the **standards documents in `spec/`**: the approved 2023 SOL PDFs
(**PS.\*** primary; **AFDA.\*** for function families, the data cycle, probability, the normal
distribution; **A2.\*** cited only where the course exceeds AFDA) give the standard text and its
**lettered Knowledge & Skills** — the codes a lesson cites; the **"Understanding the Standards"**
PDFs give the scope limits, notation, and what is out of bounds — **read the matching pages before
authoring anything.** The standard says *what*; this says *how far*. Do not invent scope the
standard does not carry.

**One lesson per Knowledge-and-Skills cluster**, not per lettered bullet — group the letters into
coherent 60-minute chunks in listed order; lesson id `<unit>.<n>`. **Present the proposed lesson
map for the unit and confirm it with the user before authoring** — bullets merge and split
depending on the class. The content-mapping table (which standard element feeds which lesson
element), the technology rule, and the pre-drawn-axes rule are in
`templates/lesson/course-workflow.md`; the skill's `references/standards-workflow.md` is the
generic path this course follows.

**Every lesson cites its standard codes** — in the plan's Primary Objective box, its Priority
Ideas & Skills box, and its Connections line. That is the accountability spine of a
standards-driven course.

**The planning log — `spec/course_planning.md` — bookends every run.** Read it at Step 0 (after
this file): it records the current build state, which lessons are in which shape, the confirmed
lesson maps, the open questions for the user, and the gotchas found so far. **Update it at the end
of every run, even a partial one**, so the next invocation — often a fresh worktree after the
sync — picks up exactly where this one left off: **Last updated** (today's absolute date plus a
one-line summary of the run), **Current state** (per-unit/per-lesson build status kept in sync
with what is on disk; which components are authored vs skeleton vs built; confirmed maps), and
**Next steps** (the concrete next actions and any decisions pending from the user). Keep it terse
and current — overwrite stale entries rather than appending a changelog. Also keep the status
column of `spec/unit_lesson_breakdown.md` in sync when a lesson lands.

## 4. Style notes

- **Prefix `saar`** — `shared/saar-{colors,article,boxes,key,beamer}.sty`, ported from
  Algebra/Trig/Data Analysis on 2026-08-05 (which took them from Linear Algebra, and before that
  Algebra 2). Any style file copied in from another course must have its
  `\ProvidesPackage`/`\RequirePackage` names changed to `saar-*` and its colors to this palette
  before use.
- **Course macros live in the style package.** `saar-article.sty` defines `\CourseName`
  (*Statistical Analysis \& Algebraic Reasoning* — covers and title slides), `\CourseHeaderName`
  (*Stat Analysis \& Algebraic Reasoning* — the short form `\pageheader` prints so the banner and
  the lesson id fit on one line), and `\MeetingLength` (*60 minutes* — see the flag in section 1).
  A lesson plan defines only `\UnitNumberName` and `\LessonNumberName`, and loads `graphicx`
  itself (`-article` does not). **There is deliberately no `\SchoolYear` macro — no year on any
  document.** These materials are reused year over year; the plan's title block is `\CourseName`
  alone. Do not reintroduce one.
- **Word banks.** Every fill-in cluster — each notes section, the Guided Practice, the warm-up's fill-in item, the homework's practice box — opens with `\wordbank{a \;\textbullet\; b \;\textbullet\; …}`, a gold strip defined in the document's preamble (copy the block from lesson 1.2; the key inherits it). List every word or number the cluster's blanks take, in the order of first use where natural; numbers a student computes from the text belong in the bank too.
- **Every student-facing lesson component is 12pt** (user decision 2026-09-06, matching the AP Statistics model): cover, warm-up, notes, homework, and their keys are
  `\documentclass[12pt]{article}` + `saar-article` + `saar-boxes` (cover also `ltablex` +
  `\keepXColumns`), with `\small` inside the cover's boxes and the notes' boxes as the stats
  model does, and the homework's practice boxes at full size. That is the frontmatter's
  `point_size: 12`. **The lesson plan stays 10pt and the deck 11pt** — they are not student
  work. The unit tests were authored at 10pt and have not been resized (not part of the pilot).
  At 12pt the notes run **4 pages** (never 5 — see *The packet budget*) and the homework **2** (two boxes, items 1–2 / 3–6, no item breaking across a
  page; cut an item or a part before letting it reach a third page); `\boxguard` counts are baselines, so the same numbers reserve more at 12pt (12 before
  the first `notesbox` after the vocab box; 30 before a box opening with an unbreakable
  TikZ/pgfplots figure or `tabularx`).
- **Palette — cerulean with gold accents** (`cerulean` #0B6FA4 is the dominant color, the third
  blue across the stats-family courses, separated by hue so it survives a photocopy; the deck
  overrides it to a brighter #1785BF). Defined: `cerulean ceruleanlight frost frostmid charcoal
  slate linegray graybg goldacc goldbg hookbg greenacc greenbg redacc redbg plumacc plumbg keyred`
  plus the lesson-plan background aliases `frostbox goldbox greenbox redbox plumbox`. **Undefined
  here — translate any material pasted in from another course:** `royal`, `royallight`, `mist`,
  `mistmid`, `bluebox`, `\royalheader` (renamed tree-wide 2026-08-05, no deprecated aliases —
  a stale name fails loudly), `burgundy`, `navy`, `navylight`, `sky`, `skymid`, and Algebra 2's
  whole `forest` family. Mapping when porting: `royal`/`navy`/`forest` → `cerulean`,
  `mist`/`sky`/`forestbg` → `frost`, `mistmid`/`skymid` → `frostmid`. `keyred` is the answer color;
  `practicebox` is deliberately plum, not blue; `graybg` is the teachernote background.
- **This course HAS `fixedskillbox`** (AP Statistics does not): `\begin{fixedskillbox}[Title]{color}`
  never splits — use it where a lesson-plan `tabularx` must stay intact on one page (*Lesson at a
  Glance*, *Activate Prior Knowledge & Spiral Review*); use breakable `skillbox[Title]{color}` +
  `\boxguard` everywhere else. Lesson-plan boxes take the background as the **last** argument
  (`goldbox`, `greenbox`, `redbox`, or a palette color such as `frost`); the frame is cerulean by
  default.
- **Box catalog** (`saar-boxes.sty`): `objectivebox` ("Primary Objective"), `learningtargetbox`
  ("Learning Targets — I Can…", cover), `vocabbox` ("Vocabulary & Key Concepts"), `hookbox`
  ("Hook"), `notesbox{Title}`, `practicebox` (**no argument** — title fixed as "Guided Practice";
  a titled box is `notesbox{Title}`), `spiralbox` ("Connections & Big Ideas"),
  `scenariobox[Title]{color}`, `headlinebox{color}` (callout strip; the tests' `\parthead` wraps
  it), `blurbbox[Title]{color}`, `reflectionbox` ("Reflection" — exists, but the current shape has
  no use for it), `extensionbox` ("Extension — optional" — **retired**, never author one), `tocbox` ("What's in This Packet",
  cover), `remindbox` ("Keep in Mind", cover), `teachernote[Title]` (plan only), and `work` (**no
  argument**; body is an amsmath `aligned` — one statement per line, `&` immediately before the
  relation; `\workrowsep` adds leading and moves blank and key together). `\tierbox` and
  `\componenttable` do not exist here.
- **Key macros (`saar-key.sty`): `\ans{}`, `\ansline{}`, and `\vocabans{Term}{definition}`.**
  **`\termans` is undefined in this course** — the shared skill's `\termblank` ↔ `\termans` pair is
  **a fixed-height row pair defined in the notes' own preamble — `\vterm{Term}` ↔
  `\vtermans{Term}{def}`** (user decision 2026-09-06: the vocab box follows the stats course — a
  2.3cm row carrying the term label and open writing space — **no inline blank and no rule line** (user correction 2026-09-06) — the key filling exactly
  the same height, definitions two lines at most). `saar-article` does not carry the pair, so
  every notes file copies the block from `unit01/lesson02/notes/main.tex` (worth promoting into
  `shared/` on a run allowed to touch it). `\termblank` / `\vocabans` remain in the package but
  add a rule line and drift in height — do not use them in a new lesson. `\termblanklong{Term}` (term + two write-lines) still exists, but it runs
  three lines against the key's one or two and floats the first section a page early in the key —
  if you use it, guard the first `notesbox` with `\boxguard[40]` in both files and re-verify. **vocabpar is
  automatic**: `\termblank`, `\termblanklong`, and `\vocabans` each open with their own `\par`, so
  write the vocab intro sentence plainly and **do not add `\par\vspace{2pt}`** — it double-spaces
  the box. Treat the term macros as frozen.
- **`\writelines{n}` occupies n+1 line slots here** (it still ends in `\\`; the upstream fix the
  shared conventions describe was never ported), so raising one is not free — re-measure the
  blank. **A `\writeline` / `\writelines{n}` / `\ansline` opening on its own source line still
  continues the paragraph**, rendering the first rule as a stub at the end of the prompt: author
  it as **`\par\writeline`**, and in a key put the `\par` on only the *first* `\ansline` of a
  consecutive run, or the key grows taller than its blank.
- **`\answerspace` is gone.** It was EFFL's macro (12pt, open white space instead of rules) and
  survives only in `templates/lesson/experience*.tex` and the untouched `experience/` skeletons of
  units 2–8. Leave it alone there; never introduce it into a new component.
- **Page-for-page alignment beyond the gate.** A key that is shorter than its blank anywhere
  (a vocab box, a wide blank replaced by a short answer) floats the next box a page early in the
  key only, with the totals sometimes unchanged. **Generate every key from its blank** with
  `templates/lesson/mkkey.py` (a JSON spec of answers in order; it swaps `-boxes` for `-key`,
  fills every `\blank{}`, `\par\writelines{n}`, and `\termblank{}` in sequence, and refuses to run
  if the counts disagree), size blanks to their answers, and **verify by comparing per-page
  headings**, not page counts. `\boxguard` is inert inside a breakable
  `tcolorbox` — to force a split inside one, mirror tcolorbox's `\tcbbreak` in blank and key.
  Never let a lead-in sentence be orphaned from the table it introduces (`\nopagebreak`). A tall
  table closing the last box strands a page; splitting a long box (e.g. `notesbox{Practice}` /
  `notesbox{Practice, continued}`) is how the homework aligns.
- **Authoring traps found in 1.1's classroom revision:** a list with a wide custom `label=`
  needs `leftmargin=*, labelindent=0pt, align=left, labelsep=0.6em` or the label hangs outside a
  `scenariobox` border; set tables at `\linewidth` (not `0.92\linewidth` inside a `center`) and
  widen answer blanks to the column; use `>{\raggedright\arraybackslash}X` to stop hyphenation in
  a narrow reason column; give practice items spaced lines (`\par\vspace{6pt}`) rather than
  pressing Variable / Type / How-do-you-know together.
- **Beamer:** `\documentclass[aspectratio=169,11pt]{beamer}` + `saar-beamer`, which provides
  `\ceruleanheader{Title}` and `\sectionlabel[color]{LABEL}`. `\CourseName` is **not** defined in
  beamer (`saar-beamer` does not load `saar-article`) — write the course name literally.
  `saar-beamer` does not load `tcolorbox` — use beamer's `\begin{block}{}`; beamer's `itemize` does
  not accept `[leftmargin=…]` — use `\setlength{\itemsep}{…}`.
- `\TallMath{…}` for tall inline math is defined per document (the skeletons include it).
  `\namedateperiod` on the cover and on finals only; `\namepartnerperiod` is unused. A document
  that loads `grading` (homework, quizzes, unit tests and their keys) never carries a name row:
  its pages are scanned, so the name goes on the lesson cover (a lesson packet) or math-shared's
  tear-off name sheet (a quiz or test). `make manifest` fails on one.

- **The Main Ideas / Notes table** — `guidednotes`, `\mainidea`, `\notesprompt`, `probgrid` /
  `probgrid*`, `\pcell`, `\writespace`, `\labelbox`, `\stepnum` — is defined in
  `saar-boxes.sty` (ported from AP Statistics 2026-09-12; the commentary there is the
  reference; labels and step discs are set in `cerulean`). Traps: **inside a table cell `\\` ends
  the row** and spills the rest into the label column — break lines with `\par`; **a row cannot
  break across pages** — give the figure its own sub-row (a bare `\\`, then `& ...`) and put each
  grid row in its own sub-row, reopening as `probgrid*` (no top rule); **`\pcell`'s height is the
  answer space only**, below the statement, and an answer longer than it overflows silently. The
  key differs from the blank only in `-key` for `-boxes`, the vocabulary rows, `\blank`→`\ans`,
  and the answer argument of each `\pcell`, `\writespace`, `\labelbox`.

## 5. Lesson-plan section order

Title block (`\CourseName` + `\UnitNumberName \LessonNumberName` — no year) → **Primary Objective**
(frost/cerulean `tcolorbox`; one or two sentences in student terms — do, interpret, justify — plus
the **Standards** line with the lettered codes, a **Lesson model** line, and any one-line note the
teacher needs before opening the notes) → **Learning Targets & Key Understandings**
(`skillbox{goldbox}`, a two-column `tabularx`: the "I can" targets in student language with their
codes · *Key understandings*, the why, with the **target misconception named** and any second
one) → **Vocabulary, Concepts & Theorems** (`skillbox{greenbox}`, term/definition `tabularx`) →
**Lesson at a Glance — `\MeetingLength`** (`fixedskillbox{frost}`, Phase / Min / Students /
Teacher, **5 / 45 / 5 / 5** from Unit 2 — Unit 1 reads 5 / 35 / 10 / 10; the table is a contract — I do ≈ 25 of the 45, Guided Practice ≈ 20)
→ **Warm-Up — Activate Prior Knowledge (5 min)** (`fixedskillbox{frost}`, two columns: *the three
items and what each seeds* · *running it*; `\includegraphics[page=1]{warmup/main}` **only** for a
prefab warm-up) → **Hook — before anyone sits down** (`skillbox{frost}`; the claim on the board,
the vote, and *do not settle it* — name where it settles) → **Guided Notes & Practice — I do, then
we do (45 min)** (`skillbox{frost}`, `multicols{2}`; left column: *I do*, one paragraph per
section in two moves each with its minutes, and which section *is* the lesson; right column: *we
do*, the Guided Practice with the questions the teacher asks per lettered part, the circulation
prompts, and which papers to collect for the debrief) → **Debrief — whole class, spoken (5 min)**
(`skillbox{frost}`, `multicols{2}`; the ordered walk with what goes back on the board; the
**cold check** with its correct answer — *this replaces the exit ticket*; the **formative read**
into three piles and how the next lesson opens from pile (c)) →
**Homework — scored 1 to 5, assigned today, due after two study halls** (`skillbox{goldbox}`; the ~6 items and
what each targets, scoring, **packet, Desmos, or DeltaMath + justifications** with the activity or topics and turned-in items named, the next-lesson preview,
and the **Connections & Big Ideas** line carrying the standard codes) → **Watch For (while
circulating)** (`skillbox{redbox}`; misconceptions keyed to notes section, Guided Practice part,
*and* homework item; a probe for each; cold-call prompts) → **Close & Assign (5 min)**
(`skillbox{goldbox}`; the homework launch — form, points, due date, which item to do first —
the one-line "what changed today," the preview) → **Teacher Notes, three of
them in packet order:** `[Warm-Up]`, `[Guided Notes \& Practice]`, `[Homework]`. There is no note
for the debrief or the homework start — both are fully specified in their own boxes. No *Explicit
Instruction* box, no *Active Monitoring* box, no *Independent Practice* box, no *Reinforcement &
Extension* box, no *Exit Ticket* anything.

## 6. Unit-level and course-level assessments

**Unit tests** — scaffolded automatically the first time a unit is created (`--tests` re-runs
idempotently, `--no-tests` skips). A unit holds `tests/` (`practice_test/`, `actual_test/`;
`include ../../shared/tests.mk`; its `drop` publishes the *practice* test to
`sample_test/main.pdf`), `test_keys/` (`practice_test_key/`, `actual_test_key/`; `drop` publishes
to `sample_test_key/main.pdf`), and the two `sample_test*` drop-in dirs `shared/unit.mk` merges
into the unit student / key packets. **The actual test and its key are never merged into any
packet.** Tests load `grading`, so they carry **no `\namedateperiod`** (the name goes on math-shared's
tear-off name sheet, never on a scanned page), use
`\pageheader{Unit X: <Title>}{…}`, and are organized by `\parthead{Part …}` strips: **A Vocabulary
(matching) · B Multiple Choice · C Short Answer & Computation · D Extended Response** —
interpret-and-justify in D. Practice and actual are **parallel forms**: same blueprint and ideas,
different numbers and contexts, reshuffled vocabulary letters. Sample every lettered skill the
unit's lessons taught. **A unit test is capped at 25 questions (user decision 2026-09-29)** —
Unit 1's 33-item set (14 / 16 / 40 / 30) predates the cap and is not repaced. **Unit 2's practice
test is the template for units 2–8:** 10 vocabulary (two sets of 5, 1 pt) · 6 multiple choice
(2 pts) · 6 short answer (8 pts) · 3 extended response (10 pts) = 25 items, 10 / 12 / 48 / 30 =
100 points, 6 pages, with `\setlength{\workrowsep}{5pt}` in every test preamble (identical in blank
and key) for handwriting room. **Part B carries an `Answer:` `\blank{}` on every item** and the key
is generated with `mkkey.py` from an `answers.json` beside it (the quiz model) — unit 2 has no
`unit_cover_key/` page to park the letters on. The tests have no pedagogy in them and were
untouched by both redesigns.

**The unit test study guide** (added 2026-09-29, `unit02/review/` is the pattern) is **review
only — not turned in, not scored, and with no key** (user decision 2026-09-29): a terms table
and one worked *move* per skill ending in its trap, closed by a readiness checklist. Nothing
to fill in, no `\namedateperiod`, no practice items — the practice is the practice test, whose
key is in the unit key packet. It lives in `unitXX/review/study_guide/` with a self-contained
`review/Makefile` on the quiz model: **merged into no packet, never added to `shared/unit.mk`**.
10pt, worked examples in ordinary `\[ \]` displays. Build: `make -C unitXX/tests all && make -C unitXX/test_keys all` **before** the unit
packet, so the `sample_test` prefab exists when `unit.mk` merges it.

**The unit test cheat sheet** (added 2026-11-05, `unit02/review/cheat_sheet/` is the pattern) is a
half-sheet reference for students to hold during the test: formulas, procedures, and the study
guide's moves, with no data and nothing to fill in. No key, no name line, no `grading`, merged into
no packet; the `review/Makefile` builds it. One letter page prints two copies with a cut line, and
the build fails if a copy outgrows its half.

**The unit cover pair** — `unit_cover/` (student packet) and `unit_cover_key/` (key packet); both
wrappers `\input` one shared **`unit_cover/body.tex`** so page 1 cannot drift — edit the cover
there, never in a wrapper. Page 1: banner, overview, lesson table, big ideas — student-facing, no
scoring information. **Page 2 of `unit_cover_key/main.tex` is where a unit test's answer rationale
and Part D scoring live** (as `\begin{teachernote}[Practice Test --- Part B]` blocks under a
`headlinebox`), because the practice test rides in the *student* packet and its key must carry no
`teachernote` and paginate exactly like its blank. Keep it to one page — cover + notes is a single
double-sided sheet. A unit with no `unit_cover_key/` gets the plain cover in both packets. Unit 1's
pair (authored 2026-08-07) is the pattern.

**Mid-unit quizzes and their study packets** (added 2026-09-14, unit 1 lessons 1.0--1.3 is the
pattern). A quiz covering only part of a unit is a **standalone deliverable merged into no
packet**, built on the `finals/` model rather than the `tests/` one: `unitXX/quizNN/` with four
flat subdirectories each holding a `main.tex` --- `study_packet/`, `study_packet_key/`,
`sample_quiz/`, `sample_quiz_key/` --- and its own self-contained `Makefile` that globs
`*/main.tex` into `target/<unit>/quizNN/<name>/main.pdf`. **No `drop`/publish step, and never
add `quizNN` to `shared/unit.mk` or `shared/root.mk`:** a mid-unit quiz must not reflow the
pagination of a unit's already-verified student and key packets. `make -C unitXX/quizNN all`
builds all four. Both documents are standalone handouts with no lesson cover behind them. The quizzes load
`grading`, so they carry **no `\namedateperiod`** (math-shared's tear-off name sheet holds the name); the
study packet, which does not load `grading`, keeps it. Both are authored at **10pt** with the unit tests'
`\parthead{Part …}` strips and `\setlength{\workrowsep}{5pt}` --- they are assessment family,
not lesson components, so the 12pt student-component rule does not reach them.

- **The quiz ships as two parallel forms**, exactly as the unit tests do: `sample_quiz/` is the
  study copy students get beforehand, `actual_quiz/` is the graded form, and the two share a
  blueprint while differing in every number, context, vocabulary letter, and correct multiple-choice
  letter. **Only `sample_quiz` is ever handed out as study material.** Both carry the unit tests' four parts scaled
  down: **A Vocabulary (matching) · B Multiple Choice · C Short Answer & Computation · D
  Extended Response**, with the crux in D. Unit 1's set is $19$ items for $50$ points
  ($8 / 12 / 20 / 10$), $4$ pages. **Part B needs an `Answer:` `\blank{}` slot on each item**:
  the unit tests park their MC answers in a `teachernote` on page 2 of `unit_cover_key/`, and a
  standalone quiz has no cover to park them on. Sample only the lessons the quiz covers, and
  use **fresh contexts for each form** --- Riverbend, Lakeside, Harbor Point, Northgate, Cedar
  Ridge, and Bayside are spent in unit 1's lessons and its unit test; Millbrook and Stonebridge
  in quiz 1's sample form; Westbrook and Clearwater in its graded form. **Author the graded form
  by mirroring the sample's file structure exactly** --- same parts, same guards, same answer-slot
  order --- so its pagination behaves the same way and needs no separate guard sweep.
- **The study packet** is the review handout: a *terms* reference table (definitions printed in
  both copies, so nothing can drift), a *worked moves* section --- one box per skill the quiz
  tests, each ending in the target misconception named as a trap --- and a *practice* section of
  keyed items, one per lesson, closing on a readiness checklist. **Worked examples use ordinary
  `\[ \]` displays, never a `work` block:** a `work` block is invisible without `-key`, so
  worked material authored in one disappears from the student's copy.
- **Author the key with `templates/lesson/mkkey.py`, and author each prose answer line as its
  own `\par\writeline`.** `\par\writelines{n}` reserves $n+1$ line slots while the generator
  emits $n$ `\ansline`s, so every multi-line prose answer costs the key a line and the key runs
  a page short. Measured: `\par\writeline` $\times\,n$ and `\par\ansline` $\times\,n$ land
  at the same $y$. **`\boxguard` is a knife edge here:** blank and key can be byte-identical in
  height and still break differently, because an `\ansline`'s descender drops the remaining
  space just under the guard. Sweep the guard value until blank and key agree (unit 1's item 17
  needed $22 \rightarrow 18$), and verify by per-page headings, not page counts alone.
- **Quizzes are outside `make check`** for the same reason the tests are. Verify by hand: page
  parity per pair, no `\ans` inside math, no `teachernote` in either key.

**Tests are outside `make check`** (the gate walks `unitXX/lessonMM/` only). That is a limit of
the checker, not an exemption: a test key still carries no `teachernote` and still matches its
blank page for page — check both by hand. **Verify every number in pure Python before authoring**
any assessment, both forms.

**The course final — `finals/` — is not yet scaffolded** (wait until more units exist so it can
actually be cumulative). When the user asks for a **final exam** / **cumulative assessment**, this
replaces the per-lesson workflow (still bookended by Step 0 and the planning-log update). The newest
unit's `tests/` and `test_keys/` are the format model — read them first and mirror their preamble,
`\parthead` strips, box usage, and key style.

1. **Scaffold `finals/` by hand** — the scaffolder does not create finals. A top-level directory,
   sibling of the `unitXX/` dirs, with **four flat subdirectories** each holding a `main.tex`:
   `practice_final/` (blank study copy with the `remindbox` "this is a practice final" banner),
   `practice_final_key/`, `final/` (the real exam, plain *Instructions* line), `final_key/`.
   **No `sample_final*` drop-in dirs and no `drop`/publish step** — the final is a standalone
   deliverable merged into no packet. Do not add `finals` to `shared/root.mk` or `unit.mk`; it
   builds only via its own self-contained `finals/Makefile`, which globs `*/main.tex` and compiles
   each to `target/finals/<name>/main.pdf`:

   ```make
   # finals/Makefile — build the cumulative course final exam.
   PROJECT_ROOT := $(abspath ..)
   TEXINPUTS    := $(PROJECT_ROOT)/shared//:$(PROJECT_ROOT)/math-shared:
   PDF_DIR      := $(PROJECT_ROOT)/target/finals
   LATEXFLAGS   := -xelatex -interaction=nonstopmode -halt-on-error -file-line-error

   FINALS := $(patsubst %/main.tex,%,$(wildcard */main.tex))

   .PHONY: all clean $(FINALS)
   all: $(FINALS)
   $(FINALS):
   	@mkdir -p $(PDF_DIR)/$@
   	cd $@ && TEXINPUTS="$(TEXINPUTS)" latexmk $(LATEXFLAGS) -outdir="$(PDF_DIR)/$@" main.tex
   	@echo "OK  final -> target/finals/$@/main.pdf"
   clean:
   	rm -rf $(PDF_DIR)
   ```

   `make -C finals all` builds all four; `make -C finals clean` removes `target/finals`.
2. **Design a genuinely cumulative blueprint.** Sweep every unit's `practice_test` Part A vocab and
   Part C spines so the final samples the whole course roughly evenly; **balance the statistical
   strand against the algebraic one**, and do not let the freshest units crowd out the early ones.
   The proven shape (50 questions / 100 pts), mirroring the unit tests:

   | Part | Items | Pts | Coverage rule |
   | --- | --- | --- | --- |
   | A — Vocabulary (two matching sets) | 16 | 16 | one set per strand of the course |
   | B — Multiple Choice | 12 | 24 | ~1 concept check per unit |
   | C — Short Answer & Computation | 16 | 48 | **at least one computational item per unit**, weighted toward the heaviest standards |
   | D — Extended Response | 6 | 12 | cross-unit **synthesis** — pull an idea from one unit into another and justify the choice |

   Scale the counts to the course, but keep Part C's per-unit spine. Reuse the unit tests'
   hand-verified numeric spines where you can.
3. **Author the four files blank-and-key in lockstep** — blanks `saar-boxes`, keys `saar-key` with
   every answer in `\ans{}`; define every math macro the body uses in each preamble (a local
   `\parthead` plus the course's notation). **Final keys are the one exemption from the
   teachernote rule** — they are merged into no packet and have no cover, so their `teachernote`
   blocks (vocab answer-letter summary, per-item MC rationale, Part C/D scoring) stay in the key.
   Practice and actual are parallel forms: different numbers, reshuffled vocab letters, same
   structure.
4. **Verify all arithmetic in pure Python before authoring, for both forms** — every summary
   statistic, regression coefficient, probability, and algebraic solution; check any edge or
   ambiguous case explicitly. Non-negotiable, exactly as for unit tests.
5. **Build and QA.** `make -C finals all`; scan all four logs for `^!` / file-line errors; grep
   for `\ans` inside `$...$` (must be zero); check overfull `\hbox > 15pt` (the standard
   `\pageheader` banner's ~10.8pt is fine); page-count each PDF with `pdftoppm`; visually
   spot-check at least one page of each **key** so the red answers render with no tofu.
6. **Update the planning log** with the `finals/` deliverable, the blueprint, and both forms' Part
   C spines, so a later run can reproduce or revise it.

**The mid-year exam — `unit03/midyear/`** (added 2026-12-03; cumulative through Lesson 3.2).
A graded standalone set on the quiz model, not the `finals/` model: `sample_exam/` (the study
copy, with a "this is the sample mid-year exam" banner), `sample_exam_key/`, `actual_exam/`,
`actual_exam_key/`, and a self-contained `midyear/Makefile` copied from `unit01/quiz01` (merged
into no packet; never add it to `shared/unit.mk` or `root.mk`). Both forms load `grading`
(`saar-u03-sample-midyear`, `saar-u03-actual-midyear`), rubrics in `unit03/rubrics/`, keys
generated by `mkkey.py` from an empty `answers.json`. Blueprint (user decision 2026-12-03):
**A Vocabulary & Short Answer** 10 × 2 (5 matching + 5 write-the-term, `check=text`) ·
**B Multiple Choice** 20 × 2 (one or two per lesson 1.0–3.2) · **C Free Response** 10 × 4
(each (a) short boxes 2 + (b) one rubric box 2) = **40 questions, 100 points, 10 pages**, 10pt.
Manifests land in `target/unit03/grading/midyear/<form>/` (`make -C unit03/midyear manifest
COMP=<form>`); the skill's `grading_check.py` looks under `target/unit03/midyear/grading/` and
reports a false FAIL for this layout (it does the same for `unit01/quiz01`) — trust `make
manifest`'s "blank and key agree". Contexts spent: Lakeview High (sample), Ridgeview High (actual).

## 7. Legacy shapes and regeneration

Recognize the shape by the component directories:

| Shape | Has | Notes |
| --- | --- | --- |
| **current — the pilot** (2026-09-06) | `notes/` with exactly two numbered sections + a Guided Practice, no `activity/` / `experience/` / `exit_ticket/`; plan reads 5 / 35 / 10 / 10 (Unit 1) or 5 / 45 / 5 / 5 (Unit 2 on) | `unit01/lesson02` — the target |
| **notes-only** (2026-08-31, evening) | `notes/` with 4–6 sections + a We Do + a solo `practicebox`; plan reads 5 / 30 / 10 / 7 / 3 | `unit01/lesson01` |
| **group-activity** (2026-08-31, morning) | `notes/` + `activity/`, no `exit_ticket/` | `unit01/lesson00` |
| **EFFL** (2026-08-29 → 31) | `experience/` (12pt, `\answerspace`), no `notes/` | units 02–08, empty skeletons |
| **pre-EFFL legacy** (2026-08-06) | `notes/` + `activity/` + `exit_ticket/`, Tier R / A / E boxes in the activity | `unit01/lesson04`–`lesson08` (1.3 converted 2026-09-07) |

`shared/lesson.mk`'s `STUDENT_ORDER` (`cover warmup experience notes activity exit_ticket
homework`) was **deliberately left alone** — it merges the current set in the right order and
still merges the retired dirs, so every older lesson keeps building. The scaffolder still accepts
`activity`, `experience`, and `exit_ticket` by name (`--components …`) so an older lesson can be
patched, and `make check` still holds a legacy `exit_ticket` to one page. **Do not patch one in
place** — when asked to touch such a lesson, **ask whether to convert it** to the current shape.
**There is no bulk sweep**: converting every lesson at once would re-flow the pagination of every
verified lesson; convert one at a time as each comes up, and rebuild that lesson's unit packet.
Whatever the starting shape, the destination is `cover` + `warmup` + `notes` + `homework` +
`slides`, a 5 / 45 / 5 / 5 phase table (5 / 35 / 10 / 10 in Unit 1), two long notes sections plus a Guided Practice, a spoken
debrief, and the homework started in class.

**From the notes-only shape** (1.1; 1.2's regeneration from the legacy shape is the worked
example):

1. **Fold the 4–6 sections into two**, each in two moves with a bold run-in heading for the second
   move; the crux section becomes the second half of section 2. Cut what does not fit ~20 minutes.
2. **The We Do section and the solo `practicebox` merge into one Guided Practice** (`practicebox`,
   three or four lettered parts, the last testing the misconception on new ground). Items that were
   solo practice go to the homework or are cut. Delete the `hookbox` (the hook is a slide) and any
   `extensionbox`.
3. Vocab rows become `\termblank{}` ↔ two-line `\vocabans{}` so the boxes match in height.
4. Repace the plan to **5 / 35 / 10 / 10** in the section-5 order (drop *Explicit Instruction*,
   *Active Monitoring*, *Independent Practice*, *Reinforcement*; add *Warm-Up*, *Homework*,
   *Watch For*, *Close & Assign*); retitle the notes teacher note `[Guided Notes \& Practice]`.
5. Cover row 2 becomes *Guided Notes & Practice*; the homework row says *Scored 1 to 5, started in
   class*; the deck drops the practice-launch frame for a *You do: start the homework* frame after
   the debrief.

**From the group-activity shape** (1.0; 1.1's conversion is the worked example):

1. **Fold the activity into the notes — do not just delete it.** Its items are the raw material
   for expanding the notes from 20 minutes to 30: on-ramp items become worked examples inside the
   numbered sections, its **crux item becomes the We Do**, one or two later items become the
   closing `practicebox`, and the rest is cut or moved to the homework — an 18-minute group block
   becomes 10 minutes of solo work, so most of it does not survive. Material trimmed to reach the
   old 20-minute notes block goes back here (check the lesson's planning-log entry before
   inventing new content).
2. **Re-set what you keep in the notes' own context** — the activity used a fresh context for
   transfer; folded in, the point is release, so the We Do runs on the notes' data. Keeping the
   activity's context for the practice box is fine when it is the same setting, a different study.
3. `git rm -r activity activity_key`, **and delete `.stamps/unitXX/lessonYY` + `target/unitXX/lessonYY`.**
4. Keep the homework; it needs no reshaping. DeltaMath → Desmos everywhere it appears.
5. Rewrite the cover's packet table to **three rows**; the plan (phase table, *Lesson — Guided
   Notes (30 min)* with per-section minutes, **Independent Practice (10 min)** in place of *Group
   Work & Differentiation*, **Debrief** now walking the practice items, Reinforcement; **three**
   teacher notes — drop `[Group Activity]`); and the deck (hook → notes frames → We Do left
   un-answered → practice launch carrying only the item range and the rule → debrief → close).

**From the EFFL shape** (units 2–8 — empty skeletons, so nothing is lost; do it as part of
authoring each unit, never as a sweep):

1. Scaffold `notes` + `notes_key` into the existing lesson dir (`--components notes`; do **not**
   scaffold `activity`).
2. **Unfold the three EFFL parts.** QuickNotes becomes the spine of the guided notes, expanded
   back into 4–6 taught sections with worked examples (a QuickNotes bullet is a summary, not a
   lesson); the EFFL Activity's richest scenario becomes the **We Do**; the EFFL Application
   becomes the closing `practicebox`; remaining Activity scenarios are cut or moved to the
   homework.
3. Keep the homework; it needs no reshaping.
4. Delete `experience/` + `experience_key/` and the stale stamps/target dirs.
5. Rewrite the cover (three rows), the plan (phase table, Hook, Lesson, Explicit Instruction,
   Active Monitoring, **Independent Practice**, **Debrief**, Reinforcement; three teacher notes),
   and the deck.

**From the pre-EFFL legacy shape** (1.5–1.8, which carry both `exit_ticket/` and `activity/`; 1.3's
and 1.4's regenerations are the worked examples):
delete `exit_ticket/` + `exit_ticket_key/` (and their stamps/target dirs); drop the Exit Ticket
cover row and its teacher note; replace the plan's *Individual Work & Assessment* box with a
**Debrief (7 min)** box that folds the exit ticket's conceptual item in as the whole-class cold
check; add the *Lesson at a Glance* table; then run the group-activity conversion above —
**the three tiers collapse into the We Do plus a 1–3 item practice box; cut, do not
concatenate.** Re-time the notes to the 30-minute block — expand or trim so they fit; do not let
the phase table lie.

Either way, a stale stamp under `.stamps/unitXX/lessonYY/` makes `make` skip recompiling a sibling
whose PDF was cleaned and `pdfunite` then fails on a missing file — remove the stamps with the
target dir. Finish with the evidence per lesson: `make -C unitXX/lessonYY all` **and**
`make -C unitXX/lessonYY check` exit 0, blank and key verified page-for-page by per-page heading,
the PDF eyeballed for stranded boxes, then the planning-log update.

**Scoreboard (2026-09-07):** 66 lesson directories. **3 current — the pilot and its first two
conversions** (`unit01/lesson02`, the model; `unit01/lesson03` and `unit01/lesson04`, regenerated
from the pre-EFFL shape 2026-09-07 — the worked examples for 1.5–1.8); **1 notes-only**
(`unit01/lesson01`, complete, the next conversion once the pilot is confirmed in the classroom);
**1 group-activity** (`unit01/lesson00`, authored and complete); **4 pre-EFFL legacy**
(`unit01/lesson05`–`lesson08`, authored, built, and gated in their old shape); **57 EFFL** (units
02–08, empty skeletons). The five conventions are already clean tree-wide: no live
`\namedateperiod` off the cover, no live `teachernote` in any `_key`, and every lesson has a
deck — the shape conversions are what remain. Unit 1's assessments and cover pair are complete;
units 2–8 have scaffolded test skeletons only.

## 8. Review order

The conventions have been in force since lesson 1.1 — the scaffolder emits namestripped skeletons
with the teacher notes pre-stubbed in the plan, `work` / `teachernote` / `\boxguard` live in
`saar-boxes.sty`, vocabpar is baked into the term macros, and `make check` fails the build on
four of the five. When the user brings a lesson forward by name
(`/lesson-planning apply boxguard namestrip retrofit to 8.1 and 8.3`), apply only the conventions
named — all if none are named — and if the lesson is in an older shape, convert it first
(section 7) and author the deck if one is missing.

**Whenever you review or revise a lesson, execute the conventions in this order:**

> **1. teachernote → 2. namestrip → 3. work rule → 4. boxguard**

vocabpar is not a step — it is structural. The first three each change how much vertical space a
component takes; **boxguard runs last because it repairs the pagination the other three disturb**.
Re-measure after each step — a "this guard costs a page" verdict is valid only for the box heights
it was measured against.

| # | Convention | Enforcement here | Apply with |
| --- | --- | --- | --- |
| — | **vocabpar** | **Automatic** — the term macros carry their own `\par` | nothing to do |
| 1 | **teachernote** | scaffolder seeds the notes in the plan; **`make check` fails** on one in a lesson `_key`; a test key's rationale goes on p2 of `unit_cover_key/` (by hand); only `finals/*_key/` keeps its notes | `movenotes.py unitNN/lessonMM` (`--check` previews) |
| 2 | **namestrip** | scaffolder emits no name row; **`make check` fails** on a live one on a component, and **`make manifest` fails** on one in any document that loads `grading` (tests and quizzes included); cover and finals keep it | `namestrip.py --project . --unit NN --lesson MM` (`--check` previews) |
| 3 | **work rule** | `work` is one code path for blank and key; **`make check` fails** on a page mismatch (totals only — compare per-page headings yourself) | `work` blocks byte-identical; `\writelines{n}` only for prose `\ansline` drift |
| 4 | **boxguard** | **eyes only** — a stranded stub changes no page count | `\boxguard` / `\boxguard[n]` before the `\begin{...}`, blank **and** key |

**`make check` is the gate, and it is not optional.** `make -C unitXX/lessonYY check` (also
`make -C unitXX check`, `make check` at the root) builds first, then `shared/lesson_check.py`
reports every violation in one pass and exits 1: page parity per keyed component, `warmup` (and a
legacy `exit_ticket`) exactly one page blank and key, no `\ans` / `\ansline` / `\vocabans` inside
`$…$` / `\[…\]` / `\(…\)`, no `teachernote` in a lesson `_key`, no live name row on a component.
The source checks skip comments and understand `\$`; run them alone with
`python3 shared/lesson_check.py unitXX/lessonYY --no-pages`. **Always finish with the evidence**:
`make all` and `make check` both exit 0 (quote the gate's output rather than re-deriving page
counts), per-page headings compared between blank and key, the PDF eyeballed for stranded boxes,
any unresolved violation named with the reason — and then the planning-log update.
