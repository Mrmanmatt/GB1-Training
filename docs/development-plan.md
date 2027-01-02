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

## v0.4.0 — Revisit and retention (current)

- Dedicated revisit queue, separate from curriculum completion tracking.
- Flag an individual technique for another review and record why it needs attention.
- Review a technique and schedule its next reminder, or remove it when comfortable.
- Record specific mistakes and sticking points against a technique.
- Track each sticking point independently through Still tricky, Getting easier and Resolved outcomes.
- Revisit intervals adapt to progress: a difficult point returns the next day; improving points return after a few days, then a week after repeated improvement.
- Filter the queue to all items, techniques only or mistakes / sticking points only.
- Keep review history and revisit records in local storage and JSON backups.
- Mistakes are separate learning records, not permanent penalties or reductions to technique status.

## v0.5.0 — Dashboard, navigation & connected BJJ knowledge base (complete)

- Restructure the main page into a clean Home dashboard, keeping the curriculum and key progress visible.
- Add persistent three-item bottom navigation: Log session, Revisit and Knowledge.
- Log session opens the training journal; Revisit opens the retention queue; Knowledge opens the glossary and connected technique library.
- Keep the GB1 brand/logo in the top-left as a consistent Home navigation control from every section.
- Keep curriculum exploration accessible from Home.
- Add a beginner glossary for core positions and movements.
- Add a searchable technique library drawn from the GB1 curriculum.
- Link related techniques through shared curriculum weeks and positions.
- Retain the compact, mobile-first design and ensure bottom navigation does not obscure content or form controls.
- Preserve existing local storage, journal, revision records and JSON backup compatibility.

- Restructure the main page into a clean Home dashboard, keeping the curriculum and key progress visible without displaying every tool at once.
- Add persistent three-item bottom navigation: Log session, Revisit and Knowledge.
- Log session opens the training journal; Revisit opens the retention queue; Knowledge opens the glossary and connected technique library.
- Keep the GB1 brand/logo in the top-left as a consistent Home navigation control from every section.
- Keep curriculum exploration accessible from Home.
- Position glossary and beginner terminology.
- Link techniques that share positions, transitions or common follow-ups.
- Show technique relationships and simple learning pathways.
- Add visual references where they genuinely clarify movement, while keeping instructor demonstrations authoritative.
- Retain the compact, mobile-first design and ensure bottom navigation does not obscure content or form controls.

## v0.6.0 — Installable, offline-ready & resilient backups (complete)

- Add a web app manifest, standalone display mode and custom app icon.
- Register a service worker and cache the app shell for offline use after the first successful online visit.
- Provide browser-supported installation prompting and online/offline status.
- Add iOS web-app metadata and manual Add to Home Screen guidance.
- Upgrade exports to a versioned v2 backup while retaining v1 import compatibility.
- Validate backup format, version, size and data structures before changing local state.
- Offer explicit MERGE and REPLACE import paths; merging preserves existing values on conflicts and combines non-conflicting records/list entries.
- Keep all personal records local-first, with no accounts or cloud sync.

## v0.7.0 — Game Maps (complete)

- Add a dedicated Game Maps view to the persistent bottom navigation.
- Generate expandable position groups from the existing GB1 curriculum technique guides.
- Search positions and techniques, and open a technique directly in its existing guide.
- Show each technique's current learning status without changing that status.
- Add locally saved notes for each position; retain them in normal JSON backups.
- Use a compact, touch-first layout that reveals one position group at a time.

## v0.8.0 — Problem-solving learning system (complete)

- Expand technique guides with problem, objective, principles, if-successful and if-blocked decisions, and rolling observations.
- Add the four broad phases: escape inferior positions, generate offence, maintain top position and submissions.
- Distinguish GB1 instruction, independent study, personal observation and other instruction.
- Add gradual application tracking without encouraging premature or unsafe resistance.
- Add a five-step study loop and distinguish information gaps from application gaps.
- Extend the journal to record understanding separately from application under resistance.
- Preserve all new fields in local storage and existing versioned backups.

## v0.9.0 — Training insights and usability (planned)

- Add a print-friendly curriculum and training summary.
- Add useful journal insights such as attendance patterns and recently trained topics.
- Improve backup management with clearer last-export reminders and restore confirmation.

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
