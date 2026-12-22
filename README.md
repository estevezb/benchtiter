# BenchTiter — Biology Lab Companion

**BenchTiter** is a browser-based quantitative companion for introductory biology laboratories. It helps students build intuition for metric orders of magnitude, practice unit conversions, choose appropriate labware, calculate dilutions, check water-mass accuracy and precision, and plot replicate lab data.

## Current Tools (`v0.2.1`)

1. **Units, Labware & Dilutions**
   - **1A. Metric Scale & Orders of Magnitude:** Click-to-place ordering trainer (`10⁻⁹` to `10³`, ×1,000 steps) anchored around the base unit (`liter`, `gram`, or `meter`) with category selection or randomization and 2-try directional hints.
   - **1B. Metric Unit Conversion Trainer:** Volume (`L`, `mL`, `µL`) and mass (`g`, `mg`, `µg`) conversion trainer with 2-try hints before showing worked math.
   - **1C. Basic Labware Selector:** Volume-to-tool practice covering a `3 mL` disposable plastic transfer pipette, `10 / 25 / 50 / 100 mL` graduated cylinders, and `100 mL` beaker / Erlenmeyer flask comparisons.
   - **1D. Dilution Calculator & Serial Dilution Builder:** Single dilutions ($C_1V_1 = C_2V_2$) and multi-tube serial dilution tables with 2-try scaffolding, `Copy Table`, and `Export CSV`.
2. **Micropipettes**
   - Isolated `P10`, `P20`, `P200`, and `P1000` range checker and interactive 3-digit dial trainer with 2-try hints.
3. **Water-Mass Check**
   - Accuracy (`% error`) and precision (`SD`, `%CV`) evaluator with prediction-first 2-try feedback, editable allowed error (`±%`), multi-vessel side-by-side comparison table, `Copy Table`, and `Export CSV`.
4. **Live Counter**
   - Placeholder (*Tool still in development*).
5. **Data Plotter**
   - Editable multi-column table with Excel/Google Sheets paste support, student-selectable X and Y axes, **Bar + Dots** and **Line + Dots** SVG charts, negative Y-value support, `±1 SD` error bars (when $n \ge 2$), group summary statistics, `Copy Table`, `Export CSV`, and `.png` plot download.

## Technical & Privacy Notes

- **100% Client-Side:** Runs entirely inside the user's web browser from a single `index.html` file with zero external JavaScript/CSS libraries and zero backend servers.
- **Zero PII & Zero Tracking:** No logins, cookies, analytics, or student data collection. Closing or refreshing the browser tab clears entered data unless exported locally by the user.
- **Offline Ready:** All calculations, SVG plots, audio cues, and fallback icons run locally without an internet connection.

## Copyright & Terms of Use

**Copyright © 2026 Brian Estevez. All Rights Reserved.**

This tool is made available free to use in the browser for educational purposes and is provided **"as is"**, without warranty of any kind, express or implied. No permission is granted to copy, modify, redistribute, or use the source code or instructional content commercially without prior written consent from the copyright holder.

## Third-Party Media Credits

Optional header thumbnails in `index.html` link directly to their source pages on Wikimedia Commons (with built-in offline SVG fallbacks):

- `Metric_Prifixes.png` — https://commons.wikimedia.org/wiki/File:Metric_Prifixes.png
- `Pipette_gallery.jpg` — https://commons.wikimedia.org/wiki/File:Pipette_gallery.jpg
- `Precision_versus_accuracy.svg` — https://commons.wikimedia.org/wiki/File:Precision_versus_accuracy.svg
- `Diluting_a_solution_in_a_graduated_cylinder.png` — https://commons.wikimedia.org/wiki/File:Diluting_a_solution_in_a_graduated_cylinder.png

Each linked image remains subject to its respective author attribution and license on Wikimedia Commons.
