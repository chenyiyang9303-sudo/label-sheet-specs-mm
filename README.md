# label-sheet-specs-mm

Open, machine-readable **millimeter specification dataset** (`specs.json` & `specs.csv`) for **71 calibrated label sheets and thermal rolls**, including US Letter Avery® equivalents, European A4 L-series grids, 4×6 shipping rolls, Amazon FBA FNSKU rolls, Brother® QL DK cartridges, and Dymo® LabelWriter rolls.

Interactive visual preview & free 1-page 100% scale alignment test PDFs: **[csvlabelmaker.com/templates](https://csvlabelmaker.com/templates)**

## Quick Links & Free Browser-Local Utilities

- **[Full Visual Spec Library](https://csvlabelmaker.com/templates)** — Search all 71 presets and download a complimentary 1-page blank crosshair calibration PDF for any stock.
- **[Printer Alignment Troubleshooter (0.1mm Offset)](https://csvlabelmaker.com/fix-misaligned-avery-labels)** — Fix vertical laser/inkjet sheet drift and Fit-to-Page shrinkage.
- **[Vector Barcode & QR Generator](https://csvlabelmaker.com/bulk-barcode-label-generator)** — Code-128 Auto (B+C), Code-39, UPC-A, EAN-13, and QR codes rendered in native PDF points.
- **[Thermal 4×6 & Roll Label Studio](https://csvlabelmaker.com/thermal-label-maker)** — Rollo, Zebra ZD421, Munbyn, Brother DK, and Dymo 1:1 roll PDFs.

## Printable 1:1 Alignment Test PDFs (`calibration-pdfs/`)

Pre-rendered 1-page vector calibration sheets (`100% / Actual Size`, `30mm` physical scale check ruler + center crosshairs) for the 15 most common sheets and thermal rolls:

- [Avery 5160 (30-up US Letter)](./calibration-pdfs/avery-5160-100pct-alignment-test.pdf) · [Avery 8160 Inkjet](./calibration-pdfs/avery-8160-100pct-alignment-test.pdf)
- [Avery 5163 / 8163 (10-up Shipping)](./calibration-pdfs/avery-5163-100pct-alignment-test.pdf) · [Avery 5164 (6-up)](./calibration-pdfs/avery-5164-100pct-alignment-test.pdf)
- [Avery 5167 (80-up Return Address)](./calibration-pdfs/avery-5167-100pct-alignment-test.pdf) · [Avery 22806 (2" Square)](./calibration-pdfs/avery-22806-100pct-alignment-test.pdf)
- [EU A4 L7160 (21-up)](./calibration-pdfs/a4-l7160-100pct-alignment-test.pdf) · [EU A4 L7163 (14-up)](./calibration-pdfs/a4-l7163-100pct-alignment-test.pdf)
- [4×6" Thermal Shipping Roll](./calibration-pdfs/thermal-4x6-100pct-alignment-test.pdf) · [2.25×1.25" Amazon FBA Roll](./calibration-pdfs/thermal-2-25x1-25-100pct-alignment-test.pdf)
- [Brother DK-1201](./calibration-pdfs/brother-dk-1201-100pct-alignment-test.pdf) · [Dymo 30252](./calibration-pdfs/dymo-30252-100pct-alignment-test.pdf)

Need custom `0.1mm` X/Y hardware offset compensation or free Nonprofit / `.edu` / Public Library batch access? Use the browser-local studio at **[csvlabelmaker.com/fix-misaligned-avery-labels](https://csvlabelmaker.com/fix-misaligned-avery-labels)** and **[csvlabelmaker.com/about#nonprofit-grant](https://csvlabelmaker.com/about#nonprofit-grant)**.

## PDF Coordinate Conversion (`mm` → `pt`)

All values in `specs.json` and `specs.csv` use exact **millimeters**. Standard PDF user-space units equal `1/72 inch`:

```ts
export const MM_TO_PT = 72 / 25.4;

// Top-left origin (mm) of slot at zero-based (row, col)
export function labelBoxMm(spec: Spec, row: number, col: number, offsetXMm = 0, offsetYMm = 0) {
  const xMm = spec.marginLeftMm + col * spec.pitchXMm + offsetXMm;
  const topMm = spec.marginTopMm + row * spec.pitchYMm + offsetYMm;
  return { xMm, topMm, widthMm: spec.labelWidthMm, heightMm: spec.labelHeightMm };
}
```

## Dataset Schema (`specs.json`)

| Field | Type | Description |
| --- | --- | --- |
| `slug` | string | URL-safe canonical identifier (e.g. `avery-5160`, `a4-l7160`, `thermal-4x6`) |
| `shortCode` | string | Common retail stock code |
| `pageWidthMm`, `pageHeightMm` | number | Physical sheet or single roll label width & height in mm |
| `cols`, `rows`, `perSheet` | number | Grid layout count |
| `labelWidthMm`, `labelHeightMm` | number | Individual die-cut label width & height in mm |
| `marginTopMm`, `marginLeftMm` | number | Page top and left margin to slot (0, 0) in mm |
| `pitchXMm`, `pitchYMm` | number | Center-to-center / edge-to-edge step in mm (includes horizontal/vertical gutters) |
| `cornerRadiusMm`, `shape` | number / string | Corner radius and die-cut shape (`rect`, `round`, `oval`) |
| `compatibleSkus` | string[] | Known third-party cross-brand equivalents (OnlineLabels, SheetLabels, WorldLabel, Herma, Sigel) |

## Complete 71-Size Reference Table

| Code | Page / Media | Grid | Label (mm) | Top / Left Margin (mm) | Pitch X / Y (mm) | Compatible SKUs | Visual Spec |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `5160` | US Letter (8.5" × 11") | 3 × 10 (30) | 66.67 × 25.40 | 12.70 / 4.76 | 69.85 / 25.40 | Avery® 5160, Avery® 5260, Avery® 5660 | [Spec](https://csvlabelmaker.com/templates/avery-5160) |
| `5161` | US Letter (8.5" × 11") | 2 × 10 (20) | 101.60 × 25.40 | 12.70 / 4.13 | 106.05 / 25.40 | Avery® 5161, Avery® 5261, Avery® 8161 | [Spec](https://csvlabelmaker.com/templates/avery-5161) |
| `5162` | US Letter (8.5" × 11") | 2 × 7 (14) | 101.60 × 33.86 | 21.16 / 4.13 | 106.05 / 33.86 | Avery® 5162, Avery® 5262, Avery® 5962 | [Spec](https://csvlabelmaker.com/templates/avery-5162) |
| `5163` | US Letter (8.5" × 11") | 2 × 5 (10) | 101.60 × 50.80 | 12.70 / 4.13 | 106.05 / 50.80 | Avery® 5163, Avery® 5263, Avery® 5963 | [Spec](https://csvlabelmaker.com/templates/avery-5163) |
| `5164` | US Letter (8.5" × 11") | 2 × 3 (6) | 101.60 × 84.66 | 12.70 / 4.13 | 106.05 / 84.66 | Avery® 5164, Avery® 5264, Avery® 8164 | [Spec](https://csvlabelmaker.com/templates/avery-5164) |
| `5165` | US Letter (8.5" × 11") | 1 × 1 (1) | 215.90 × 279.40 | 0.00 / 0.00 | 215.90 / 279.40 | Avery® 5165, Avery® 5265, Avery® 8165 | [Spec](https://csvlabelmaker.com/templates/avery-5165) |
| `5167` | US Letter (8.5" × 11") | 4 × 20 (80) | 44.45 × 12.70 | 12.70 / 7.62 | 52.70 / 12.70 | Avery® 5167, Avery® 5267, Avery® 8167 | [Spec](https://csvlabelmaker.com/templates/avery-5167) |
| `5168` | US Letter (8.5" × 11") | 2 × 2 (4) | 88.90 × 127.00 | 12.70 / 12.70 | 101.60 / 127.00 | Avery® 5168, OnlineLabels® OL200, SheetLabels® SL108 | [Spec](https://csvlabelmaker.com/templates/avery-5168) |
| `5195` | US Letter (8.5" × 11") | 4 × 15 (60) | 44.45 × 16.94 | 12.70 / 7.62 | 52.70 / 16.94 | Avery® 5195, Avery® 8195, OnlineLabels® OL32 | [Spec](https://csvlabelmaker.com/templates/avery-5195) |
| `5260` | US Letter (8.5" × 11") | 3 × 10 (30) | 66.67 × 25.40 | 12.70 / 4.76 | 69.85 / 25.40 | Avery® 5260, Avery® 5160, Avery® 8160 | [Spec](https://csvlabelmaker.com/templates/avery-5260) |
| `5262` | US Letter (8.5" × 11") | 2 × 7 (14) | 101.60 × 33.86 | 21.16 / 4.13 | 106.05 / 33.86 | Avery® 5262, Avery® 5162, Avery® 8162 | [Spec](https://csvlabelmaker.com/templates/avery-5262) |
| `5263` | US Letter (8.5" × 11") | 2 × 5 (10) | 101.60 × 50.80 | 12.70 / 4.13 | 106.05 / 50.80 | Avery® 5263, Avery® 5163, Avery® 8163 | [Spec](https://csvlabelmaker.com/templates/avery-5263) |
| `5264` | US Letter (8.5" × 11") | 2 × 3 (6) | 101.60 × 84.66 | 12.70 / 4.13 | 106.05 / 84.66 | Avery® 5264, Avery® 5164, Avery® 8164 | [Spec](https://csvlabelmaker.com/templates/avery-5264) |
| `5267` | US Letter (8.5" × 11") | 4 × 20 (80) | 44.45 × 12.70 | 12.70 / 7.62 | 52.70 / 12.70 | Avery® 5267, Avery® 5167, Avery® 8167 | [Spec](https://csvlabelmaker.com/templates/avery-5267) |
| `5366` | US Letter (8.5" × 11") | 2 × 15 (30) | 87.31 × 16.94 | 12.70 / 15.88 | 96.84 / 16.94 | Avery® 5366, Avery® 5066, OnlineLabels® OL225 | [Spec](https://csvlabelmaker.com/templates/avery-5366) |
| `5395` | US Letter (8.5" × 11") | 2 × 4 (8) | 85.72 × 59.26 | 21.16 / 19.05 | 92.08 / 59.26 | Avery® 5395, Avery® 8395, OnlineLabels® OL5395 | [Spec](https://csvlabelmaker.com/templates/avery-5395) |
| `8160` | US Letter (8.5" × 11") | 3 × 10 (30) | 66.67 × 25.40 | 12.70 / 4.76 | 69.85 / 25.40 | Avery® 8160, Avery® 5160, Avery® 5260 | [Spec](https://csvlabelmaker.com/templates/avery-8160) |
| `8161` | US Letter (8.5" × 11") | 2 × 10 (20) | 101.60 × 25.40 | 12.70 / 4.13 | 106.05 / 25.40 | Avery® 8161, Avery® 5161, OnlineLabels® OL100 | [Spec](https://csvlabelmaker.com/templates/avery-8161) |
| `8162` | US Letter (8.5" × 11") | 2 × 7 (14) | 101.60 × 33.86 | 21.16 / 4.13 | 106.05 / 33.86 | Avery® 8162, Avery® 5162, Avery® 5262 | [Spec](https://csvlabelmaker.com/templates/avery-8162) |
| `8163` | US Letter (8.5" × 11") | 2 × 5 (10) | 101.60 × 50.80 | 12.70 / 4.13 | 106.05 / 50.80 | Avery® 8163, Avery® 5163, Avery® 5263 | [Spec](https://csvlabelmaker.com/templates/avery-8163) |
| `8164` | US Letter (8.5" × 11") | 2 × 3 (6) | 101.60 × 84.66 | 12.70 / 4.13 | 106.05 / 84.66 | Avery® 8164, Avery® 5164, Avery® 5264 | [Spec](https://csvlabelmaker.com/templates/avery-8164) |
| `8167` | US Letter (8.5" × 11") | 4 × 20 (80) | 44.45 × 12.70 | 12.70 / 7.62 | 52.70 / 12.70 | Avery® 8167, Avery® 5167, Avery® 5267 | [Spec](https://csvlabelmaker.com/templates/avery-8167) |
| `22806` | US Letter (8.5" × 11") | 3 × 4 (12) | 50.80 × 50.80 | 19.05 / 15.88 | 66.67 / 63.50 | Avery® 22806, OnlineLabels® OL5100, SheetLabels® SL523 | [Spec](https://csvlabelmaker.com/templates/avery-22806) |
| `22807` | US Letter (8.5" × 11") | 3 × 4 (12) | 50.80 × 50.80 | 19.05 / 15.88 | 66.67 / 63.50 | Avery® 22807, Avery® 22817, OnlineLabels® OL5375 | [Spec](https://csvlabelmaker.com/templates/avery-22807) |
| `22808` | US Letter (8.5" × 11") | 2 × 4 (8) | 84.66 × 50.80 | 19.05 / 17.46 | 96.27 / 63.50 | Avery® 22808, OnlineLabels® OL625, SheetLabels® SL530 | [Spec](https://csvlabelmaker.com/templates/avery-22808) |
| `22816` | US Letter (8.5" × 11") | 4 × 6 (24) | 38.10 × 38.10 | 15.88 / 14.29 | 49.73 / 41.91 | Primary Stock 22816, Generic / Third-Party Packs 24-up US Letter (38×38mm) | [Spec](https://csvlabelmaker.com/templates/avery-22816) |
| `22822` | US Letter (8.5" × 11") | 3 × 8 (24) | 57.15 × 25.40 | 15.88 / 12.70 | 66.67 / 31.75 | Primary Stock 22822, Generic / Third-Party Packs 24-up US Letter (57×25mm) | [Spec](https://csvlabelmaker.com/templates/avery-22822) |
| `94107` | US Letter (8.5" × 11") | 3 × 4 (12) | 50.80 × 50.80 | 19.05 / 15.88 | 66.67 / 63.50 | Primary Stock 94107, Generic / Third-Party Packs 12-up US Letter (51×51mm) | [Spec](https://csvlabelmaker.com/templates/avery-94107) |
| `L7159` | A4 (210 × 297 mm) | 3 × 8 (24) | 63.50 × 33.90 | 12.90 / 7.20 | 66.00 / 33.90 | Avery® EU/UK L7159, Avery® EU/UK J8159, Herma® 4359 | [Spec](https://csvlabelmaker.com/templates/a4-l7159) |
| `L7160` | A4 (210 × 297 mm) | 3 × 7 (21) | 63.50 × 38.10 | 15.10 / 7.20 | 66.00 / 38.10 | Avery® EU/UK L7160, Avery® EU/UK J8160, Avery® EU/UK L7160REV | [Spec](https://csvlabelmaker.com/templates/a4-l7160) |
| `L7161` | A4 (210 × 297 mm) | 3 × 6 (18) | 63.50 × 46.60 | 8.70 / 7.20 | 66.00 / 46.60 | Avery® EU/UK L7161, Herma® 4362 | [Spec](https://csvlabelmaker.com/templates/a4-l7161) |
| `L7162` | A4 (210 × 297 mm) | 2 × 8 (16) | 99.10 × 33.90 | 12.90 / 4.65 | 101.60 / 33.90 | Avery® EU/UK L7162, Herma® 4363 | [Spec](https://csvlabelmaker.com/templates/a4-l7162) |
| `L7163` | A4 (210 × 297 mm) | 2 × 7 (14) | 99.10 × 38.10 | 15.10 / 4.65 | 101.60 / 38.10 | Avery® EU/UK L7163, Avery® EU/UK J8163, Herma® 4361 | [Spec](https://csvlabelmaker.com/templates/a4-l7163) |
| `L7164` | A4 (210 × 297 mm) | 3 × 4 (12) | 63.50 × 72.00 | 4.50 / 7.20 | 66.00 / 72.00 | Primary Stock L7164, Generic / Third-Party Packs 12-up A4 (64×72mm) | [Spec](https://csvlabelmaker.com/templates/a4-l7164) |
| `L7165` | A4 (210 × 297 mm) | 2 × 4 (8) | 99.10 × 67.70 | 13.10 / 4.65 | 101.60 / 67.70 | Avery® EU/UK L7165, Herma® 4366, Herma® 4460 | [Spec](https://csvlabelmaker.com/templates/a4-l7165) |
| `L7166` | A4 (210 × 297 mm) | 2 × 3 (6) | 99.10 × 93.10 | 8.85 / 4.65 | 101.60 / 93.10 | Avery® EU/UK L7166, Herma® 4367 | [Spec](https://csvlabelmaker.com/templates/a4-l7166) |
| `L7168` | A4 (210 × 297 mm) | 1 × 2 (2) | 199.60 × 143.50 | 5.00 / 5.20 | 199.60 / 143.50 | Avery® EU/UK L7168, Herma® 4370 | [Spec](https://csvlabelmaker.com/templates/a4-l7168) |
| `L7169` | A4 (210 × 297 mm) | 2 × 2 (4) | 99.10 × 139.00 | 9.50 / 4.65 | 101.60 / 139.00 | Primary Stock L7169, Generic / Third-Party Packs 4-up A4 (99×139mm) | [Spec](https://csvlabelmaker.com/templates/a4-l7169) |
| `L7173` | A4 (210 × 297 mm) | 2 × 5 (10) | 99.10 × 57.00 | 6.00 / 4.65 | 101.60 / 57.00 | Primary Stock L7173, Generic / Third-Party Packs 10-up A4 (99×57mm) | [Spec](https://csvlabelmaker.com/templates/a4-l7173) |
| `L7157` | A4 (210 × 297 mm) | 3 × 11 (33) | 64.00 × 24.30 | 14.85 / 6.40 | 66.60 / 24.30 | Primary Stock L7157, Generic / Third-Party Packs 33-up A4 (64×24mm) | [Spec](https://csvlabelmaker.com/templates/a4-l7157) |
| `J8160` | A4 (210 × 297 mm) | 3 × 7 (21) | 63.50 × 38.10 | 15.10 / 7.20 | 66.00 / 38.10 | Avery® EU/UK J8160, Avery® EU/UK L7160, Herma® 4360 | [Spec](https://csvlabelmaker.com/templates/a4-j8160) |
| `J8163` | A4 (210 × 297 mm) | 2 × 7 (14) | 99.10 × 38.10 | 15.10 / 4.65 | 101.60 / 38.10 | Avery® EU/UK J8163, Avery® EU/UK L7163, Herma® 4361 | [Spec](https://csvlabelmaker.com/templates/a4-j8163) |
| `L4736` | A4 (210 × 297 mm) | 4 × 12 (48) | 45.70 × 21.20 | 21.30 / 9.75 | 48.25 / 21.20 | Primary Stock L4736, Generic / Third-Party Packs 48-up A4 (46×21mm) | [Spec](https://csvlabelmaker.com/templates/a4-l4736) |
| `3474` | A4 (210 × 297 mm) | 3 × 10 (30) | 70.00 × 29.70 | 0.00 / 0.00 | 70.00 / 29.70 | Primary Stock 3474, Generic / Third-Party Packs 30-up A4 (70×30mm) | [Spec](https://csvlabelmaker.com/templates/a4-3474) |
| `4×6" Thermal` | 101.6 × 152.4 mm Roll | 1 × 1 (1) | 101.60 × 152.40 | 0.00 / 0.00 | 101.60 / 152.40 | Rollo® / Munbyn® 4×6 Fanfold, Rollo® / Munbyn® ITPP941 4×6, Zebra® 10010034 | [Spec](https://csvlabelmaker.com/templates/thermal-4x6) |
| `4×2" Thermal` | 101.6 × 50.8 mm Roll | 1 × 1 (1) | 101.60 × 50.80 | 0.00 / 0.00 | 101.60 / 50.80 | Generic Thermal Stock 4×2" Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-4x2) |
| `4×3" Thermal` | 101.6 × 76.2 mm Roll | 1 × 1 (1) | 101.60 × 76.20 | 0.00 / 0.00 | 101.60 / 76.20 | Generic Thermal Stock 4×3" Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-4x3) |
| `4×1" Thermal` | 101.6 × 25.4 mm Roll | 1 × 1 (1) | 101.60 × 25.40 | 0.00 / 0.00 | 101.60 / 25.40 | Generic Thermal Stock 4×1" Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-4x1) |
| `3×2" Thermal` | 76.2 × 50.8 mm Roll | 1 × 1 (1) | 76.20 × 50.80 | 0.00 / 0.00 | 76.20 / 50.80 | Rollo® / Munbyn® 3×2 Thermal, Rollo® / Munbyn® 76×51 mm, Zebra® 3×2 Direct Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-3x2) |
| `3×1" Thermal` | 76.2 × 25.4 mm Roll | 1 × 1 (1) | 76.20 × 25.40 | 0.00 / 0.00 | 76.20 / 25.40 | Generic Thermal Stock 3×1" Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-3x1) |
| `2.25×1.25" FBA` | 57.1 × 31.8 mm Roll | 1 × 1 (1) | 57.15 × 31.75 | 0.00 / 0.00 | 57.15 / 31.75 | Rollo® / Munbyn® 2.25×1.25 FBA, Rollo® / Munbyn® 57×32 mm, Zebra® 10010037 | [Spec](https://csvlabelmaker.com/templates/thermal-2-25x1-25) |
| `2×1" Barcode` | 50.8 × 25.4 mm Roll | 1 × 1 (1) | 50.80 × 25.40 | 0.00 / 0.00 | 50.80 / 25.40 | Rollo® / Munbyn® 2×1 Thermal, Rollo® / Munbyn® 51×25 mm, Zebra® 10010035 | [Spec](https://csvlabelmaker.com/templates/thermal-2x1) |
| `2×2" Square` | 50.8 × 50.8 mm Roll | 1 × 1 (1) | 50.80 × 50.80 | 0.00 / 0.00 | 50.80 / 50.80 | Generic Thermal Stock 2×2" Square | [Spec](https://csvlabelmaker.com/templates/thermal-2x2) |
| `2.25×4" Thermal` | 57.1 × 101.6 mm Roll | 1 × 1 (1) | 57.15 × 101.60 | 0.00 / 0.00 | 57.15 / 101.60 | Generic Thermal Stock 2.25×4" Thermal | [Spec](https://csvlabelmaker.com/templates/thermal-2-25x4) |
| `1.5×1" Mini` | 38.1 × 25.4 mm Roll | 1 × 1 (1) | 38.10 × 25.40 | 0.00 / 0.00 | 38.10 / 25.40 | Generic Thermal Stock 1.5×1" Mini | [Spec](https://csvlabelmaker.com/templates/thermal-1-5x1) |
| `100×150mm` | 100.0 × 150.0 mm Roll | 1 × 1 (1) | 100.00 × 150.00 | 0.00 / 0.00 | 100.00 / 150.00 | Zebra® / Munbyn® 100×150 mm Thermal, Rollo® / Betckey® 100×150 mm Metric 4×6 | [Spec](https://csvlabelmaker.com/templates/thermal-100x150mm) |
| `50×30mm` | 50.0 × 30.0 mm Roll | 1 × 1 (1) | 50.00 × 30.00 | 0.00 / 0.00 | 50.00 / 30.00 | Generic Thermal Stock 50×30mm | [Spec](https://csvlabelmaker.com/templates/thermal-50x30mm) |
| `60×40mm` | 60.0 × 40.0 mm Roll | 1 × 1 (1) | 60.00 × 40.00 | 0.00 / 0.00 | 60.00 / 40.00 | Generic Thermal Stock 60×40mm | [Spec](https://csvlabelmaker.com/templates/thermal-60x40mm) |
| `DK-1201` | 90.0 × 29.0 mm Roll | 1 × 1 (1) | 90.00 × 29.00 | 0.00 / 0.00 | 90.00 / 29.00 | Brother® Genuine DK-1201, Brother® Genuine DK-11201, Betckey® DK-1201 Replacement | [Spec](https://csvlabelmaker.com/templates/brother-dk-1201) |
| `DK-1202` | 62.0 × 100.0 mm Roll | 1 × 1 (1) | 62.00 × 100.00 | 0.00 / 0.00 | 62.00 / 100.00 | Brother® Genuine DK-1202, Brother® Genuine DK-11202, Betckey® DK-1202 Replacement | [Spec](https://csvlabelmaker.com/templates/brother-dk-1202) |
| `DK-1204` | 54.0 × 17.0 mm Roll | 1 × 1 (1) | 54.00 × 17.00 | 0.00 / 0.00 | 54.00 / 17.00 | Hardware Cartridge DK-1204 | [Spec](https://csvlabelmaker.com/templates/brother-dk-1204) |
| `DK-1208` | 90.0 × 38.0 mm Roll | 1 × 1 (1) | 90.00 × 38.00 | 0.00 / 0.00 | 90.00 / 38.00 | Hardware Cartridge DK-1208 | [Spec](https://csvlabelmaker.com/templates/brother-dk-1208) |
| `DK-1209` | 62.0 × 29.0 mm Roll | 1 × 1 (1) | 62.00 × 29.00 | 0.00 / 0.00 | 62.00 / 29.00 | Brother® Genuine DK-1209, Brother® Genuine DK-11209, Betckey® DK-1209 Replacement | [Spec](https://csvlabelmaker.com/templates/brother-dk-1209) |
| `DK-1241` | 102.0 × 152.0 mm Roll | 1 × 1 (1) | 102.00 × 152.00 | 0.00 / 0.00 | 102.00 / 152.00 | Brother® Genuine DK-1241, Brother® Genuine DK-11241, Betckey® DK-1241 4×6 | [Spec](https://csvlabelmaker.com/templates/brother-dk-1241) |
| `DK-2205` | 62.0 × 50.0 mm Roll | 1 × 1 (1) | 62.00 × 50.00 | 0.00 / 0.00 | 62.00 / 50.00 | Hardware Cartridge DK-2205 | [Spec](https://csvlabelmaker.com/templates/brother-dk-2205) |
| `Dymo 30252` | 88.9 × 28.6 mm Roll | 1 × 1 (1) | 88.90 × 28.57 | 0.00 / 0.00 | 88.90 / 28.57 | Dymo® Genuine 30252, Dymo® Genuine S0722370, Betckey® 30252 Replacement | [Spec](https://csvlabelmaker.com/templates/dymo-30252) |
| `Dymo 30256` | 101.6 × 58.7 mm Roll | 1 × 1 (1) | 101.60 × 58.70 | 0.00 / 0.00 | 101.60 / 58.70 | Dymo® Genuine 30256, Dymo® Genuine S0722430, Betckey® 30256 Replacement | [Spec](https://csvlabelmaker.com/templates/dymo-30256) |
| `Dymo 30334` | 57.1 × 31.8 mm Roll | 1 × 1 (1) | 57.15 × 31.75 | 0.00 / 0.00 | 57.15 / 31.75 | Dymo® Genuine 30334, Dymo® Genuine S0722540, Betckey® 30334 FBA FNSKU | [Spec](https://csvlabelmaker.com/templates/dymo-30334) |
| `Dymo 30336` | 54.0 × 25.4 mm Roll | 1 × 1 (1) | 53.98 × 25.40 | 0.00 / 0.00 | 53.98 / 25.40 | Dymo® Genuine 30336, Dymo® Genuine S0722550, Betckey® 30336 Replacement | [Spec](https://csvlabelmaker.com/templates/dymo-30336) |
| `Dymo 30321` | 88.9 × 35.6 mm Roll | 1 × 1 (1) | 88.90 × 35.56 | 0.00 / 0.00 | 88.90 / 35.56 | Hardware Cartridge Dymo 30321 | [Spec](https://csvlabelmaker.com/templates/dymo-30321) |
| `Dymo 4XL` | 104.0 × 159.0 mm Roll | 1 × 1 (1) | 104.00 × 159.00 | 0.00 / 0.00 | 104.00 / 159.00 | Dymo® Genuine 1744907, Dymo® Genuine S0904980, Betckey® 1744907 4×6 | [Spec](https://csvlabelmaker.com/templates/dymo-1744907) |

## Disclaimer

Brand names and stock codes (such as Avery®, OnlineLabels®, SheetLabels®, WorldLabel®, Herma®, Rollo®, Zebra®, Brother®, Dymo®) are trademarks of their respective owners and are included solely for physical dimensional compatibility reference.

## License

MIT License — see [LICENSE](./LICENSE).
