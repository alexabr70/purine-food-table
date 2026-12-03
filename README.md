# Open Purine Food Table (123 Foods) — English & Russian

Clean, open reference dataset of **123 foods** organized across 4 purine tiers (`veryHigh`, `high`, `moderate`, `low`), including exact laboratory purine values (`mg / 100g`) and typical serving estimates (`mg / serving`) for **72 foods**.

- **Interactive web table & uric acid converter (`mg/dL ↔ µmol/L`, offline in browser):**
  - English: https://gout-diet.pages.dev/tools/purine-table/
  - Русский: https://gout-diet.pages.dev/ru/tools/purine-table/
- **Practical Purine Food Guide:** https://gout-diet.pages.dev/guides/purine-food-guide/ · [На русском](https://gout-diet.pages.dev/ru/guides/purine-food-guide/)
- **Private iPhone app (Gout Diet — Uric Acid & Purine Diary):** https://apps.apple.com/app/id6775062903

## Files
- [`purine-foods.csv`](purine-foods.csv) — UTF-8 CSV table with all 123 foods (EN + RU names, categories, tiers, `mg/100g`, serving grams, `mg/serving`, notes)
- [`purine-foods.json`](purine-foods.json) — structured JSON dataset
- [`purine-table-en.md`](purine-table-en.md) — readable Markdown table (English)
- [`purine-table-ru.md`](purine-table-ru.md) — читаемая таблица в Markdown (Русский)

## Uric Acid Conversion Formula
- `µmol/L = mg/dL × 59.48`
- `mg/dL = µmol/L ÷ 59.48`
(Based on uric acid molar mass `168.11 g/mol`.)

## Sources & Disclaimer
- Purine values (`mg/100g`) for 72 foods come directly from the **USDA & ODS-NIH Database for the Purine Content of Foods, Release 2 (March 2025)**.
- Typical serving sizes follow **FDA RACC (21 CFR 101.12)** and **USDA FSIS** standards.
- Plant purine tiering reflects clinical rheumatology guidelines (**EULAR / ACR**, Choi et al., *NEJM* 2004).
- **Not medical advice.** This repository is an educational food composition reference only and does not provide medical diagnosis or treatment recommendations.
