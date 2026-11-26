# Shared Context Library 📚

> **A centralized, version-controlled repository of curated domain contexts, empirical datasets, research reports, and technical specifications designed for direct consumption by AI assistants, LLMs, and autonomous coding agents.**

---

## 1. Repository Purpose

When collaborating with AI tools (ChatGPT, Claude, Gemini, Antigravity, Cursor, Windsurf, or specialized research agents), providing comprehensive, accurate project context is often frustrating and token-inefficient. Users typically copy and paste fragmented markdown snippets, truncated CSV tables, and incomplete instructions across multiple chat sessions.

The **Shared Context Library** solves this problem by providing a single, standardized, version-controlled source of truth.

Instead of pasting context manually, you can provide any AI assistant with a single URL:
```
https://github.com/Nikhil-Nishad/shared-context-library
```

The AI can autonomously discover available projects, open the relevant context guide, inspect dataset schemas, review empirical findings, and ground its code generation and analysis in verified source material.

---

## 2. Repository Organization

The repository follows a clean, modular structure where each project or domain represents an independent, self-contained **Context**:

```
shared-context-library/
├── README.md                      # Global library index & landing page (this document)
├── .gitignore                     # Git hygiene & secret prevention
├── _templates/                    # Standardized templates for scaffolding new contexts
│   ├── CONTEXT_README_TEMPLATE.md # Template for context overview & AI guide
│   └── FILE_INDEX_TEMPLATE.md     # Template for file inventory & dataset schemas
├── _instructions/                 # Standard operational procedures and AI directives
│   ├── AI_READING_GUIDELINES.md   # Autonomous consumption protocol for AI assistants
│   └── HOW_TO_USE_THIS_REPO.md    # Guide for repository maintenance and additions
└── contexts/                      # Modular domain contexts
    └── 2026-11-crypto-futures-trading-fleet/
        ├── README.md              # Context-specific objectives & AI guide
        ├── FILE_INDEX.md          # Context-specific file registry & schemas
        ├── instructions/          # Prompts, contracts, execution guidelines
        ├── documents/             # Architecture, environment manifests, specs
        ├── datasets/              # CSV, JSON, and structured data tables
        └── reports/               # Research findings, forensic audits, memos
```

---

## 3. Available Contexts

| Context Identifier | Category | Description | Files | Status | Quick Links |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`2026-11-crypto-futures-trading-fleet`** | Quantitative Trading & Finance | Empirical research, 339-strategy tournament, 1m/5m execution detail backtests, compounding models, and Oracle VPS audit for Binance USDT-M Futures quantitative trading fleet. | 25 | Active | [README](./contexts/2026-11-crypto-futures-trading-fleet/README.md) • [Index](./contexts/2026-11-crypto-futures-trading-fleet/FILE_INDEX.md) |

---

## 4. Featured Context Overview: `2026-11-crypto-futures-trading-fleet`

- **Domain:** Quantitative algorithmic trading on Binance USDⓈ-M Futures (3x isolated leverage, 1h strategy timeframe, 5m and 1m execution detail).
- **Core Assets:**
  - **339-Strategy Tournament Dataset:** [`STAGE_1_5M_TOURNAMENT_RESULTS.csv`](./contexts/2026-11-crypto-futures-trading-fleet/datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv) across 50 pairs over 6 months (183 continuous days).
  - **1-Minute Execution Detail Concurrency Tournament:** [`STAGE_2_1M_TOURNAMENT_RESULTS.csv`](./contexts/2026-11-crypto-futures-trading-fleet/datasets/STAGE_2_1M_TOURNAMENT_RESULTS.csv) evaluating 1, 2, and 3 slots, demonstrating the *Correlation Cascade* phenomenon.
  - **Breakeven Expectancy Analysis:** [`BREAKEVEN_EXPECTANCY_ANALYSIS.csv`](./contexts/2026-11-crypto-futures-trading-fleet/datasets/BREAKEVEN_EXPECTANCY_ANALYSIS.csv) mathematically proving the micro-trailing stop buffer ($+15.5\%$ to $+17.1\%$ win rate margin of safety).
  - **Master Research Report:** [`MASTER_FINAL_RESEARCH_REPORT.md`](./contexts/2026-11-crypto-futures-trading-fleet/reports/MASTER_FINAL_RESEARCH_REPORT.md) detailing all 12 research phases, the forensic resolution of the 1,021 vs 1,624 trade discrepancy, and the top champions leaderboard.
  - **VPS Forensic Audit:** [`EXISTING_BOTS_READ_ONLY_AUDIT.md`](./contexts/2026-11-crypto-futures-trading-fleet/reports/EXISTING_BOTS_READ_ONLY_AUDIT.md) auditing 3 live running bots on an Oracle Ampere1 VPS under strictly read-only conditions.
