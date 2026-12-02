# Wordle Difficulty: Decision Tree vs. Random Forest

Can we predict whether a Wordle answer will be a **hard day** (players need more guesses than usual) using only properties of the word that are known before it's published?

📓 **[Open the notebook](wordle_difficulty.ipynb)**

## Results (held-out Nov–Dec 2022, 72 days)

| Model | Accuracy | Recall (hard) | ROC AUC |
|---|---|---|---|
| Baseline (always "easy") | 0.667 | 0.00 | 0.50 |
| Decision tree (depth 3) | 0.653 | 0.79 | 0.74 |
| Random forest (500 trees) | 0.667 | 0.75 | **0.80** |

**What makes a word hard:** rare letters (j q x z v k w f), uncommon letter sets, and repeated letters (*mamma, fluff, vivid*). The single tree's root split is simply *"does the word repeat a letter?"*

The test period was easier than training (33% vs 50% hard days). That drift is why accuracy at a 0.5 cut-off doesn't beat the baseline, even though both models rank days well (AUC).

## Approach
- **Target:** average guesses per day (fail = 7), labelled *hard* if above the training-period median (4.19)
- **Features:** word frequency, vowels, distinct letters, letter- and position-frequency scores, rare-letter count, one-letter "neighbour" words (the *_ATCH* trap), weekend
- **Validation:** time-based split (train Jan–Oct, test Nov–Dec). Hyperparameters tuned with 5-fold CV on the training set only.
- **Interpretation:** tree plot and rules, impurity importance, permutation importance on test

## Run it
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter notebook wordle_difficulty.ipynb
```

## Data
- `data/Problem_C_Data_Wordle.xlsx`: daily Wordle results for 2022 from the [2023 MCM Problem C](https://www.mathmodels.org/Problems/2023/MCM-C/index.html) (COMAP), collected from Twitter
- `data/unigram_freq.csv`: English word counts from the Google Web Trillion Word Corpus ([Kaggle: English Word Frequency](https://www.kaggle.com/datasets/rtatman/english-word-frequency))
