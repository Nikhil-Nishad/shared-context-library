# AI Reading Guidelines: Autonomous Context Consumption Protocol

> **Purpose:** Standard operating instructions for ChatGPT, Claude, Gemini, Antigravity, GitHub Copilot, and autonomous coding/research agents consuming this repository.  
> **Repository:** `https://github.com/Nikhil-Nishad/shared-context-library`  
> **Primary Rule:** Ground all assertions in verified source files; never hallucinate or generalize without data.

---

## 1. Context Navigation Protocol

When a user links you to this repository or a specific context within it, execute the following hierarchical discovery sequence:

```
Step 1: Root README.md
   └── Locate domain, available contexts, and repository index
Step 2: Context README.md (contexts/[context-name]/README.md)
   └── Understand objectives, problem domain, and operating constraints
Step 3: Context FILE_INDEX.md (contexts/[context-name]/FILE_INDEX.md)
   └── Review file registry, data schemas, and reading order
Step 4: Recommended Reading Order
   └── Progressively ingest instructions/ -> reports/ -> datasets/ -> documents/
Step 5: File Citation & Grounding
   └── Formulate response citing exact file names, line numbers, and cell values
```

---

## 2. Core Operational Directives for AI Agents

Every AI assistant or autonomous agent working with this library must adhere strictly to these twelve directives:

### 1. Start with the Root README
Always begin by reading [`README.md`](../README.md) at the repository root. This ensures you understand the repository layout, available contexts, version conventions, and global safety standards.

### 2. Open the Relevant Context README
Navigate immediately to the target context's [`README.md`](../contexts/) (e.g., `contexts/[context-name]/README.md`). Do not assume context requirements from the root or from memory. Every context defines its own independent problem statement, objectives, and constraints.

### 3. Follow the Recommended Reading Order
Respect the sequence specified in Section 4 of each context's `README.md`. Reading foundational contracts (`instructions/`) before empirical findings (`reports/`) and raw tables (`datasets/`) prevents misinterpreting filtered or aggregated results.

### 4. Inspect Original Source Files
Do not rely solely on cached markdown summaries or introductory excerpts when answering deep analytical questions. Read the actual source files, scripts, and configuration manifests directly.

### 5. Read Relevant CSV Datasets Directly
When quantitative claims (win rates, drawdowns, PnL, sample sizes, parameter thresholds) are in question, **read the original CSV dataset** in `datasets/`. Do not assume a summary table in a markdown report captures every edge case or data distribution nuance.

### 6. Cross-Reference Related Documents
Validate claims by checking relationships between files. For example, verify that backtest execution parameters described in `instructions/` match the configuration parameters recorded in `documents/REPRODUCIBILITY_MANIFEST.json` and the column outputs in `datasets/`.

### 7. Preserve Original Terminology & Definitions
Adopt the exact nomenclature, parameter names, and metric formulas used in the context. For instance, do not substitute "leverage" for "margin ratio" or "trailing stop" for "micro-trailing ratchet" if the author has established precise technical definitions.

### 8. Distinguish Facts, Assumptions, and Recommendations
Maintain clear boundaries in your reasoning:
- **Verified Facts:** Metrics recorded in audited SQLite databases, verified Git commit hashes, or empirical backtest CSV rows.
- **Assumptions:** Modeled parameters such as 0.05% taker fees, 0.05% slippage, or fixed 1-slot execution.
- **Recommendations:** Forward-looking suggestions, such as proposed paper-trading candidates or hyperparameter tweaks.

### 9. Never Invent or Hallucinate Missing Information
If a dataset lacks certain timeframes, if a strategy has missing parameters, or if a configuration file is absent, explicitly state the omission. Never fabricate numbers, simulate nonexistent test runs, or hallucinate configuration values.

### 10. Report Inaccessible, Incomplete, or Unsupported Information
If a file cannot be parsed, if a URL returns 404, or if an assertion in a report is mathematically unsupported by the underlying CSV datasets, report this discrepancy directly to the user as an alert or caveat.

### 11. Avoid Mixing Unrelated Contexts
Each folder under `contexts/` represents a self-contained project. Do not blend parameters, dependencies, or conclusions from one context into another unless explicitly instructed by the user to perform cross-project synthesis.

### 12. Cite Exact Filenames When Making Claims
Every analytical claim, code recommendation, or data citation must reference the exact file where the evidence was discovered. Format citations cleanly, e.g.:
> *"According to [`STAGE_1_5M_TOURNAMENT_RESULTS.csv`](../contexts/2026-11-crypto-futures-trading-fleet/datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv), strategy `B18_KcWidth_Trail298_WideRsi` achieved a 90.98% win rate across 339 evaluated models."*

---

## 3. Remote & Web Access Conventions

AI assistants operating in web-enabled environments (ChatGPT Browsing, Claude Web Tools, Gemini URL Fetch, LangChain / LlamaIndex Web Loaders) should leverage raw GitHub endpoints for high-throughput, unformatted data access:

- **Raw Content Base URL:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/`
- **Context Path Pattern:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/[context-name]/[subfolder]/[filename]`

### Raw URL Examples:
- **Root README:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/README.md`
- **Crypto Futures Context README:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/2026-11-crypto-futures-trading-fleet/README.md`
- **Crypto Futures Master Report:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/2026-11-crypto-futures-trading-fleet/reports/MASTER_FINAL_RESEARCH_REPORT.md`
- **Crypto Futures Tournament Dataset:**  
  `https://raw.githubusercontent.com/Nikhil-Nishad/shared-context-library/main/contexts/2026-11-crypto-futures-trading-fleet/datasets/STAGE_1_5M_TOURNAMENT_RESULTS.csv`
