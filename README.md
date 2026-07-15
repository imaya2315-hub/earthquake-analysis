# Earthquake Analysis & Prediction (1995–2023)

An end-to-end data science project analyzing global earthquake activity and building
machine learning models to predict earthquake magnitude, tsunami risk, likely
region, and future earthquake frequency.

## Overview

This project explores a dataset of significant global earthquakes (magnitude ≥ 6.5)
recorded between 1995 and 2023, sourced from the USGS earthquake catalog. It combines
exploratory data analysis with five supervised/time-series modeling case studies:

| # | Case Study | Task | Model |
|---|---|---|---|
| 1 | Magnitude Prediction | Regression | Random Forest Regressor |
| 2 | Tsunami Risk | Binary Classification | Random Forest Classifier |
| 3 | Yearly Earthquake Forecasting | Time Series / Regression | Linear Regression |
| 4 | Region/Country Prediction | Multi-class Classification | Random Forest Classifier |
| 5 | Earthquake-Prone Month Prediction | Time Series / Regression | Linear Regression |

## Repository Structure

```
earthquake-analysis/
├── data/
│   └── cleaned_earthquake_dataset.csv   # Cleaned, encoded, normalized dataset
├── notebooks/
│   └── earthquake_analysis.ipynb        # Full analysis, EDA, and 5 modeling case studies
├── requirements.txt
└── README.md
```

## Dataset

The dataset contains 106 significant earthquake events with the following key columns:

| Column | Meaning |
|---|---|
| `magnitude` | Strength/intensity of the earthquake |
| `date_time`, `Year`, `Month` | Timing of the event |
| `cdi` | Community Determined Intensity (normalized) |
| `mmi` | Modified Mercalli Intensity (normalized) |
| `alert` | USGS alert level (encoded) |
| `tsunami` | Whether the earthquake triggered a tsunami (1/0) |
| `sig` | USGS event significance score (normalized) |
| `nst`, `dmin`, `gap` | Seismic network reading quality metrics (normalized) |
| `depth`, `latitude`, `longitude` | Physical location of the epicenter |
| `location`, `country`, `continent` | Geographic labels |

The dataset in `data/` is already cleaned: missing values were median-imputed,
duplicates removed, numeric features normalized (Min-Max scaling), and categorical
fields (`alert`, `magType`, `net`) label-encoded. The cleaning pipeline itself is
documented (and shown, but not re-run) at the top of the notebook.

## Key Findings

- Earthquake **magnitude** can be estimated from seismic-reading features (`mmi`,
  `cdi`, `sig`) with a reasonably low mean absolute error, though the model's R² is
  modest given how few large events are in the sample.
- **Tsunami risk** is predicted with ~82% accuracy — magnitude and depth are the
  most important features, consistent with the geophysical intuition that shallow,
  high-magnitude, offshore events are the most tsunamigenic.
- **Country/region attribution** from physical readings is strongly tied to
  coordinates and depth, reflecting the geographic clustering of seismicity along
  fault lines and subduction zones.
- **Temporal forecasting** (yearly/monthly counts) shows only a mild trend in this
  window — a simple linear model captures the broad pattern, but a longer series or
  a seasonality-aware model (e.g., SARIMA) would likely generalize better.

**Caveat:** this dataset only contains *significant* earthquakes (magnitude ≥ 6.5)
and is relatively small (106 events), so results here demonstrate methodology rather
than a production-grade seismic risk model.

## Getting Started

```bash
git clone <this-repo-url>
cd earthquake-analysis
pip install -r requirements.txt
jupyter notebook notebooks/earthquake_analysis.ipynb
```

## Tech Stack

- **Data processing:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Modeling:** scikit-learn (Random Forest, Linear Regression)

## License

This project is released under the MIT License.