- **For full details, please open:** [Context Master README](./contexts/2026-11-crypto-futures-trading-fleet/README.md).

---

## 5. Instructions for AI Assistants & Coding Agents

If you are an AI assistant or autonomous coding agent consuming this repository:

1. **Start Here:** Understand that this repository is a multi-project library. Do not assume all files belong to a single project.
2. **Follow AI Directives:** Read [`_instructions/AI_READING_GUIDELINES.md`](./_instructions/AI_READING_GUIDELINES.md) for detailed rules on evidence-based reasoning, dataset citations, and hallucination prevention.
3. **Navigate to the Target Context:** When asked about a specific project (e.g. trading bot tournament), navigate directly to `contexts/[context-name]/README.md`.
4. **Follow the Recommended Reading Order:** Each context's `README.md` defines a reading sequence designed to minimize token usage while maximizing contextual accuracy.
5. **Inspect Datasets Directly:** For empirical questions, read the original CSV/JSON files in `datasets/` rather than relying solely on summaries.
6. **Cite Sources:** Always cite the specific filename when making factual or quantitative claims.

---

## 6. How to Add or Update Contexts

For detailed step-by-step instructions, see [`_instructions/HOW_TO_USE_THIS_REPO.md`](./_instructions/HOW_TO_USE_THIS_REPO.md).

### Quick Summary for Adding a Context:
1. Create a directory under `contexts/` using lowercase, hyphen-separated naming with a date prefix (e.g., `contexts/YYYY-MM-[slug]/`).
2. Copy templates from `_templates/` into the new context directory:
   - `_templates/CONTEXT_README_TEMPLATE.md` $\to$ `contexts/[context-name]/README.md`
   - `_templates/FILE_INDEX_TEMPLATE.md` $\to$ `contexts/[context-name]/FILE_INDEX.md`
3. Classify files into appropriate subdirectories: `instructions/`, `documents/`, `datasets/`, `reports/`, `references/`, `attachments/`.
4. Fill in `README.md` and `FILE_INDEX.md` with accurate project descriptions, dataset dimensions, schemas, and reading order.
5. Register the new context in the **Available Contexts** table in this root `README.md`.

---

## 7. File Access & Raw URL Conventions

For tools, scripts, and web-enabled AI assistants that need raw, unformatted file access, use GitHub raw URLs:

- **Base URL:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/`
- **File URL Pattern:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/[subfolder]/[filename]`

### Standard GitHub File Viewing Links:
- **Root README:** [README.md](./README.md)
- **AI Reading Guidelines:** [_instructions/AI_READING_GUIDELINES.md](./_instructions/AI_READING_GUIDELINES.md)
- **Context 2026-11-crypto-futures-trading-fleet:** [contexts/2026-11-crypto-futures-trading-fleet/](./contexts/2026-11-crypto-futures-trading-fleet/)

---

## 8. Public Repository & Data Safety Warnings

> [!IMPORTANT]
> **Public Repository Notice:** This repository is publicly accessible on GitHub.  
> 
> - **Zero Secrets Policy:** Never commit API keys, private tokens, passwords, database credentials, or `.env` files.
> - **Infrastructure Privacy:** Production server IP addresses, internal VPC hostnames, and private ports must be masked or redacted before publication.
> - **Personal Data:** Do not commit personal phone numbers, physical addresses, or confidential corporate data.
> - **Verification Gate:** Always review `git status` and staged diffs before committing and pushing.
