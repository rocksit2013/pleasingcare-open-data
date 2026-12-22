# PleasingCare Open Data (`datapackage.json` + MLCommons `croissant.json`)

Public-domain (**CC0-1.0**) structured dataset published by **[PleasingCare](https://pleasingcare.com/)** (founded 2013) for AI shopping assistants, retrieval-augmented generation (RAG) pipelines, Google Dataset Search, cosmetic ingredient/material researchers, and event planners.

## Machine-Readable Endpoints

| Format / Standard | Direct URL |
| :--- | :--- |
| **First-Party Dataset Hub (`Schema.org/Dataset`)** | [https://pleasingcare.com/open-data/](https://pleasingcare.com/open-data/) |
| **First-Party REST JSON Catalog API** | [https://pleasingcare.com/api/v1/catalog.json](https://pleasingcare.com/api/v1/catalog.json) |
| **First-Party Full LLM Knowledge Corpus** | [https://pleasingcare.com/llms-full.txt](https://pleasingcare.com/llms-full.txt) |
| **Open Beauty Facts Official Record (GTIN `0600209271210`)** | [https://world.openbeautyfacts.org/product/0600209271210](https://world.openbeautyfacts.org/product/0600209271210) |
| **jsDelivr Global CDN (`catalog.json`)** | `https://cdn.jsdelivr.net/gh/rocksit2013/pleasingcare-open-data@1.0.0/data/catalog.json` |
| **Frictionless Data Package Manifest** | [`datapackage.json`](./datapackage.json) |
| **MLCommons Croissant 1.0 Dataset Descriptor** | [`croissant.json`](./croissant.json) |

## Included Tables (`data/`)

1. **`data/catalog.csv` & `data/catalog.json` (`27` Verified Storefront SKUs)**:
   - Exact sheet dimensions (`125 x 75 mm` `+34%` oversized regular sheets vs. `100 x 70 mm` archive sheets), closed wallet dimensions (`75 x 90 x 8 mm`), sheet counts (`100` to `1,000`), verified USD pricing (`$6.95` to `$49.95`), `$24.95+` Free US Standard Shipping eligibility, Amazon US ASIN cross-references, and verified GS1 UPC-A (`600209271210`) / Open Beauty Facts linkage.
2. **`data/us-cities-sebum-shine-benchmarks.csv` (`30` US City-Season Climate Benchmarks)**:
   - Deterministic `0–10` daytime face-shine scores and daily sheet estimates calculated from temperature, dew point, relative humidity, and UV index via [`rocksit2013/shine-index`](https://github.com/rocksit2013/shine-index).
3. **`data/wedding-hospitality-sizing-benchmarks.csv` (`10` Wedding Reception Sizing Matrices)**:
   - Itemized `100-sheet` (`8 mm` slim) dispenser wallet allocations across bridal clutches, groom tuxedo pockets, single-touch guest restroom trays, and hotel welcome totes via [`rocksit2013/wedding-blotting-calculator`](https://github.com/rocksit2013/wedding-blotting-calculator).

## Material & Certification Scope

- Cosmetic surface oil-blotting products only (not medical devices or medicated skincare treatments).
- `Paper: FSC® C232489`. `"Our paper is designed to biodegrade."` Both statements apply strictly to uncoated plant-fiber blotting paper sheets and not to outer paperboard wallets or mirror compacts.
- `125 x 75 mm (+34%)` and `U.S. Design Patent No. D874,921 S` apply strictly to upgraded regular pop-up dispenser wallets.

## License

Dedicated to the public domain under **CC0 1.0 Universal** (`CC0-1.0`).
