# How to Use & Maintain This Shared Context Library

> **Repository:** `https://github.com/Nikhil-Nishad/shared-context-library`  
> **Maintainer:** Nikhil Nishad  
> **Audience:** Repository Owner, AI Agents, Collaborators  

---

## 1. Introduction & Core Concept

The **Shared Context Library** is your centralized, version-controlled knowledge repository designed to bridge human domain knowledge and AI agents. Instead of manually copying and pasting lengthy prompt contexts, fragmented CSV tables, and disconnected reports into chat sessions, you provide an AI assistant with a single URL:

```
https://github.com/Nikhil-Nishad/shared-context-library
```

The AI reads the root [`README.md`](../README.md), follows the [`_instructions/AI_READING_GUIDELINES.md`](./AI_READING_GUIDELINES.md), navigates to the relevant context folder, and self-onboards into the project.

---

## 2. Repository Architecture Overview

```
shared-context-library/
├── README.md                      # Global library index & landing page
├── .gitignore                     # Git hygiene & secret prevention
├── _templates/                    # Standardized templates for new contexts
│   ├── CONTEXT_README_TEMPLATE.md # Template for context overview & AI guide
│   └── FILE_INDEX_TEMPLATE.md     # Template for file inventory & schemas
├── _instructions/                 # Meta-guidelines and operational workflows
│   ├── AI_READING_GUIDELINES.md   # Autonomous ingestion protocol for AI agents
│   └── HOW_TO_USE_THIS_REPO.md    # This operations guide
└── contexts/                      # Modular project contexts
    ├── [context-1]/
    │   ├── README.md              # Context-specific objectives & AI guide
    │   ├── FILE_INDEX.md          # Context-specific file registry & schemas
    │   ├── instructions/          # Prompts, contracts, execution guidelines
    │   ├── documents/             # Architecture, environment manifests, specs
    │   ├── datasets/              # CSV, JSON, and structured data tables
    │   └── reports/               # Research findings, forensic audits, memos
    └── [context-2]/
        └── ...
```

---

## 3. How to Share Contexts with AI Tools

### A. Sharing an Entire Project Context
Provide the AI tool (ChatGPT, Claude, Gemini, Antigravity, Cursor, Windsurf) with the direct link to the context's `README.md`:
```
Please read my project context at:
https://github.com/Nikhil-Nishad/shared-context-library/blob/main/contexts/2026-11-crypto-futures-trading-fleet/README.md

Follow the recommended reading order in the document and let me know when you are ready.
```

### B. Sharing a Specific Dataset for Analysis
Provide the raw GitHub URL for zero-overhead, clean data ingestion:
```
Analyze this backtest tournament dataset:
https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/2026-11-crypto-futures-trading-fleet/datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv
```

---

## 4. How to Add a New Context (Step-by-Step)

When completing a new project, research cycle, or strategy tournament, add it to this repository using the following standardized workflow:

### Step 1: Create the Context Directory
Choose a descriptive, lowercase, hyphen-separated name with a date prefix (`YYYY-MM-[slug]`):
```bash
mkdir -p contexts/2026-12-trading-ml-models/{instructions,documents,datasets,reports}
```
*(Only create subfolders that will actually contain files; do not leave empty directories).*

### Step 2: Initialize Documentation from Templates
Copy the templates from `_templates/` into the new context root:
```bash
cp _templates/CONTEXT_README_TEMPLATE.md contexts/2026-12-trading-ml-models/README.md
cp _templates/FILE_INDEX_TEMPLATE.md contexts/2026-12-trading-ml-models/FILE_INDEX.md
```

### Step 3: Classify and Place Your Files
Follow the intelligent classification rules:
- `instructions/`: Master prompts, execution contracts, run scripts, configuration rules.
- `documents/`: Specifications, environment manifests (`REPRODUCIBILITY_MANIFEST.json`), dependency files.
- `datasets/`: Clean CSV tables, structured JSON datasets.
- `reports/`: Research reports, audit ledgers, validation summaries.
- `references/`: Upstream links, external literature, whitepapers (if applicable).
- `attachments/`: Charts, diagrams, images (if applicable).

### Step 4: Populate `README.md` and `FILE_INDEX.md`
- Fill out the Context Overview, Objectives, Constraints, and Recommended Reading Order in `README.md`.
- Document every file in `FILE_INDEX.md`, detailing row/column counts, schemas, and importance tiers.

### Step 5: Update the Global Root `README.md`
Add a new row to the **Available Contexts** table in the root `README.md` linking to your new context.

### Step 6: Validate and Push
```bash
git add contexts/2026-12-trading-ml-models README.md
git commit -m "feat(contexts): add 2026-12-trading-ml-models context"
git push origin main
```

---

## 5. How to Update an Existing Context

When new data or reports are generated for an existing context:

1. **Add or replace files** in the appropriate subfolder (`datasets/`, `reports/`, etc.).
2. **Update `FILE_INDEX.md`**: Update dimensions, row counts, and descriptions.
3. **Update `README.md`**: Note version changes or new findings under Section 5 ("Important Notes").
4. **Commit with clear messaging**:
   ```bash
   git commit -m "docs(2026-11-crypto-futures): add walk-forward Q4 results"
   git push origin main
   ```

---

## 6. How to Deprecate or Archive a Context

If a context becomes obsolete or superseded by newer research:
1. Do not silently delete historical research.
2. Update the status badge in the context's `README.md` to `[Deprecated / Archived]`.
3. Add a warning alert at the top of the context `README.md` directing users to the successor context.
4. Update the root `README.md` status table accordingly.

---

## 7. Security & Confidentiality Rules (Public Repo Safeguards)

Because this repository is public, **never upload sensitive information**:

1. **API Keys & Secrets:** Check all configs and scripts for exchange API keys, private tokens, passwords, and `.env` files.
2. **Internal Network / VPS IP Addresses:** Mask or redact live production IP addresses (e.g., replace `161.118.xxx.xxx` with `[REDACTED_VPS_IP]`).
3. **Database Credentials:** Strip SQLite paths containing sensitive usernames or database passwords.
4. **Personal Information (PII):** Ensure personal phone numbers, physical addresses, and private emails are excluded.
5. **Always Run Pre-Commit Checks:** Inspect `git status` and `git diff --staged` before pushing.
