## Dataset

**Twitter US Airline Sentiment** (Crowdflower/Kaggle), 14,640 tweets about six U.S. airlines,
collected February 2015. Labels: negative / neutral / positive. License: CC BY-NC-SA 4.0
(classroom/non-commercial use). Fields such as `airline_sentiment_confidence`, `negativereason`,
`name`, `tweet_coord`, `tweet_location`, and `user_timezone` are excluded from modeling to prevent
target leakage and protect privacy — see `outputs/dataset_card.json` for the full governance record.

## How to run

```bash
git clone <this-repo-url>
cd <repo>
pip install -r requirements.txt
jupyter notebook MDI3003_Lab05_Tweet_Sentiment_Analysis.ipynb
```

Run all cells top-to-bottom in a clean kernel. The notebook recreates every file under `outputs/` and
`models/` from scratch (safe to delete and re-run).

## Method notes

- **Split & leakage:** a single fixed, stratified 80/20 train/test split (`random_state=42`) is frozen
  before any fitting; TF-IDF vectorizers are fit only inside `Pipeline` objects, and the test set is
  evaluated exactly once, after model selection.
- **Model selection:** by training-only 5-fold stratified CV macro F1 only (never by test performance).
- **Preprocessing:** minimal — URLs → `<URL>`, mentions → `<USER>`; negation, emojis, hashtags, and
  punctuation are preserved as sentiment-bearing signal.
- **Primary metric:** macro F1 (not accuracy), since classes are imbalanced (~63% negative).
- **Entity analysis:** airline-level sentiment/error breakdown, reported only above a predeclared
  minimum-support threshold (N ≥ 30), with N always shown alongside percentages.
- **Responsible use:** usernames, coordinates, and location/timezone are excluded from modeling and
  never displayed; sentiment shares are explicitly not claimed to represent full customer satisfaction
  or market share.

## Known limitations

Labels are crowd annotations and carry noise; sarcasm and short, ambiguous service queries are the main
remaining error sources (see `outputs/error_analysis.csv`); results reflect February 2015 Twitter
language and may not generalize to current social-media discourse without revalidation.
