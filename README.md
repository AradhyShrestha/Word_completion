# Next Word Predictor

An LSTM-based next-word prediction application built with Python, TensorFlow/Keras, and Streamlit. Enter a few words and the app uses the trained model to suggest likely next words.

## Project structure

Keep these files in the same project folder:

```text
Next-Word-Predictor/
├── app.py
├── lstm_model.h5
├── tokenizer.pkl
├── max_len.pkl
├── quote_dataset.csv
├── requirements.txt
└── README.md
```

### Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit user interface and prediction logic |
| `lstm_model.h5` | Trained TensorFlow/Keras model |
| `tokenizer.pkl` | Fitted Keras tokenizer used during training |
| `max_len.pkl` | Maximum input sequence length used for padding |
| `quote_dataset.csv` | Source dataset used by the training notebook; not required for prediction after the model files have been saved |
| `requirements.txt` | Python package dependencies |

> The app expects `max_len.pkl` to contain an integer and `tokenizer.pkl` to contain the fitted Keras `Tokenizer` object. The tokenizer, preprocessing rules, and padding length must match the ones used to train the model.

## Requirements

- Windows 10/11, Linux, or macOS
- Python 3.11 recommended
- The three saved model artifacts: `lstm_model.h5`, `tokenizer.pkl`, and `max_len.pkl`

## Setup on Windows with Conda

Open **Anaconda Prompt** in the project folder and run:

```bash
conda create -n next-word-predictor python=3.11 -y
conda activate next-word-predictor
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Download the NLTK tokenizer resources used by the app:

```bash
python -m nltk.downloader punkt punkt_tab
```

## Run the app

From the folder containing `app.py`, run:

```bash
streamlit run app.py
```

Streamlit will print a local URL in the terminal (normally `http://localhost:8501`). Open that address in your browser.

## How to use

1. Start the Streamlit app.
2. Enter a phrase or partial sentence in the text box.
3. Choose how many candidate words to display.
4. Select **Predict Next Word**.
5. The app displays the highest-ranked predicted word and other candidates with their model output scores.

The displayed scores come from the model's output probabilities. They are model scores, not guarantees that a suggested word is correct.

## Model and preprocessing notes

The application loads the saved Keras model and tokenizer; it does **not** train the model when Streamlit starts. The prediction code should use the same preprocessing steps and sequence-padding settings as the training notebook. In this project, the notebook uses lowercasing, NLTK word tokenization, removal of tokens in Python's `string.punctuation`, and pre-padding (`padding="pre"`).

If you retrain the model, save and replace all three artifacts together:

- `lstm_model.h5`
- `tokenizer.pkl`
- `max_len.pkl`

Do not mix a model with a tokenizer or maximum sequence length from a different training run.

## Troubleshooting

### `FileNotFoundError`

Make sure `app.py`, `lstm_model.h5`, `tokenizer.pkl`, and `max_len.pkl` are in the same folder. Run Streamlit from the project folder.

### Model loading or shape error

Check that the model, tokenizer, and maximum sequence length all come from the same training run. Also confirm that the model input expects the padded sequence length stored in `max_len.pkl`.

### NLTK `punkt` or `punkt_tab` error

Run:

```bash
python -m nltk.downloader punkt punkt_tab
```

### `ModuleNotFoundError`

Activate the project Conda environment and install the dependencies again:

```bash
conda activate next-word-predictor
python -m pip install -r requirements.txt
```

## Security note

Only load `tokenizer.pkl` and `max_len.pkl` from sources you trust. Python pickle files can execute code when loaded, so do not use pickle artifacts downloaded from unknown sources.

## Built with

- Python
- TensorFlow / Keras
- NumPy
- NLTK
- Streamlit
