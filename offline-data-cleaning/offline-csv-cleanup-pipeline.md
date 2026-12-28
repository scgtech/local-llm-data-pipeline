# Offline CSV Data-Cleaning Pipeline (Dual-Rig Local LLM + Deterministic Python)

## Objective
Validate a privacy-first, offline workflow that parses messy, unstructured invoice entries into standardized, audit-ready CSV data—without sending records to third-party cloud APIs.

- **Orchestrator / Client:** OptiPlex 990 (Phoenix Server - Lubuntu)
- **Inference Server:** Dell Precision T5810 (`http://<T5810-IP>:1234/v1/chat/completions`, `qwen/qwen3-8b` via LM Studio Vulkan)
- **Output Tooling:** Python 3 standard library (`json`, `urllib.request`, `re`, `csv`) + LibreOffice Calc

## Test Input (`~/data_cleaning/01_inbox/messy_invoices.csv`)
Created a 5-row messy CSV containing inconsistent delimiters, date formats, and vendor casing, plus two intentional data-hygiene defects:
- **Row 4 (Invoice `1045`):** Arithmetic mismatch (`subtotal: 300.00`, `tax: 18.00`, `total: 320.00` — true sum is `318.00`).
- **Row 5 (Invoice `1046`):** Missing tax and total values.

## Key Engineering Lessons Learned
1. **Thinking-Mode Latency:** By default, `qwen/qwen3-8b` generates an internal `<think>...</think>` reasoning block before replying, causing requests on an RX 570 (Vulkan) to take 30–90+ seconds. Adding `/no_think` to the system prompt cut latency significantly.
2. **Never Trust an LLM for Arithmetic:** With `/no_think` enabled, the model extracted every field accurately but hallucinated `"math_ok": true` on Invoice `1045` (`300.00 + 18.00 = 320.00`).

## Solution: Hybrid LLM + Deterministic Verification
Split the workload by strength:
1. **Local LLM (`qwen/qwen3-8b`):** Handles messy text extraction and formatting (digits-only `invoice_id`, Title Case `vendor`, ISO `YYYY-MM-DD` dates, numeric values or `null`).
2. **Deterministic Python Check:** Strips any `<think>` tags or Markdown fences, parses the JSON array, and verifies `round(sub + tax, 2) == round(tot, 2)` and missing-field checks directly in code.
3. **Structured Output:** Writes the verified result to `~/data_cleaning/02_cleaned/clean_invoices.csv` for filtering and review in LibreOffice Calc.

## Verified Output Summary
| Invoice ID | Vendor | Date | Subtotal | Tax | Total | `math_ok` | Flag |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `1042` | Acme Corp | `2026-12-03` | 1200 | 72 | 1272 | `True` | — |
| `1043` | Beta Supply | `2026-12-04` | 450.5 | 27.03 | 477.53 | `True` | — |
| `1044` | Gamma Llc | `2026-12-05` | 890 | 53.4 | 943.4 | `True` | — |
| `1045` | Acme Corp | `2026-12-06` | 300 | 18 | 320 | `False` | `Math mismatch: 300.00 + 18.00 = 318.00, not 320.00` |
| `1046` | Beta Supply | `2026-12-07` | 150 | `None` | `None` | `False` | `Missing subtotal, tax, or total` 
