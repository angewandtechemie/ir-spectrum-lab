# IR Spectrum Lab (赤外スペクトル簡易解析)

[日本語](README.md) | [English](README.en.md)

A browser-based infrared (IR) absorption spectrum analyzer for students. Load JASCO FT-IR `.jws` files directly in the browser and run automatic peak detection, peak tables, and a one-page A4-landscape report PNG — fully offline.

- Structure: single HTML file (HTML + CSS + JavaScript bundled in one file)
- Backend: JavaScript + Canvas 2D API
- Run: open `index.html` in a browser (works offline)
- Data: analysis results can be saved as JSON. All measurement data is processed inside the file and never sent anywhere.

## Usage

1. Download `index.html` and open it in a browser (Chrome/Edge recommended)
2. Load a `.jws` (JASCO) or `.txt`/`.csv` file via "Select file to analyze"
3. Adjust absorption detection sensitivity with the "Detection sensitivity level" (Lv.1–10, default Lv.9)
4. Click inside the plot to mark peaks manually
5. "Save as PNG" exports a one-page A4-landscape report (spectrum + peak table + numbered peak labels)

The bundled `sample.jws` is sample spectrum data; a report sample is provided as `sample_report_example.png`.
