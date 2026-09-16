# 🌱 AgroX — Plant Hybridization Prediction

**1st place, AI Hackathon (January 2026)** · Team of 4

AgroX is a machine learning platform that predicts how readily plant genera hybridize, based on ecological, reproductive, and genome-size traits, and ranks promising genus crosses for Algeria's drought and salinity stress zones.

## Highlights

- **Data:** 1,772 plant genera with traits such as perenniality, woodiness, mating system, pollination syndrome, Red List status, temperature, and genome size (C-value), plus family- and genus-level phylogenetic trees.
- **Preprocessing:** heavy missing data handled with phylogenetic distance-weighted imputation (Newick trees via Biopython), family-level features, iterative imputation (ExtraTrees), and standardization.
- **Hybridization propensity model:** scikit-learn Random Forest pipeline, **R² = 0.74 on a held-out 20% test set**.
- **Pair success model:** Random Forest over genus pairs, using 64-dimensional trait embeddings (PCA) and phylogenetic similarity, with trait-improvement forecasts for breeders.
- **Dashboard:** Streamlit + Plotly app with a trait analyzer, pair hybridization tester, best-pair rankings, and a scenario designer for Algerian climate zones.

## Project structure

```
PreProcess/                          # raw data, phylogenetic trees, preprocessing script
Hybridization_Propensity_Predictor/  # propensity model training and metrics
PairHybrid_Predictor/                # pair dataset, embeddings, pair model, demo
views/                               # Streamlit dashboard (index.py + pages/)
Algeria_Adapted_Analysis             # link to Algeria-specific analysis files
```

## Getting started

Requires Python 3.10+.

```bash
pip install numpy pandas scikit-learn scipy biopython joblib tqdm streamlit plotly

# 1. (Optional) Re-run preprocessing; processed CSVs are already included
cd PreProcess && python pre_processor.py && cd ..

# 2. Train the hybridization propensity model
cd Hybridization_Propensity_Predictor && python HybProp_Predictor.py && cd ..

# 3. Build embeddings and train the pair model
cd PairHybrid_Predictor && python full_hybrid_pipeline.py && cd ..

# 4. Launch the dashboard
streamlit run views/index.py
```

> Trained model files are too large for GitHub and are not included. Run steps 2 and 3 to train them locally.
