# Fake News Classification Project

This project compares multiple approaches for fake news detection using the datasets in `data/` and the notebooks in `notebooks/`.

The dataset used in this project can be downloaded from Kaggle:
https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset
Put the dataset into data/ folder

The workflow includes:

- Exploratory data analysis
- Classical machine learning with TF-IDF
- Neural text classification with LSTM
- Transformer-based classification with BERT

## Project Structure

- `data/` - source datasets (`Fake.csv`, `True.csv`) - Not on github because of dataset size
- `notebooks/` - analysis and model notebooks
- `requirements.txt` - Python dependencies for local development

If you want to recreate the raw data locally, download the Kaggle dataset above and place the CSV files in `data/`.

## Important Note About BERT

The BERT notebook is intended to run in Google Colab, not on a local CPU-only setup.

Use Colab for `notebooks/BERT.ipynb` because it is much better suited for the memory and compute demands of transformer fine-tuning.

## Local Setup

Create a fresh virtual environment manually and install the requirements from `requirements.txt`.

### Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

After installing the dependencies, launch Jupyter and open the notebooks you want to run.

```bash
jupyter notebook
```

## How to Use the Notebooks

- `notebooks/EDA.ipynb` - data exploration and visualization
- `notebooks/TF-IDF.ipynb` - TF-IDF plus classical machine learning baseline
- `notebooks/LSTM.ipynb` - deep learning model based on LSTM
- `notebooks/BERT.ipynb` - transformer model, recommended to run in Google Colab

## Colab Workflow for BERT

1. Upload or open `notebooks/BERT.ipynb` in Google Colab.
2. Make sure the runtime uses a GPU if available.
3. Install the packages listed in `requirements.txt` or the notebook-specific dependencies if you adapt the notebook for Colab.
4. Run the notebook cells from top to bottom.

## Results Files

The notebooks generate or reference result files such as:

- `notebooks/tfidf_results.csv`
- `notebooks/lstm_results.csv`
- `notebooks/bert_results.csv`

## Recommended Workflow

1. Create a new virtual environment manually.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run EDA, TF-IDF, and LSTM locally.
4. Run BERT in Google Colab.

## Dependencies

The project uses libraries such as pandas, scikit-learn, TensorFlow, transformers, and Jupyter. All required packages are listed in `requirements.txt`.