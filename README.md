# GB1 Training

A private, personal GB1 curriculum companion and training journal.

**Current version:** 0.2.0  
**Entry point:** [index.html](index.html)  
**Live app:** https://mrmanmatt.github.io/GB1-Training/

## Features in v0.2.0

- Responsive dashboard designed for phone and desktop.
- 16-week curriculum navigation, with Class A and Class B.
- Per-class completion tracking.
- Clickable beginner technique guides for the legible, named techniques in the supplied curriculum.
- Technique explanations covering purpose, basic mechanics and common beginner mistakes.
- Individual technique learning status: Not covered, Introduced, Learning, Practising, Comfortable.
- Separate personal notes and instructor notes for each technique.
- Weekly training journal notes, saved automatically in the browser.
- Search across week titles and themes.
- JSON export/import for backing up or moving personal progress.
- No account, backend, analytics or external dependencies.

## Development roadmap

The roadmap is deliberately incremental. Curriculum facts, general technique explanations, instructor-specific details and personal reflections must remain clearly distinguished.

### v0.1.0 — Curriculum companion foundation
- Responsive web app shell and dashboard.
- 16-week navigation with Class A / Class B.
- Per-class completion checkboxes.
- Weekly journal notes with automatic local saving.
- Search by week and theme.
- JSON export/import.
- Source-confidence notes for unreadable transcription.

### v0.2.0 — Clickable technique library (current)
- Represent legible curriculum techniques as individual clickable entries.
- Provide beginner-friendly explanations: what it is, purpose, basic mechanics and common mistakes.
- Track each technique independently using learning statuses.
- Keep personal notes separate from instructor notes.
- Preserve technique records in JSON backups.
- Do not invent unreadable curriculum entries; mark uncertain source text for verification.

### v0.3.0 — Training journal
- Add dated attendance entries rather than relying only on a class completion tick.
- Record instructor / training partner if wanted.
- Separate class notes, questions, wins and things to revisit.
- Show recent training history.

### v0.4.0 — Revisit and retention
- Dedicated revisit queue across all curriculum weeks.
- Let the user record whether a revisit felt easier or remains difficult.
- Gradually retire techniques from the queue as confidence improves.
- Filter by position, class, status and revisit flag.

### v0.5.0 — Connected BJJ knowledge base
- Position glossary and beginner terminology.
- Link techniques that share positions, transitions or common follow-ups.
- Show technique relationships and simple learning pathways.
- Add visual references where they genuinely clarify movement, while keeping instructor demonstrations authoritative.

### v0.6.0 — Installable and resilient
- PWA installation support and service worker.
- Offline app shell.
- Improved backup validation and import/merge options.
- Optional print-friendly curriculum view.

## Run it

Open `index.html` in a browser, or enable GitHub Pages for the repository (Settings → Pages → deploy from the `main` branch, root folder).

## Personal data

Progress and notes are stored in the browser's local storage on the device/browser being used. They are not automatically synchronised between devices. Use **Export data** regularly and keep the JSON backup somewhere safe. Import a backup using **Import**.

The app keeps class progress, weekly notes, technique statuses, personal technique notes and instructor notes in the same exportable local data object. Older v0.1 backups remain importable.

## Curriculum source and accuracy

The initial content is based on the supplied GB1 Curriculum 4.0 poster. The uploaded image is low-resolution, so some small technique descriptions cannot be read reliably. Those entries are explicitly marked for verification rather than silently guessed. The technique guides are general beginner study explanations, not official Gracie Barra teaching material. See [docs/curriculum-source.md](docs/curriculum-source.md).

## Learning and safety

Use the guides to familiarise yourself with terminology and the purpose of a movement. Your instructor's demonstration takes priority, particularly for submissions, takedowns and self-defence. Practise progressively with a cooperative partner, and release submissions immediately when a partner taps.

This is a personal study aid, not an official Gracie Barra publication or replacement for instruction at your academy.
