# Development plan

## v0.1.0 — Curriculum companion foundation

- Responsive web app shell and dashboard.
- 16-week navigation with Class A / Class B.
- Per-class completion checkboxes.
- Weekly journal notes with automatic local saving.
- Search by week and theme.
- JSON export/import.
- Source-confidence notes for unreadable transcription.

## v0.2.0 — Clickable technique library

- Represent legible, named curriculum techniques as individual clickable entries.
- Provide beginner-friendly explanations: what it is, purpose, basic mechanics and common mistakes.
- Track each technique independently: Not covered, Introduced, Learning, Practising, Comfortable.
- Keep personal notes separate from instructor notes.
- Preserve technique records in JSON export/import.
- Mark unclear curriculum text for verification instead of guessing.
- Maintain a clear distinction between curriculum wording, general study guidance and instructor-specific teaching.

## v0.3.0 — Training journal (current)

- Add dated attendance entries independent of curriculum completion.
- Support GB1 Class A, GB1 Class B, open mat, private lesson and other training.
- Optionally link an entry to a curriculum week.
- Optionally record instructor and training partner.
- Separate reflections into what was worked on, small wins, questions and things to revisit.
- Show recent training history and total sessions logged.
- Allow entries to be edited or deleted.
- Include journal records in the existing JSON export/import.
- Keep all personal data local-first.

## v0.4.0 — Revisit and retention

- Dedicated revisit queue across all curriculum weeks.
- Let the user record whether a revisit felt easier or remains difficult.
- Gradually retire techniques from the queue as confidence improves.
- Filter by position, class, status and revisit flag.

## v0.5.0 — Connected BJJ knowledge base

- Position glossary and beginner terminology.
- Link techniques that share positions, transitions or common follow-ups.
- Show technique relationships and simple learning pathways.
- Add visual references where they genuinely clarify movement, while keeping instructor demonstrations authoritative.

## v0.6.0 — Installable and resilient

- PWA installation support and service worker.
- Offline app shell.
- Improved backup validation and import/merge options.
- Optional print-friendly curriculum view.

## Design principles

- Mobile-first; usable between classes.
- Calm, legible visual hierarchy rather than reproducing the crowded poster.
- Keep curriculum facts separate from general technique guidance, instructor notes and personal reflections.
- Local-first and private by default.
- No multi-user accounts or backend unless the project requirements change.
- Preserve source wording and clearly flag uncertain transcription.
- Never invent curriculum content to fill gaps in a low-resolution source.
- Technique guides support learning but do not replace the instructor's live demonstration.
- Attendance history is separate from curriculum completion; a session log must never silently tick off a syllabus class.
