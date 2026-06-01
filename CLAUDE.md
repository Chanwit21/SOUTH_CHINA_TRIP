# CLAUDE.md — South China Trip Repository

This file guides AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

This repository documents a trip to South China. It serves as a centralized place for itineraries, travel notes, accommodation details, budget tracking, points of interest, logistics, and any supporting data or assets.

**Repository:** `chanwit21/south_china_trip`
**Primary branch:** `main`

---

## Repository Structure (Planned)

```
SOUTH_CHINA_TRIP/
├── CLAUDE.md               # This file
├── README.md               # Human-facing project overview
├── itinerary/              # Day-by-day travel plans
│   ├── overview.md         # High-level trip schedule
│   └── day-XX.md           # Per-day detailed plans
├── destinations/           # Notes per city or location
│   └── <city-name>.md
├── accommodation/          # Hotel / hostel details
│   └── <city-name>.md
├── transport/              # Flights, trains, buses, visa logistics
│   └── *.md
├── budget/                 # Cost tracking and estimates
│   └── budget.md
├── packing/                # Packing lists and gear notes
│   └── packing-list.md
├── photos/                 # Images and maps (binary assets)
└── resources/              # Useful links, offline maps, emergency contacts
    └── contacts.md
```

Adapt this structure freely as the trip content grows.

---

## Content Conventions

### Markdown Style
- All prose documents use **Markdown** (`.md`).
- Headings: use `#` for document title, `##` for sections, `###` for subsections. Do not skip levels.
- Dates: use `YYYY-MM-DD` format throughout (e.g. `2026-06-15`).
- Currency: note the currency code explicitly (CNY, THB, USD) whenever quoting prices.
- Time: use 24-hour format (`14:30`), note the timezone when relevant (e.g. `CST (UTC+8)`).
- Lists over prose for schedules, packing items, and contacts — easier to scan.
- Keep line lengths under 100 characters for readable diffs.

### File Naming
- Lowercase, hyphen-separated: `day-01.md`, `guangzhou-notes.md`.
- Day files zero-padded: `day-01`, `day-02`, … `day-14`.
- No spaces or special characters in file or directory names.

### Commit Messages
- Imperative mood, present tense: `Add day-3 itinerary for Guilin`, `Fix hotel address for Guangzhou`.
- Keep the subject line under 72 characters.
- Reference a location or topic in the subject where possible.

---

## Development Workflow

### Branching
- `main` is the stable, reviewed branch.
- Feature branches: `<topic>/<short-description>` (e.g. `itinerary/add-shenzhen-day`).
- AI assistant branches: `claude/<slug>` (e.g. `claude/claude-md-docs-dmqWm`).
- Merge to `main` via pull request; do not force-push to `main`.

### Making Changes
1. Create or switch to a feature branch.
2. Edit or add Markdown files following the conventions above.
3. Commit with a clear message (see above).
4. Push and open a PR if review is needed; otherwise merge directly for minor fixes.

### Pushing
```bash
git push -u origin <branch-name>
```

Retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s) on network failures.

---

## AI Assistant Guidelines

### What to Do
- Follow the file-naming and Markdown conventions above.
- When adding new content (destinations, days, budget rows), place it in the correct directory.
- Keep commits atomic: one logical change per commit.
- Never commit binary files (photos, PDFs) unless the user explicitly asks.
- Prefer editing existing files over creating new ones when updating content.
- Ask before restructuring the directory layout significantly.

### What Not to Do
- Do not invent travel details, prices, or addresses — only record information provided by the user or verified sources.
- Do not push to `main` directly without user approval.
- Do not add `.env` files, credentials, or personal identity information (passport numbers, etc.) to the repository.
- Do not create pull requests unless explicitly asked.

### Sensitive Information
This repository may contain personally identifiable travel information (names, hotel bookings, flight numbers). Do not share or log content from this repository outside the session context.

---

## Key Locations Reference

South China commonly visited on this type of trip includes:

| City | Province | Notes |
|------|----------|-------|
| Guangzhou | Guangdong | Major hub, Cantonese cuisine, Guangzhou South HSR station |
| Shenzhen | Guangdong | Tech hub, border with Hong Kong |
| Guilin | Guangxi | Li River, karst landscape |
| Yangshuo | Guangxi | Cycling, countryside near Guilin |
| Zhangjiajie | Hunan | Avatar mountains, glass bridge |
| Chengdu | Sichuan | Giant pandas, Sichuan food (adjacent region, often combined) |
| Hong Kong | SAR | Separate entry requirements for some nationalities |

Update this table as destinations are confirmed.

---

## Useful Commands

```bash
# List all markdown documents
find . -name "*.md" | sort

# Word count across all docs
find . -name "*.md" -exec wc -w {} + | sort -n

# Check for broken relative links (requires markdown-link-check)
find . -name "*.md" | xargs markdown-link-check

# View git log
git log --oneline --graph
```

---

## Contact / Ownership

- **Repository owner:** chanwit21
- **Email:** bom.suthi@gmail.com
