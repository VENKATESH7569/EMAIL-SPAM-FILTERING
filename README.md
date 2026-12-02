# Email Spam Filtering

A notebook-based email classifier using TF-IDF features and a Random Forest model. It combines email subjects and messages to classify each record as spam or ham.

## Workflow

1. Load the Enron email dataset and fill missing subject/message text.
2. Combine the text fields and encode spam/ham labels.
3. Split data into training and test sets (75/25).
4. Fit TF-IDF on the training split and train a Random Forest classifier.
5. Inspect accuracy, the classification report, and confusion matrix.
6. Try the notebook's interactive email prediction example.

## Run locally

```bash
git clone https://github.com/VENKATESH7569/EMAIL-SPAM-FILTERING.git
cd EMAIL-SPAM-FILTERING
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open [Email.spam_filtering new.ipynb](Email.spam_filtering%20new.ipynb). The dataset, `enron_spam_data.csv`, is included in the repository.

## Evaluation

The notebook reports results for its own held-out split. These are experimental results, not a guarantee of performance on new email sources. The Random Forest currently has no fixed random seed, so results can vary between runs.

## Technology

Python, pandas, NumPy, scikit-learn, and Jupyter.
