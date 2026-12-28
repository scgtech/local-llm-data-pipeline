# local-llm-data-pipeline
This project showcases data hygiene, privacy-first local processing, and AI verification

# Offline Invoice Data-Cleaning Pipeline (Local LLM + Deterministic Audit)

A privacy-first, zero-dependency batch workflow that cleans messy CSV invoice data over a private LAN using a local LLM (`qwen/qwen3-8b`), verifies every total with deterministic Python math, and outputs audit-ready CSVs for LibreOffice Calc review.

## Why Offline + Hybrid Verification?
- **Data privacy:** Sensitive invoice records never leave the local network—no cloud APIs or third-party uploads.
- **Don't trust LLMs with math:** Early testing showed `qwen/qwen3-8b` excels at parsing messy text into structured JSON, but can silently miss basic arithmetic (e.g., failing to flag `300 + 18 != 320` on Invoice 1045). Python handles all arithmetic and required-field checks deterministically.
- **Audit trail:** Original inputs are moved to `03_archive/` with the exact same timestamp as the cleaned output in `02_cleaned/`, preventing duplicate runs and preserving source records.

## Architecture (Dual-Rig Home Lab)
1. **Orchestrator (`OptiPlex 990` / Lubuntu):** Watches `~/data_cleaning/01_inbox/`, runs `clean_batch.py` (standard library Python only), performs math verification, writes outputs to `02_cleaned/`, and archives raw files to `03_archive/`.
2. **Inference Node (`Dell Precision T5810` / Windows 11, RX 570 8GB):** Serves `qwen/qwen3-8b` via LM Studio (Vulkan backend) on `http://<T5810-IP>:1234`. Uses `/no_think` prompting to cut latency during batch extraction.
3. **Human Review (`LibreOffice Calc`):** Cleaned CSVs are reviewed with AutoFilter, a secondary spreadsheet check formula, and Pivot Tables summarizing `OK` vs. `FLAGGED` rows.

## Quick Start

1. Start LM Studio's local server on your inference node (`http://<T5810-IP>:1234`) with `qwen/qwen3-8b` loaded.
2. Place one or more raw CSV files in `~/data_cleaning/01_inbox/`.
3. Export your inference node's LAN IP and run the batch script:

```bash
export T5810_IP="<T5810-IP>"
python3 clean_batch.py
