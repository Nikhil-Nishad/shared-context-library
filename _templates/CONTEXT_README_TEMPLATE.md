# [Context Name]: Context Overview & AI Guide

> **Context Identifier:** `YYYY-MM-[context-name]`  
> **Domain / Category:** [Software Development | Financial Research | Website Redesign | Career Preparation | Business Analysis | Technical Docs]  
> **Status:** [Active | Reference | Completed | Deprecated]  
> **Primary Audience:** AI Coding Assistants, LLMs, Research Agents, Human Collaborators  

---

## 1. Context Overview

### A. What This Context Is About
[Provide a clear, high-level summary of this specific project, research initiative, or operational workflow. Describe the problem domain, the system under study, and the key assets preserved here.]

### B. Purpose & Business/Technical Goals
- **Core Purpose:** [Why this context was created and preserved.]
- **Business / Research Goal:** [What success looks like, e.g., +100k% compounding backtests, redesigned landing page, audited microservice.]
- **Key Deliverables:** [Summary of reports, datasets, code, or documentation produced.]

### C. Background & Problem Statement
[Explain the history, prior discrepancies, business challenges, or experimental questions that led to this work. What specific problem does this context address or solve?]

---

## 2. Objectives & AI Assistant Mission

### A. What the User is Trying to Achieve
[Describe the user's ultimate goal with this context, e.g., paper-trading execution, code refactoring, report synthesis, strategy optimization.]

### B. Expected AI Assistant Behavior
When an AI assistant is loaded with this context, it must:
1. **Understand Constraints:** Adhere strictly to the operational, risk, or architectural parameters documented in `instructions/`.
2. **Ground Analysis in Data:** Cite exact values from `datasets/` rather than inferring or generalizing performance.
3. **Trace Dependencies:** Cross-reference research findings in `reports/` with specifications in `documents/`.
4. **Distinguish Verified Facts from Hypotheses:** Respect the boundary between audited production metrics and simulated backtest results.
5. **Never Hallucinate:** If data or parameters are missing, state the gap clearly instead of fabricating values.

### C. Critical Constraints & Rules
- **Constraint 1:** [e.g., Leverage cap, API rate limits, budget boundaries, Python version requirements]
- **Constraint 2:** [e.g., Isolated margin execution, no multi-slot concurrency without correlation audit]
- **Constraint 3:** [e.g., Zero disruption to running production services or processes]

---

## 3. Directory Structure & Available Files

```
contexts/[context-name]/
├── README.md                      # This comprehensive guide
├── FILE_INDEX.md                  # Detailed file-by-file registry & dataset schemas
├── instructions/                  # Prompts, execution contracts, run scripts, configuration rules
│   └── ...
├── documents/                     # Specifications, architecture docs, environment manifests
│   └── ...
├── datasets/                      # Structured CSV, JSON, Parquet datasets & backtest records
│   └── ...
├── reports/                       # Formal research findings, audits, forensic reconciliations
│   └── ...
├── references/                    # Supporting academic papers, API references, upstream links (if any)
└── attachments/                   # Diagrams, screenshots, charts, binary assets (if any)
```

---

## 4. Recommended Reading Order for AI Agents

To minimize token consumption and build optimal hierarchical understanding, read files in this exact sequence:

1. **Orientation:** [`README.md`](./README.md) *(this document)* — Establish domain boundaries, core objectives, and operating constraints.
2. **Inventory & Schema:** [`FILE_INDEX.md`](./FILE_INDEX.md) — Inspect available assets, row/column counts, and data schemas before inspecting raw files.
3. **Execution Rules & Contracts:** [`instructions/`](./instructions/) — Read the foundational prompt, execution constraints, or configuration explanations.
4. **Primary Reports & Findings:** [`reports/`](./reports/) — Review final research reports, validation summaries, or system audits.
5. **Empirical Datasets:** [`datasets/`](./datasets/) — Inspect the primary CSV/JSON datasets to verify findings or answer user queries.
6. **Technical Environment & Specs:** [`documents/`](./documents/) — Examine dependencies, manifests, and specifications when technical execution or reproduction is required.

---

## 5. Important Notes, Assumptions & Known Limitations

- **Audited Scope vs. Unaudited Slices:** [Document which parts of the data are forensically verified vs. exploratory.]
- **Assumptions:** [Document key modeling assumptions, e.g., fees, slippage, latency, market conditions.]
- **Known Limitations:** [Document any edge cases, missing data periods, or unmodeled factors.]
- **Version Differences:** [Document historical evolution, deprecated naming, or parameter shifts.]
- **Dependencies:** [List external dependencies, upstream repositories, or runtime packages.]

---

## 6. Direct File Links & Raw GitHub URLs

| Component | Relative Local Link | Raw GitHub Link |
| :--- | :--- | :--- |
| **Context Index** | [FILE_INDEX.md](./FILE_INDEX.md) | `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/FILE_INDEX.md` |
| **Instructions** | [instructions/](./instructions/) | `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/instructions/` |
| **Documents** | [documents/](./documents/) | `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/documents/` |
| **Datasets** | [datasets/](./datasets/) | `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/datasets/` |
| **Reports** | [reports/](./reports/) | `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/reports/` |
