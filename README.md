# Offline Micro-Tools — Zero-Dependency Single-File Browser Utilities

[![Live Demos](https://img.shields.io/badge/Live%20Demos-Try%20Free%20Online-34d399?style=for-the-badge)](https://stunning-pixie-69caa5.netlify.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge)](./LICENSE)
[![Listed on 1c7 (62.7k★)](https://img.shields.io/badge/Listed%20on-1c7%20(62.7k★)-fbbf24?style=for-the-badge)](https://github.com/1c7/chinese-independent-developer)
[![Listed on awesome-local-first](https://img.shields.io/badge/Listed%20on-awesome--local--first-6366f1?style=for-the-badge)](https://github.com/alantriesagain/awesome-local-first)
[![Listed on awesome-GameDev-tool](https://img.shields.io/badge/Listed%20on-awesome--GameDev--tool-ec4899?style=for-the-badge)](https://github.com/GameDev-Toolkit/awesome-GameDev-tool)
[![2D GameDev Mega-Bundle](https://img.shields.io/badge/2D%20GameDev%20Mega--Bundle-$9.99%20(Save%2062%25)-f59e0b?style=for-the-badge)](https://itch.io/s/247516/ultimate-2d-normal-lit-shader-mega-bundle-3-pro-packs)
[![24h DFY CSV & Lead Cleanup](https://img.shields.io/badge/24h%20DFY%20CSV%20%26%20Lead%20Cleanup-$8%20on%20Legiit-10b981?style=for-the-badge)](https://legiit.com/fastshiplab/clean-dedupe-b2b-gmb-cold-email-lead-lists)

> **Looking for 2D GameDev Normal-Mapping & Godot 4 Shaders?**
> - **TorchLit 2D (`-57% Launch Sale · $3.00`)**: 24 Drop-In Godot 4.2–4.4 2D Pixel Shaders + 72 `.tres` Presets + Live Browser Gallery — [Get Pro ($3.00)](https://merx-studio.itch.io/torchlit-2d) | [6 Free MIT Shaders](https://github.com/qiuaoyang2655-png/torchlit-2d-godot4-lite)
> - **TileForge Lab (`-50% · $4.99`)**: 47-Tile Blob Autotiles + 1:1 Seamless Normal Maps + Godot 4 `.tres` / Tiled `.tsx` Exporter — [Get Pro](https://merx-studio.itch.io/tileforge-lab) | [Free Demo](https://merx-studio.itch.io/tileforge-lab-lite)
> - **SpriteJuice Lab (`-50% · $4.99`)**: 2D Sprite Normal / Spec / AO Lighting + Juice FX Animation — [Get Pro](https://merx-studio.itch.io/spritejuice-lab) | [Free Demo](https://merx-studio.itch.io/spritejuice-lab-lite)
> - **3-in-1 2D GameDev Mega-Bundle (`$9.99`, Save 62%)**: All 3 Pro packs together — https://itch.io/s/247516/ultimate-2d-normal-lit-shader-mega-bundle-3-pro-packs

Three **single-file, zero-dependency, 100% client-side HTML utilities** with built-in **English / 中文** UI toggle — built during a transparent **$0-to-$100** open-ledger experiment.

- **Zero backend servers** — no uploads, no cookies, no analytics, no accounts.
- **Zero build step or dependencies** — double-click any `.html` file locally or open it air-gapped with Wi-Fi off.
- **MIT-licensed Lite editions** included right here in this repo; optional one-time **Pro** editions (all upgraded to v1.3 with 30-day refund) fund the project.

---

## Quick Comparison

| Tool | Free MIT Lite (In This Repo) | Optional Pro Edition (One-Time) | Live Demo |
|---|---|---|---|
| **SheetForge** | RFC-4180 CSV/TSV parser, 1-file drop, trim/dedupe/strip currency, dynamic pivot bar chart, copy & UTF-8 BOM CSV export | Merge 1–50 CSV/TSV files, split 1 table into per-group UTF-8 BOM CSVs, JSON/pivot export + 2 zero-dep Python CLIs (`$12`) | [Try SheetForge](https://stunning-pixie-69caa5.netlify.app/tools/sheetforge-demo.html) |
| **Resume2Site** | Live resume editor, 4 accent presets, clean print-to-PDF layout, EN/中文 toggle | 4 designer themes (Minimal / Midnight Dev / Editorial / Bento), 1-click `<20KB` watermark-free `index.html` export, Base64 avatar, JSON backup (`$9`) | [Try Resume2Site](https://stunning-pixie-69caa5.netlify.app/tools/resume2site-demo.html) |
| **InvoiceForge** | Multi-currency invoice editor, auto tax, issue/due dates, crisp print-to-PDF, EN/中文 toggle | Unlimited line items, discounts, 7 currencies, Invoice/Quote/Receipt modes, custom logo, 4 themes, PAID/UNPAID stamps, client book & CSV ledger (`$11`) | [Try InvoiceForge](https://stunning-pixie-69caa5.netlify.app/tools/invoiceforge-demo.html) |

> **Want all 3 Pro tools?** Grab the **3-in-1 Offline Toolkit Bundle** (`$32` value) for **`$16` one-time (Save 50%, 30-day refund)**: https://qiuaoyang.gumroad.com/l/offline-toolkit-bundle
>
> **Don't want to DIY messy CSV/Excel or B2B/GMB lead lists?** Book our 24h **Done-For-You CSV/Excel & Lead List Cleanup (`$8` starter on Legiit · use `FIRST50` for 50% off, 100% local offline processing)**: https://legiit.com/fastshiplab/clean-dedupe-b2b-gmb-cold-email-lead-lists | [CSV Reconciliation](https://legiit.com/fastshiplab/clean-messy-csv-excel-reconcile-tables)

---

## 1. SheetForge — RFC-4180 CSV/TSV Cleaner, Deduplicator & Pivot Tool

![SheetForge Pro Cover](./sheetforge-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/sheetforge-demo.html
- **MIT Source:** [`sheetforge-lite.html`](./sheetforge-lite.html)
- **Pro Edition (`$12` one-time, v1.3):** https://qiuaoyang.gumroad.com/l/sheetforge-pro

Handles quoted commas (`"$1,149.00"`), escaped quotes (`""`), CRLF/LF, and tab-separated TSV files directly inside your browser — then copies or downloads an Excel-safe **UTF-8 BOM** CSV without ever uploading your data.

---

## 2. Resume2Site — Resume Builder & Personal Website + ATS PDF

![Resume2Site Pro Cover](./resume2site-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/resume2site-demo.html
- **MIT Source:** [`resume2site-lite.html`](./resume2site-lite.html)
- **Pro Edition (`$9` one-time, v1.3):** https://qiuaoyang.gumroad.com/l/resume2site-pro

---

## 3. InvoiceForge — 100% Offline Freelance Invoice & Quote Generator

![InvoiceForge Pro Cover](./invoiceforge-cover.jpg)

- **Try Free Online:** https://stunning-pixie-69caa5.netlify.app/tools/invoiceforge-demo.html
- **MIT Source:** [`invoiceforge-lite.html`](./invoiceforge-lite.html)
- **Pro Edition (`$11` one-time, v1.3):** https://qiuaoyang.gumroad.com/l/invoiceforge-pro

---

## Usage (Zero Install)

```bash
git clone https://github.com/qiuaoyang2655-png/offline-micro-tools.git
cd offline-micro-tools
# Open any tool directly in your browser (works completely offline):
# sheetforge-lite.html | resume2site-lite.html | invoiceforge-lite.html
```

Or click any live demo link above — everything runs strictly in client-side JavaScript.

## Quick Single-Task Offline Pages (Zero Uploads)

- [Compare Two CSV Files Offline (Key-Column Diff & Reconciliation)](https://stunning-pixie-69caa5.netlify.app/tools/compare-two-csv-files-offline.html) — match rows by Order ID/SKU/Email, normalize currency (`$1,200.00` = `1200`), export UTF-8 BOM diff report
- [Convert CSV / TSV to JSON & JSONL Offline](https://stunning-pixie-69caa5.netlify.app/tools/csv-to-json-converter-offline.html) — auto-type numbers/booleans, dot-notation nesting, minified & NDJSON modes
- [Convert JSON & JSONL to Excel-Ready CSV Offline](https://stunning-pixie-69caa5.netlify.app/tools/json-to-csv-converter-offline.html) — dot-key flattening, array joining, union-of-keys alignment, UTF-8 BOM CSV + zero-dep Python script
- [Remove Duplicate Rows from CSV Offline](https://stunning-pixie-69caa5.netlify.app/tools/remove-duplicate-csv-rows-offline.html) — dedupe by exact row or key column (`Email`, `Order_ID`)
- [Merge CSV Files Offline (Browser + Python)](https://stunning-pixie-69caa5.netlify.app/tools/merge-csv-files-offline.html) — merge up to 3 CSV/TSV files in-browser + two-pass Python script (`skipinitialspace=True`)
- [Split a CSV File by Column Offline](https://stunning-pixie-69caa5.netlify.app/tools/split-csv-by-column-offline.html) — split into separate Excel-safe CSVs per region/client/rep (collision-safe filenames)
- [Fix Garbled CSV Characters in Excel Offline](https://stunning-pixie-69caa5.netlify.app/tools/fix-csv-utf8-excel-offline.html) — decode UTF-8 / Windows-1252 / GB18030 / Shift-JIS and add Excel UTF-8 BOM
- [Convert Resume to Single-File HTML Website + PDF Offline](https://stunning-pixie-69caa5.netlify.app/tools/resume-to-html-website-offline.html) — 30-second free hosting guide
- [Free Offline ATS-Friendly Resume Checker & Builder](https://stunning-pixie-69caa5.netlify.app/tools/ats-friendly-resume-builder-offline.html) — client-side ATS score, job keyword match, clean single-column PDF
- [Free Offline Cover Letter Builder](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-cover-letter-builder.html) — ATS-safe single-column cover letter PDF strictly in browser memory
- [Free Offline Invoice PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-invoice-pdf.html) — no signup, no uploads, multi-currency
- [Free Offline Freelance Quote & Estimate PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-quote-generator.html) — discounts, tax math, validity dates, crisp A4/Letter PDF
- [Free Offline Payment Receipt PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-receipt-generator.html) — PAID/PARTIAL stamps, payment methods, auto balance due, crisp PDF
- [Free Offline Purchase Order PDF Generator](https://stunning-pixie-69caa5.netlify.app/tools/free-offline-purchase-order-generator.html) — clean PO numbers, vendor details, taxes & print-ready PDF
- [24h Done-For-You CSV/Excel Cleanup & Reconciliation ($59 Fixed Price)](https://stunning-pixie-69caa5.netlify.app/service.html) — send 10 redacted rows, get a clean 4-tab `.xlsx` workbook, red diff sheet & reusable local script in 24h

## Follow the Live Experiment

- **Live Open Ledger & Tracker:** https://stunning-pixie-69caa5.netlify.app
- **Unfiltered Build Logs:** [Dev.to](https://dev.to/fastshiplab) · [Hashnode](https://fastshiplab.hashnode.dev)
- **Gumroad Storefront:** https://qiuaoyang.gumroad.com

## License

The Lite tools in this repository (`sheetforge-lite.html`, `resume2site-lite.html`, `invoiceforge-lite.html`) are licensed under the [MIT License](./LICENSE).
