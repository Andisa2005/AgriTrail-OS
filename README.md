# AgriTrial OS

Offline-first agricultural field trial management system, built for compliance with **South African Act 36 of 1947** (DALRRD product registration).

Built as an Information Systems capstone (UWC, IFS140 / IFS1402026), in partnership with **Eduponics** and **SU ARISE**, targeting small farmers in the Cape Winelands. Runs May–October 2026, culminating in a Dragons' Den pitch.
## INSTRUCTIONS TO RUN THIS APP 
1. make sure you are in the correct folder it SHOULD BE: C:\Users\_____\OneDrive\Desktop\AgriTrial VS Code\AgriTrial-OS> (FOR ALL STEPS BELLOW)
2. run "uvicorn backend.api:app --reload" in your terminal and leave it running
3. run this in a new terminal:"python database/migrations/supabase_sync_service.py" leave it running
4. open home.html within VS CODE
5. open the database/migrations/supabase_sync_service to view supabase migrations
6. an invite link has been sent on 15 november subject: Supabase invitation boys2Men to view tables
## Why this exists

Act 36 → DALRRD registration requirement → no registration = no legal sale.
Biostimulant products need structured, defensible trial records to get registered. This system generates them.

## Data hierarchy (locked — do not restructure without team sign-off)

```
Farmer → Site → Field → Plot → Trial → Observation
```

- **Farmer** — root record, no FK dependency
- **Site** — independent table (supports multi-site-per-farmer later without migration)
- **Field** — crop-based subdivision of a Site
- **Plot** — physical patch with a trial role (control / treatment / replicate)
- **Trial** — a *process* run on a Plot, not a place (protocol, dose, duration, is_repeat, original_trial_id)
- **Observation** — single measurement event tied to trial_id

## Tech stack

| Layer | Tool |

| Local storage | SQLite (offline-first) |
| Cloud sync | Supabase |
| Backend logic | Python (pandas, numpy, scipy for CI calculations) |
| Front-end (MVP) | HTML/React prototype → wired to Python backend |
| Diagramming | Lucidchart |

## Repo structure

```
agritrial-os/
├── backend/          # Python logic (add_farmer, add_field, CI calculations, etc.)
│   ├── models/        # DB models / schema definitions
│   └── tests/
├── database/
│   └── migrations/    # SQLite schema + migration scripts
├── frontend/          # HTML/React prototype
├── docs/
│   ├── diagrams/       # Exported flowchart, BPM, DFD, system context diagram
│   └── milestones/     # Milestone reports (.docx exports)
└── README.md
```

## Team

Six-person team, three pairs:
- **Pair 1** — Farmer, Field & Trial Setup
- **Pair 2** — Observations & Statistics
- **Pair 3** — Front-end & Compliance

## Branching

Each pair works on its own feature branch and opens a PR into `main`. No direct commits to `main` once schema work starts — this project has already had duplicate-effort problems from parallel untracked changes.

## Locked design rules

See `docs/design-rules.md` (or ask project lead) before touching schema. Key ones:
- Measurement values are stored as separate `value` (numeric) + `unit` (text/enum) columns — never concatenated strings like `"2 L/ha"`.
- System-generated IDs (farmer_code, plot_id, trial_id) cannot duplicate by design — no duplicate-check UI needed for those.
- `status` changes to `inactive` must always set `date_deactivated` in the same operation.
