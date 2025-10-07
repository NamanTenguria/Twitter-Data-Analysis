# #MeToo Twitter Impact Analysis

A Jupyter-based exploration of how the #MeToo movement unfolded on Twitter. The notebook analyses engagement metrics, sentiment, emotional tone, and geographic distribution to understand how social media amplified the conversation around sexual harassment and assault.

## Dataset
- Expected file: `metoohate.csv` (CSV with tweets and metadata)
- Location: place the file in `data/metoohate.csv`
- The dataset is not distributed with this repository. Ensure you have the right to use the data before running the notebook.
- Source reference: https://www.kaggle.com/datasets/rahulgoel1106/hatred-on-twitter-during-metoo-movement

## Quick Start
1. Create and activate a Python 3.11+ environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter lab` or `jupyter notebook`
4. Open `metoo-twitter-impact-analysis.ipynb` and run cells sequentially.

## Notes on Reproducibility
- The notebook downloads NLTK resources (`wordnet`, `punkt`, `stopwords`) at runtime. The first execution may take additional time.
- NRCLex relies on the NRC Emotion Lexicon; the package fetches the lexicon on first use.

## Repository Layout
- `metoo-twitter-impact-analysis.ipynb` – main analysis notebook
- `data/` – expected dataset location (kept in version control with `.gitkeep`)
- `requirements.txt` – Python dependencies for the notebook environment

## Contributing
Feel free to open issues or pull requests with improvements, visualisations, or extended analysis.
