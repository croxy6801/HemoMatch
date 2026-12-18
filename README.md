# HemoMatch — Blood Compatibility Checker & Clinical ML Suite

Interactive hospital-grade **Red & White** web application built from `Blood_Compatibility_Checker_Optimized_(1).ipynb`.

## Features
1. **Interactive Hero & Quick-Check**: Animated ECG & arterial contour SVG background, cursor-reactive spotlight, instant ABO/Rh donor-recipient verifier, and 3 interactive clinical cards.
2. **ABO/Rh Red Cell Compatibility (`ABO/Rh Compatibility`)**: Deterministic rule check (`O-` to `AB+`) with antigen explanation, compatible donor/recipient lists, and clickable 8×8 compatibility matrix (27 valid pairs).
3. **Donor Return Predictor (`Donor Return Predictor`)**: Live RFMT input validation (`Frequency >= 1` whole integer, `Recency <= Time`, `Monetary = 250 × Frequency` redundancy detection), real-time calculation of 6 engineered features (`Freq_per_Month`, `Recency_Ratio`, `Recency_x_Freq`, `Log_Recency`, `Log_Frequency`, `Recency_Binned`), and scoring across 15 models.
4. **15-Model Benchmark (`15-Model Benchmark`)**: Filterable and sortable comparison of 14 individual classifiers + the 7-model Soft Voting Ensemble, Chart.js benchmark & Random Forest feature importance charts, `GridSearchCV` hyperparameter grids, and confusion matrix inspector.
5. **Batch CSV Analyzer (`Batch CSV Analyzer`)**: Client-side `.csv` / `.tsv` screening, sample hospital batch loader, compatibility + RFMT scoring, and `uploaded_dataset_results.csv` export.
6. **Terms & Conditions & Privacy Policy**: Built-in clinical governance and zero-retention privacy policy reader accessible from the landing footer.

## Deploy on Vercel
This repository includes [`vercel.json`](./vercel.json) preconfigured as a zero-build static site (`framework: null`, `outputDirectory: "."`, `cleanUrls: true`).

1. Import the `HemoMatch` repository in [Vercel](https://vercel.com/new).
2. Leave **Framework Preset** as `Other` (or auto-detected from `vercel.json`), **Build Command** empty, and **Output Directory** as `.`.
3. Click **Deploy**.

## Running Locally
Open `index.html` directly in your browser, or run:
```powershell
.\server.ps1
```
Then visit `http://localhost:3004/` (or pass `-port <port>`).
