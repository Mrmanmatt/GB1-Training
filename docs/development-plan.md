# Development plan

## v0.1.0 — Curriculum companion foundation

- Responsive web app shell and dashboard.
- 16-week navigation with Class A / Class B.
- Per-class completion checkboxes.
- Weekly journal notes with automatic local saving.
- Search by week and theme.
- JSON export/import.
- Source-confidence notes for unreadable poster text.

## v0.2.0 — Verified curriculum

- Replace uncertain entries with verified text from a high-resolution poster/PDF.
- Represent techniques as individual records rather than paragraphs.
- Add a detail page for each technique.
- Track technique status: Not covered, Covered, Practising, Comfortable.
- Add technique-specific notes and revisit flags.

## v0.3.0 — Training journal

- Add dated attendance entries (not just a class completion tick).
- Record instructor / partner if the user wants to.
- Separate class notes, questions, wins and things to revisit.
- Show recent training history.

## v0.4.0 — Revisit and retention

- Dedicated revisit queue across all weeks.
- Let the user mark a revisit as easier / still difficult.
- Gradually retire techniques from the queue as confidence improves.
- Search and filter by position, class, status and revisit flag.

## v0.5.0 — Installable and resilient

- PWA manifest and service worker.
- Offline app shell.
- Improved backup validation and import/merge options.
- Optional print-friendly curriculum view.

## Design principles

- Mobile-first; usable between classes.
- Calm, legible visual hierarchy rather than reproducing the crowded poster.
- Keep curriculum facts separate from personal notes and progress.
- Local-first and private by default.
- No multi-user accounts or backend unless the project requirements change.
- Preserve source wording and clearly flag uncertain transcription.
