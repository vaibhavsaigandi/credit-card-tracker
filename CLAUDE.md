# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A self-contained, zero-dependency credit card expense tracker. The entire app lives in a single `index.html` file — no build step, no server, no framework. Open it directly in a browser.

## Running the App

```bash
open index.html          # macOS
# or just drag index.html into any browser
```

No install, no build, no dev server needed.

## Architecture

Everything is in `index.html`:
- **CSS** — CSS custom properties (`--bg`, `--surface`, `--accent`, etc.) define the dark theme. All layout uses CSS Grid.
- **JavaScript** — vanilla ES6+, no bundler.

### State

```js
let transactions = JSON.parse(localStorage.getItem('cc_transactions') || '[]');
```

`transactions` is the single source of truth. Persisted to `localStorage` via `save()`. All UI reads from this array via `getFiltered()` → `render()`.

### Import Pipeline (3-step modal)

```
processFile(file)
  └─ parseCSVText / parseExcelBuffer / parsePDF
       └─ proceedWithDetection()           ← auto-detects columns
            ├─ ok → showStep3()            ← preview
            └─ missing cols → showStep2()  ← manual column mapper
                 └─ applyColumnMap() → showStep3()
                      └─ confirmImport()   ← pushes to transactions[]
```

Sign convention detection in `buildParsedRows()`: Discover/Chase use negative amounts for purchases; Amex/Capital One use positive. The heuristic checks if >40% of non-zero values are negative.

### Category System

`guessCategory(desc)` does keyword matching against `CATEGORY_KEYWORDS`. To add or adjust category detection, edit that constant. Colors/backgrounds are in `CATEGORY_COLORS` (parallel object, same keys).

### External CDNs

- `xlsx.full.min.js` v0.18.5 — Excel read/write
- `pdf.min.js` v3.11.174 (pdf.js) — PDF parsing; worker pointed at matching CDN version in `pdfjsLib.GlobalWorkerOptions.workerSrc`

Bumping either CDN version requires updating both the library URL and the worker URL to match.

### Key Functions

| Function | Purpose |
|---|---|
| `render()` | Full UI repaint from `getFiltered()` |
| `buildParsedRows(rows, map)` | Core import logic; handles sign conventions |
| `parseDate(raw)` | Normalizes MM/DD/YYYY, DD-MMM-YYYY, ISO, Excel serial to ISO |
| `guessCategory(desc)` | Keyword → category mapping |
| `exportToExcel()` | Builds multi-sheet workbook via SheetJS |
