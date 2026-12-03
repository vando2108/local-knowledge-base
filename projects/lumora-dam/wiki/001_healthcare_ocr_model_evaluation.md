---
project: lumora-dam
type: wiki
status: active
created: 2026-12-03
updated: 2026-12-03
tags:
  - proj/lumora-dam
  - type/wiki
  - status/active
aliases:
  - Healthcare OCR Benchmark
  - Worker OCR Model Evaluation
sources: []
---

# Healthcare Report OCR Model Evaluation

> Local evaluation and real-document benchmark of lightweight open-source OCR models for `lumora-dam`'s planned background worker (`bins/worker`), tested against a real bilingual Vietnamese/English hospital biochemistry report (patient PII redacted).

## Key Takeaways

- **Table/column preservation is mandatory for clinical reports**: Plain text-only OCR flattens multi-column lab tables and drops decimal points, producing clinically unsafe 10x–100x errors.
- **`GLM-OCR` (~0.9B, MIT, ~2.7 GB in Ollama)** won overall on structure and clinical accuracy: **21/21 lab values (100%)**, **21/21 units & numeric reference ranges (100%)**, exact 5-column HTML `<table>` alignment (`Table Recognition:` prompt), and complete immunity to overlapping red hospital stamps and diagonal watermarks. Trade-offs: minor Vietnamese stacked-diacritic quirks (`Nữ` → `Núr`, `mẫu` → `m#u`, `Định lượng` → `Dinh luồng`, bold uppercase patient name diacritics) and slower full-page inference (~60–73s eval on Apple Silicon 16 GB).
- **`RapidOCR` (`PP-OCRv6` small ONNX, ~30 MB)** won pure-CPU speed and auditability: **3.4s on CPU**, **21/21 lab values (100%)** at `0.999–1.000` confidence with exact `[x, y]` bounding boxes. However, neither its default (`ch`) nor European `latin` (`PP-OCRv5`) mobile recognizer handles Vietnamese stacked diacritics, and raw output needs a table-structure stage (`PP-StructureV3` / `rapid-table`).
- **Disqualified models for this document class**:
  - **Tesseract 5 (`vie+eng`)**: Fast (1.6s) with decent Vietnamese text, but **dropped decimal points on 10 of 21 lab values** (`4.8 → 48`, `0.55 → 055`, `6.47 → 647`, `1.21 → 121`, `0.97 → 097`). Unsafe for lab reports.
  - **IBM Granite-Docling (258M, Ollama)**: Fast (~4s), but misclassified the entire watermarked report body as `<other>` (**0/21 rows** in both `/api/generate` and `/api/chat`).
  - **Gemma 3 4B (general-purpose VLM)**: **Hallucinated entire fake medical tests** (`Albumin`, `Bilirubin`, `Calcium`, `Transferrin`, `Fibrinogen`, `Prothrombin Time`) not present on the page (**2/21 values**). Never use small generalist VLMs for medical OCR.

## Test Document Profile

- **Format**: Bilingual Vietnamese + English hospital biochemistry laboratory report (single page JPEG scan, anonymized here — no patient PII stored).
- **Hard layout characteristics**:
  - Overlapping circular red hospital stamp across header/title.
  - Diagonal gray hospital watermark running across both patient metadata and the results table.
  - 5-column table (`Test`, `Results`, `Units`, `Ref. ranges`, `Procedure`) with **21 numeric test rows**, indented alternate-unit sub-rows (`. Glucose`, `. Ure`, `. Creatinine`, `. Uric acid`, etc.), multi-line gender-specific reference ranges (`Nam: ...; Nữ: ...`), special units (`µmol/L`, `ml/phút`), blank procedure cells, and **vertical dividers only (no horizontal row borders)**.
  - Barcode + QR code and multi-column key-value patient metadata block above the table.

## Local Benchmark Results

Hardware: Apple Silicon (`arm64`), 16 GB RAM, Ollama `0.34.0` + `onnxruntime` CPU + Tesseract 5.

