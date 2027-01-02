# GB1 Training

A private, personal GB1 curriculum companion and training journal.

**Current version:** 0.8.0  
**Entry point:** [index.html](index.html)  
**Live app:** https://mrmanmatt.github.io/GB1-Training/

## v0.8.0 — Problem-solving learning system

- Expanded technique guides with a problem-solving map: problem, objective, underlying principles, next decision if successful, alternative if blocked, and live-training observations.
- Added a phase classification based on the learning framework: escapes, generating offence, maintaining top position and submissions.
- Added source tracking to distinguish GB1 class instruction, independent study, personal observation and other instruction.
- Added a gradual application tracker from cooperative drilling through varied-partner application; this is a reflection aid, not a pressure target.
- Added a compact study loop: identify a real gap, study a short relevant section, extract the principle, apply it and refine the notes.
- Clarified information gaps versus application gaps so the next learning step is easier to identify.
- Extended the training journal with separate reflections for conceptual understanding and application under resistance.
- Kept all new records in existing local storage and v2 JSON backups; older backups remain compatible.

## v0.7.0 — Game Maps

- Added a dedicated Game Maps view to the persistent bottom navigation.
- Built expandable position groups from the existing GB1 curriculum technique guides; no unverified techniques are invented.
- Added searchable position and technique exploration, with direct links into the existing technique guides.
- Displayed each technique's current learning status in the map.
- Added personal notes for each position, saved locally and included automatically in JSON backups.
- Designed position groups, technique rows, search and note fields for touch-first mobile use.
- Preserved the existing curriculum, journal, revisit queue, learning records and backup format.

## v0.6.0 — Installable, offline-ready & resilient backups

- Added a web app manifest with standalone display, app identity, theme colours and a custom GB1 icon.
- Added a service worker that caches the app shell and serves the last available app page when offline.
- Added browser-supported installation prompting and an online/offline status indicator.
- Added iOS web-app metadata; on iPhone/iPad, use the browser Share menu and Add to Home Screen where supported.
- Upgraded JSON exports to a named v2 backup format while retaining support for older v1 backups.
- Added import validation for file size, backup format, supported version and expected data structures before changing local data.
- Added explicit MERGE and REPLACE import choices. Merge keeps existing values where records conflict and combines non-conflicting records and list entries.
- Kept personal training data in local browser storage; offline access and installation do not add cloud sync or accounts.

## v0.5.0 — Dashboard, navigation & knowledge base

- Reorganised the app into a Home dashboard, Training Journal, Revisit & Retention, and Knowledge views.
- Added persistent three-button bottom navigation for Log session, Revisit and Knowledge.
- Made the GB1 logo in the top-left a Home button from every view.
- Kept curriculum exploration on Home, with the existing 16-week progress and class tracking.
- Moved the training journal and revisit queue into dedicated views without changing their underlying local data.
- Added a beginner glossary covering core positions and movements.
- Added a searchable technique library generated from the GB1 curriculum.
- Added related-technique links based on shared curriculum weeks and positions.
- Kept JSON import/export and placed the app version in the footer.

## v0.4.0 — Revisit & retention

- Dedicated revisit queue, separate from the curriculum completion tracker.
- Flag an individual technique for another review and record why it needs attention.
- Review a technique and schedule its next reminder, or remove it when comfortable.
- Record specific mistakes and sticking points against a technique.
- Track each sticking point independently through Still tricky, Getting easier and Resolved outcomes.
- Revisit intervals adapt to progress: a difficult point returns the next day; improving points are spaced out progressively (3, 7, 14 and 30 days) as confidence builds.
- Filter the queue to all items, techniques only or mistakes / sticking points only.
- Keep review history and revisit records in the existing local data and JSON backups.

## Latest patch: v0.3.1

- Fixed escaped newline characters that interfered with curriculum rendering.
- Made the session-entry form a collapsed-by-default expandable section.
- Automatically expands the session editor when editing an existing journal entry.

## Features in v0.3.0

- Responsive dashboard designed for phone and desktop.
- 16-week curriculum navigation, with Class A and Class B.
- Per-class curriculum completion tracking.
- Clickable beginner technique guides for legible, named techniques in the supplied curriculum.
- Technique explanations covering purpose, basic mechanics and common beginner mistakes.
- Individual technique learning status: Not covered, Introduced, Learning, Practising, Comfortable.
- Separate personal notes and instructor notes for each technique.
- Dated training journal entries, independent of curriculum completion.
- Session types: GB1 Class A, GB1 Class B, Open mat, Private lesson and Other training.
- Optional curriculum week, instructor and training partner for each session.
- Separate session reflections for what was worked on, small wins, questions and things to revisit.
- Recent session history with edit and delete controls.
- Weekly training notes.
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

### v0.2.0 — Clickable technique library
- Represent legible curriculum techniques as individual clickable entries.
- Provide beginner-friendly explanations: what it is, purpose, basic mechanics and common mistakes.
- Track each technique independently using learning statuses.
- Keep personal notes separate from instructor notes.
- Preserve technique records in JSON backups.
- Do not invent unreadable curriculum entries; mark uncertain source text for verification.

### v0.3.0 — Training journal (current)
- Add dated attendance entries independent of curriculum completion.
- Support GB1 Class A, GB1 Class B, open mat, private lesson and other training.
- Optionally link an entry to a curriculum week.
- Optionally record instructor and training partner.
- Separate reflections into what was worked on, small wins, questions and things to revisit.
- Show recent training history and total sessions logged.
- Allow entries to be edited or deleted.
- Include journal records in the existing JSON export/import.
- Keep all personal data local-first.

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

## Installing and offline use

- **Android / Chrome:** open the live app while online, use the browser menu and choose **Install app** or **Add to Home screen**. If Chrome offers an in-app Install app button, you can use that instead.
- **iPhone / iPad:** open the app in Safari, tap **Share**, then choose **Add to Home Screen**.
- Open the app once while online so the service worker can cache the app shell. After that, the curriculum and locally saved notes can load offline in the installed app or supported browser.
- The small status label in the header shows whether the device is currently online or offline.

## Personal data

Progress and notes are stored in the browser's local storage on the device/browser being used. They are not automatically synchronised between devices. Use **Export data** regularly and keep the JSON backup somewhere safe. Import a backup using **Import**.

The export includes class progress, weekly notes, technique statuses, personal technique notes, instructor notes, revisit history, mistakes and dated training journal entries. Imports can be merged with existing local data or replace it; merge keeps the current device's values where records conflict. Older v0.1 and v0.2 backups remain importable; older backups simply contain no journal entries.

## Curriculum source and accuracy

The initial content is based on the supplied GB1 Curriculum 4.0 poster. The uploaded image is low-resolution, so some small technique descriptions cannot be read reliably. Those entries are explicitly marked for verification rather than silently guessed. The technique guides are general beginner study explanations, not official Gracie Barra teaching material. See [docs/curriculum-source.md](docs/curriculum-source.md).

## Learning and safety

Use the guides to familiarise yourself with terminology and the purpose of a movement. Your instructor's demonstration takes priority, particularly for submissions, takedowns and self-defence. Practise progressively with a cooperative partner, and release submissions immediately when a partner taps.

This is a personal study aid, not an official Gracie Barra publication or replacement for instruction at your academy.
