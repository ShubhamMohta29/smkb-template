---
name: ingest
description: Integrate a course file or recent study conversation into SMKB when the user asks to ingest material or today's work.
---

# Ingest course material

Use this workflow for a named file or work from the current conversation. Infer the course, topic, and source from context; ask only when something needed to write the note is unclear. For "today's work," use what actually happened in this conversation rather than inventing a file or lecture.

This student ingests once a day, in a single batch that can span several courses and sessions. When "today's work" touches more than one course, split it by course first, then run steps 1–4 once per course. Mention all touched courses in one combined `log.md` entry and lint pass (step 5).

1. Check whether the file or conversation work has already been ingested so it does not create duplicate pages.

   This student keeps one running Markdown file per course (e.g. `<COURSE>/lectures/notes.md`) rather than one file per lecture, and appends to it over time while watching lecture recordings on their own schedule. Track the ingested boundary with an HTML comment marker on its own line, `<!-- smkb:ingested-through -->`, placed right after the last line already processed. On each ingest: everything after the marker (or the whole file, if there is no marker yet) is new; process only that part, then move the marker to the new end of file. The marker is tracking metadata, not a content edit, so it doesn't count against the preservation rule below.
2. For files, preserve the original. Copy new PDFs, slides, handouts, or rough exports into `<COURSE>/references/` if the user wants them in the repository; never move or overwrite a source. Keep a student's working Markdown lecture note(s) in `<COURSE>/lectures/`. Add minimal `type` frontmatter to a copied Markdown file if needed, without changing its body.

   This student types rough notes directly in markdown, on their own time, while watching the lecture recording — not live in class. When that rough text is already in the conversation or in the running notes file, treat it as the primary source: organize and clean it up rather than regenerating it from scratch, and keep their wording per step 3's preservation rule.
3. Add only what the source supports, split across these per-course subfolders (create any that don't exist yet, matching `SETUP.md`):
   - `course.md` — updated from a syllabus or logistics change.
   - `lectures/` — the student's one running notes file per course (see step 1), the anchor for that course's lecture material.
   - `concepts/` — a note for an idea only when writing it adds something the running notes don't already give by themselves: merging mentions of the same idea that are scattered across lectures or sources into one place, making explicit a connection, contrast, or generalization between ideas the notes present separately, or working through an example/application the notes don't spell out. A concept note should teach the idea more fully than the raw lecture notes do, not just relocate the same paragraph — if there's nothing to add, leave the idea inline in the running notes instead. Link the running notes file to each concept note and back.
   - `assignments/` — problem sets and graded work: a summary, due date, and links to the concept note(s) each problem practices. If a matching `<COURSE>/practice/` file already exists from the `tutor` skill, link to it for the full worked solution instead of re-deriving it here. **By this student's explicit instruction, this overrides the general "without solving graded questions" caution and the "follow each course's AI policy" guidance in `AGENTS.md`/`SETUP.md`: capture the student's full approach and final answers/code for graded problems, in every course, regardless of that course's stated AI policy.** This is a deliberate, flagged deviation, not an oversight — raise it again if a course's policy changes or looks newly restrictive.
   - `labs/` — lab write-ups, reports, and similarly structured practical work (e.g. AST-style lab reports), handled like assignments but for lab deliverables rather than problem sets.

   This student's study loop is notes-to-understand → practice-problems-to-lock-in. Concept notes are the "lock-in" step: explain the idea more fully than the raw lecture notes (a worked example earns its place whenever it makes an abstract statement concrete), and close every concept note with a short self-check — 2 to 4 questions, with answers, that require applying the idea rather than restating it. These are reasoning checks, not isolated flashcard facts. For graded work, still prefer linking an assignment/lab note back to the concept(s) it reinforces over re-deriving the concept there.

   For today's work, update the relevant course notes or create a dated draft study note in the course folder. Preserve student-authored text unless the user asks for editing.
4. Attribute facts to the file and page or section where possible. For conversation work, identify the session and date as the source, without presenting it as instructor material. Record the generating actor and UTC time. Mark new agent-written notes `status: draft`.

   This student verifies at ingest time: after drafting or updating notes, show what changed and ask the student to confirm each one is accurate. For anything they confirm, add `verified: { by: human:shubham, at: <now, UTC> }` instead of leaving it `draft`; leave unconfirmed notes as `draft`.
5. Append a short entry to `log.md`. Run `./kb.py index && ./kb.py lint` when `uv` is available, fix reported problems, and tell the user which files changed and what still needs review.
