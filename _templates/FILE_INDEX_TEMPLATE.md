# File Index: [Context Name]

> **Context Identifier:** `YYYY-MM-[context-name]`  
> **Total Files Documented:** [X]  
> **Last Updated:** YYYY-MM-DD  

---

## 1. Master File Registry

| File | Type | Description | Importance | Reading Order |
| :--- | :---: | :--- | :---: | :---: |
| [`instructions/example_contract.md`](./instructions/example_contract.md) | Instruction | Execution parameters, risk constraints, and configuration contract | Critical | 1 |
| [`reports/example_report.md`](./reports/example_report.md) | Report | Executive summary of research findings and forensic validation | Critical | 2 |
| [`datasets/example_results.csv`](./datasets/example_results.csv) | Dataset | Empirical results from multi-asset testing | High | 3 |
| [`documents/example_manifest.json`](./documents/example_manifest.json) | Document | Environment specifications, runtime versions, and checksums | Medium | 4 |

*Importance tiers: `Critical` (must read to understand context), `High` (essential for technical/quantitative queries), `Medium` (reference for reproduction/environment), `Low` (supplementary).*

---

## 2. Dataset Documentation & Schemas

### Dataset: `datasets/[dataset_name].csv`
- **File Path:** [`datasets/[dataset_name].csv`](./datasets/[dataset_name].csv)
- **Format:** Comma-Separated Values (UTF-8)
- **Dimensions:** [Rows] rows × [Columns] columns
- **Purpose & Scope:** [What this dataset represents, time period covered, entity universe.]
- **Data Limitations & Known Biases:** [Missing data, surviving bias, execution friction assumptions.]

#### Column Dictionary
| Column Name | Data Type | Description | Example Value |
| :--- | :---: | :--- | :--- |
| `id` | String | Unique identifier for the strategy/record | `Strategy_001` |
| `metric_win_rate` | Float | Percentage of winning outcomes (0.0–100.0) | `92.40` |
| `net_profit` | Float | Net profit generated in base currency | `262.42` |
| `max_drawdown` | Float | Peak-to-trough equity reduction percentage | `6.22` |

---

## 3. Documents & Specifications Inventory

### Document: `documents/[document_name].md`
- **File Path:** [`documents/[document_name].md`](./documents/[document_name].md)
- **Format:** Markdown / JSON / YAML
- **Summary:** [2–3 sentence overview of document purpose and scope.]
- **Key Information Contained:**
  - Architecture specifications
  - Parameter definitions
  - Upstream dependencies

---

## 4. Instructions & Execution Guidance Inventory

### Instruction: `instructions/[instruction_name].md`
- **File Path:** [`instructions/[instruction_name].md`](./instructions/[instruction_name].md)
- **Role:** Prompt / Operational Contract / Run Script
- **Summary:** [Summary of rules, constraints, CLI commands, or prompts.]

---

## 5. Reports & Audit Inventory

### Report: `reports/[report_name].md`
- **File Path:** [`reports/[report_name].md`](./reports/[report_name].md)
- **Lead Author / Audit Source:** [Author / Agent / System]
- **Key Findings:**
  1. [Key finding 1]
  2. [Key finding 2]
  3. [Key finding 3]
