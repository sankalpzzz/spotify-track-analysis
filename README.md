# Spotify Track Analysis

A concise exploratory data analysis (EDA) project exploring a dataset of Spotify tracks.

This repository contains a Jupyter notebook with charts, summary statistics, and observations about track features such as danceability, energy, valence, tempo and popularity.

## Contents

- `EDA_Analysis_Spotify.ipynb` — main Jupyter notebook performing the EDA and visualizations.
- `spotify_tracks.csv` — dataset of Spotify tracks used in the analysis.
- `spotify_data_description.csv` — column descriptions and metadata for the dataset.
- `Presentation_Spotify_EDA_Analysis_Sankalpa_Maji.pdf` — presentation summarizing findings.

## How to view

1. Install Python (3.8+) and Jupyter / Jupyter Lab or use an environment that supports notebooks (e.g., VS Code, Google Colab).
2. (Optional) Create and activate a virtual environment, then install common packages used for EDA:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install pandas matplotlib seaborn notebook jupyterlab
```

3. Open the notebook locally with:

```powershell
jupyter lab EDA_Analysis_Spotify.ipynb
# or
jupyter notebook EDA_Analysis_Spotify.ipynb
```

Or open `EDA_Analysis_Spotify.ipynb` directly in VS Code.

## Notes & scope

- The repository focuses on exploratory analysis only. It does not include model training or production code.
- Data files are provided in CSV format; no external API calls are required to reproduce the notebook outputs.

## Author

Sankalpa Maji
Team Hephaestus
*The Manhattan Project*

---

If you need help running the notebook or want a local walkthrough, open an issue or contact the repository owner directly.