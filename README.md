🌐 **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [繁體中文](README.zh-TW.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Nederlands](README.nl.md) · [Português (BR)](README.pt-BR.md)

# Open Purine Food Table (123 Foods, 8 Languages) — USDA Release 2

Clean, open reference dataset of **123 foods** organized across 4 purine tiers (`veryHigh`, `high`, `moderate`, `low`), including exact laboratory purine values (`mg / 100g`) and typical serving estimates (`mg / serving`) for **72 foods**, with official food names in **8 languages** (`EN`, `ZH-Hans`, `RU`, `JA`, `DE`, `FR`, `ES`, `ZH-Hant`).

## Free Offline Browser Tools (Zero External Scripts, 8 Languages)
- **Interactive Purine Food Table (123 Foods, meal purine calculator & PDF print):**
  - English: https://gout.okiapps.com/tools/purine-table/
  - 简体中文: https://gout.okiapps.com/zh-hans/tools/purine-table/
  - Русский: https://gout.okiapps.com/ru/tools/purine-table/
  - 日本語: https://gout.okiapps.com/ja/tools/purine-table/
  - Deutsch: https://gout.okiapps.com/de-de/tools/purine-table/
  - Français: https://gout.okiapps.com/fr-fr/tools/purine-table/
  - Español: https://gout.okiapps.com/es-mx/tools/purine-table/
  - 繁體中文: https://gout.okiapps.com/zh-hant/tools/purine-table/
- **Uric Acid Unit Converter (`mg/dL ↔ µmol/L`) with ACR/EULAR Target Thresholds & Printable Doctor Sheet:**
  - English: https://gout.okiapps.com/tools/uric-acid-converter/
  - 简体中文: https://gout.okiapps.com/zh-hans/tools/uric-acid-converter/
  - Русский: https://gout.okiapps.com/ru/tools/uric-acid-converter/
  - 日本語: https://gout.okiapps.com/ja/tools/uric-acid-converter/
  - Deutsch: https://gout.okiapps.com/de-de/tools/uric-acid-converter/
  - Français: https://gout.okiapps.com/fr-fr/tools/uric-acid-converter/
  - Español: https://gout.okiapps.com/es-mx/tools/uric-acid-converter/
  - 繁體中文: https://gout.okiapps.com/zh-hant/tools/uric-acid-converter/
- **Purine Food Lookup (45 Interactive Food Guides with Gram Slider):** https://gout.okiapps.com/foods/
- **Practical Purine Food Guide:** https://gout.okiapps.com/guides/purine-food-guide/ · [На русском](https://gout.okiapps.com/ru/guides/purine-food-guide/)
- **Honest App Comparison (Gout Diet vs GoutPal & GoutSnap):** https://gout.okiapps.com/compare/
- **Private iPhone App (Gout Diet — Uric Acid & Purine Diary):** https://apps.apple.com/app/id6775062903?pt=128875023&ct=github-gout-en&mt=8 · [Website](https://gout.okiapps.com/) · [OkiApps Studio](https://okiapps.com/)

## Files
- [`purine-foods.csv`](purine-foods.csv) — UTF-8 CSV table with all 123 foods in 8 languages, categories, tiers, `mg/100g`, serving grams, `mg/serving`, and notes
- [`purine-foods.json`](purine-foods.json) — structured JSON dataset with localized `names` and `notes` across 8 languages
- [`purine-table-en.md`](purine-table-en.md) — readable Markdown table (English)
- [`purine-table-ru.md`](purine-table-ru.md) — читаемая таблица в Markdown (Русский)

## Uric Acid Conversion Formula & Reference Thresholds
- `µmol/L = mg/dL × 59.48`
- `mg/dL = µmol/L ÷ 59.48`
(Based on uric acid molar mass `168.11 g/mol`.)
- Common guideline benchmarks (ACR 2020 / EULAR): `< 5.0 mg/dL` (`< 300 µmol/L`, stricter target in severe/tophaceous gout), `< 6.0 mg/dL` (`< 360 µmol/L`, general urate-lowering target), `6.8 mg/dL` (`404 µmol/L`, approximate monosodium urate crystal saturation limit at 37 °C).

## Sources & Disclaimer
- Purine values (`mg/100g`) for 72 foods come directly from the **USDA & ODS-NIH Database for the Purine Content of Foods, Release 2 (March 2025)**.
- Typical serving sizes follow **FDA RACC (21 CFR 101.12)** and **USDA FSIS** standards.
- Plant purine tiering reflects clinical rheumatology guidelines (**EULAR / ACR**, Choi et al., *NEJM* 2004).
- **Not medical advice.** This repository is an educational food composition reference only and does not provide medical diagnosis or treatment recommendations.
