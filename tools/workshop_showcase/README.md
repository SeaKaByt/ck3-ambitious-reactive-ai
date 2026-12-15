# Steam Workshop Showcase Generator

Generates 1920×1080 bilingual (English + Traditional Chinese) Steam Workshop preview PNGs from `cards.json` and `template.html` using headless Microsoft Edge.

## Usage
1. Drop your cropped CK3 screenshots into `screenshots/` (see `cards.json` for exact filenames, plus optional `bg_map.png` / `bg_map.jpg` for the blurred map backdrop).
2. Run `.\render.ps1` from this folder (or `.\render.ps1 -Lang tc -Card 01_coalitions` for a single card).
3. Collect the rendered `en_*.png` and `tc_*.png` files from `output/`.
