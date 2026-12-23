# Hex & Hue — Foundation Shade Inclusivity & Market-Gap Index

**Hex & Hue** is an interactive data-journalism and beauty-tech assortment analytics study benchmarking **247 foundation shades** across 4 global leaders (**Fenty Beauty, Rare Beauty, MAC Cosmetics, Maybelline Global**) and 4 major Indian retail catalogs (**Kay Beauty, Maybelline India, Lakmé, SUGAR Cosmetics**).

Using **CIE $L^*a^*b^*$ (D65) Perceptual Lightness** and undertone classification, the study quantifies where Indian retail catalogs stop short on deep skin tones and olive undertones—and translates those gaps into a prioritized 5-SKU launch roadmap.

**Live Interactive Report:** [https://shambhavi-singh29.github.io/hex-and-hue/](https://shambhavi-singh29.github.io/hex-and-hue/)

---

## Visual Walkthrough

### Editorial Overview & Headline KPIs
![Hex & Hue Hero and KPI Strip](screenshots/1-hero.png)

### 01 / The Swatch Spectrum Wall
Every dot represents an individual shade plotted by perceptual lightness—from deepest (left) to fairest (right). While Fenty, Rare Beauty, and MAC extend down to `L* 22`, Lakmé and SUGAR stop at `L* 44–48`, leaving the entire Deep tier unserved.

![The Swatch Spectrum Wall](screenshots/2-spectrum-wall.png)

### 02 / Brand Inclusivity Scorecard
Each line is scored from 0–100 using a transparent weighted index: **35%** lightness span, **30%** medium-deep & deep share, **20%** deepest reach, and **15%** undertone diversity. Kay Beauty leads India at `70.2`, while legacy mass catalogs trail under `50`.

![Brand Inclusivity Scorecard](screenshots/3-brand-scorecard.png)

### 03 / The Undertone & Depth Gap Matrix
Two structural white spaces stand out across the 64 Indian retail SKUs analyzed: **zero dedicated Olive undertones** across all 4 Indian lines, and only **5 Deep shades total**.

![The Undertone & Depth Gap Matrix](screenshots/4-undertone-matrix.png)

### 04 / Assortment Strategy: Top 5 Missing Shades
Prioritized SKU launch roadmap targeting high-intent underserved segments across South Asian skin tones without bloating inventory.

![Top 5 Missing Shades to Launch Next](screenshots/5-assortment-strategy.png)

---

## Key Analytical Findings

| Metric | Finding |
| :--- | :--- |
| **Total Shades Audited** | `247` shades mapped to Hex & CIE `L*` perceptual lightness |
| **Top Global Benchmark** | **Fenty Beauty (`99.1 / 100`)** & **Rare Beauty (`99.0 / 100`)** |
| **Top India Benchmark** | **Kay Beauty (`70.2 / 100`)**, followed by **Maybelline India (`64.3`)** |
| **Catalog Shrinkage Effect** | **Maybelline cuts 22 shades** between its Global (`40`) and India (`18`) ranges |
| **Critical Undertone White Space** | **`0` dedicated Olive shades** across all 4 Indian catalogs analyzed |
| **Deep-Tier Cutoff** | **Lakmé (`49.8`)** and **SUGAR (`40.5`)** stop at `L* 44–48`, leaving `L* < 40` completely unserved |

---

## Methodology & Tech Stack

- **Color-Space Conversion:** Hex swatches converted to **CIE $L^*a^*b^*$ (D65 illuminant)** in Python to measure human-perceived lightness (`L*`) rather than raw RGB values (inspired by *The Pudding*'s `makeup-shades` audit).
- **Composite Index Formula:**
  `Inclusivity Score = 0.35 × Lightness Span + 0.30 × (Medium-Deep & Deep Share) + 0.20 × Deepest Reach + 0.15 × Undertone Diversity`
- **Interactive Visualizations:** Built and published with **Flourish Studio** (Scatter Swatch Wall, Custom-Tiered Bar Scorecard, Undertone × Depth Heatmap).
- **Editorial Web Frontend:** Semantic **HTML5 + CSS3** (Chalk White `#FAF8F5`, Soft Champagne `#F1ECE4`, Jet Charcoal `#181615`, Playfair Display + Inter + JetBrains Mono) deployed via **GitHub Pages**.

---

## Project Structure

```text
hex-and-hue/
├── index.html                   # Editorial data-story layout with live Flourish embeds
├── styles.css                   # Custom typography, KPI grid, and swatch strategy cards
├── Hex_and_Hue_Dataset.xlsx     # Full master workbook with scoring formulas
├── 1_swatch_spectrum.csv        # 247-shade CIE L* dataset (Chart 1)
├── 2_brand_scorecard.csv        # Brand-level weighted inclusivity scores (Chart 2)
├── 3_undertone_gap_matrix.csv   # Depth × Undertone coverage comparison (Chart 3)
├── screenshots/                 # README visual walkthrough assets
└── README.md