| Model | Runtime & Footprint | Speed (eval / wall) | Lab Values (21) | Units & Numeric Ranges | Table Structure | Vietnamese Diacritics | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GLM-OCR (`Table Recognition:`)** | Ollama (~2.7 GB, 0.9B, MIT) | 60.4s / 73.4s | **21 / 21 (100%)** | **21 / 21 (100%)** | Exact 5-col HTML `<table>`, empty cells preserved | Minor quirks (`Nữ` → `Núr`, `Định lượng` → `Dinh luồng`) | Best structure & numeric accuracy |
| **GLM-OCR (`Text Recognition:`)** | Ollama (~2.7 GB, 0.9B, MIT) | 73.0s / 89.3s | **21 / 21 (100%)** | **21 / 21 (100%)** | Plain reading-order text (stamp & watermark ignored) | Minor quirks (`mẫu` → `m#u`, bold uppercase name diacritics) | Best full-page text reader |
| **RapidOCR (`PP-OCRv6_det_small` + `PP-OCRv6_rec_small`)** | ONNX CPU (~30 MB) | **3.4s** | **21 / 21 (100%)** (`0.999–1.0` conf) | **21 / 21 (100%)** (`eGFR` → `cGFR`) | Raw `[x, y]` boxes (2 watermark fragments detected) | Poor on bold/stacked Vietnamese diacritics (`0.66` conf on name) | Best CPU speed + confidence scores |
| **RapidOCR (`PP-OCRv6_det` + `latin_PP-OCRv5_rec_mobile`)** | ONNX CPU (~30 MB) | 9.0s | **21 / 21 (100%)** (`0.93–1.0` conf) | **21 / 21 (100%)** (`eGFR` exact) | Raw `[x, y]` boxes | Still poor on Vietnamese horn/dot-below diacritics (`0.53` conf on name) | European Latin dict is not Vietnamese-tuned |
| **Tesseract 5 (`-l vie+eng --psm 6`)** | Native C++ CPU (~15 MB) | **1.6s** | **11 / 21 (52%)** | Corrupted over watermark | Flattened text | Good on patient name & address | **Disqualified** — dropped decimals on 10/21 results |
| **IBM Granite-Docling (`Convert this page to docling.`)** | Ollama (~520 MB, 258M, Apache-2.0) | 0.6s / 4.1s | **0 / 21 (0%)** | 0 / 21 | Emitted `<logo>`, `<qr_code>`, and `<other>` for entire body | N/A | **Disqualified** — watermark broke layout segmentation |
| **Gemma 3 4B** *(general VLM baseline)* | Ollama (~3.3 GB, 4B) | 28.1s / 38.9s | **2 / 21 (9.5%)** | Hallucinated | Markdown table | Misread patient name | **Disqualified** — severe clinical hallucination |

## Implications for This Project (`lumora-dam`)

### 1. Hexagonal Workspace Integration (`ADR-010`)
- Define a pure `DocumentOcrPort` trait in `crates/domain` (input: asset bytes + MIME type; output: structured pages/tables/text/optional cell confidence) so `crates/domain` and `crates/application` stay free of ML/HTTP/ONNX dependencies.
- **Recommended runtime pattern — local OCR sidecar**:
  - Run the OCR engine as a dedicated sidecar container in `docker-compose.yml` (e.g., `llama-server` / Ollama for compact OCR VLMs, or a minimal FastAPI + ONNX container for RapidOCR/PP-Structure pipelines) behind a thin Rust adapter crate (e.g., `crates/ocr`) wired into `bins/worker`.
  - Keeps `bins/worker` compliant with `#![forbid(unsafe_code)]`, `cargo-deny`, and fast `cargo-chef` Docker builds, isolates OOM spikes from the Rust worker, enables independent CPU/GPU scaling, and allows swapping OCR models without recompiling Rust.
  - If single-binary deployment ever becomes a hard requirement, in-process `ort` (ONNX Runtime) must execute inside `tokio::task::spawn_blocking` per `AGENTS.md` async hygiene rules.

### 2. Worker & Pipeline Hardening (`ADR-009`)
- **Digital PDF fast-path**: Inspect uploaded `application/pdf` assets for an embedded selectable text layer before rasterizing pages for OCR.
- **Outbox leasing**: `OutboxWorkerConfig::default()` currently uses a `30s` lease duration (`crates/postgres/src/outbox/worker.rs`). Multi-page VLM OCR jobs can exceed `30s` on CPU, so OCR workers will need a longer configurable lease duration and/or periodic lease heartbeats.
- **Clinical post-validation**: When using generative OCR VLMs (`GLM-OCR`, `PaddleOCR-VL`), run deterministic post-checks (numeric parsing, unit/range sanity checks, optional cross-checking against confidence-scored ONNX boxes) to catch rare OCR typos before downstream indexing/extraction.

### 3. Next Models to Evaluate Before Locking an ADR
1. **`PaddleOCR-VL` (1.5 / 1.6, ~0.9B, Apache-2.0)** — Explicitly trained on 100+ languages including Vietnamese; test whether it matches `GLM-OCR`'s 100% table/number fidelity while fixing Vietnamese stacked diacritics.
2. **Pure-CPU Hybrid (`PP-OCRv6` det + `VietOCR` ONNX rec + `PP-StructureV3` / `rapid-table`)** — Candidate if deployment requires <300 MB RAM, <5s/page on CPU-only workers, deterministic non-VLM output, and per-box confidence scores with accurate Vietnamese diacritics.

## Related

- [[../architecture/adr/009_transactional_outbox_and_entity_change_events|ADR-009: Transactional Outbox & Entity Change Events]]
- [[../architecture/adr/010_multi_crate_hexagonal_workspace|ADR-010: Multi-Crate Hexagonal Cargo Workspace]]
- [[../architecture/001_codebase_map|001 Codebase Map]]
- [[../_index|Project Index]]
