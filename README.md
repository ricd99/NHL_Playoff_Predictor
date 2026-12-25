# NHL Playoff Predictor

These notebooks document my full process of training a model to predict the playoff teams in the 2025-2026 NHL season. This analysis was performed in January 2026, and my model matched 13/16 of the teams that made the 2026 NHL playoffs (and I talk below about how this is not a good metric).

## Technologies

- Python
  - pandas
  - Matplotlib
  - scikit-learn
  - gradient boosted trees (XGBoost, LightGBM, CatBoost)

## My Process

I love watching hockey, but I swear I've always had a bit of a jinx. It really seemed like whenever I'd say one team would win a game, the other would always win. So, I wanted to build something that could help me make data-driven statements (!) in front of my friends to hopefully help me sound smarter!

- First, I collected season-level team data dating back to the 2008-2009 season from moneypuck.com, performed some initial data exploration, and developed a few approaches to make predictions using this dataset. In addition, playoff appearance was not in the MoneyPuck dataset, so I manually collected that data myself.
- For feature engineering, I tried: doing nothing (i.e. just doing the minimal amount of preprocessing for the prediction algorithms to run), manual feature engineering (by using visualizations and my (limited) domain knowledge), and feature selection using scikit-learn's RFECV.
- For the model, I tried logistic regression, SVMs, K-neighbours, decision trees, random forest, gradient-boosted trees, and stacking.

The final model is a logistic regression (with scikit-learn's default L2 regularization) trained on all 97 features of a minimally preprocessed dataset. It is trained on the 2008-2009 to 2024-2025 seasons and tested on 2025-2026. I also tried RFECV, which narrowed the data down to 3 features (goals for, goals against, and high-danger goals against, all per game).

I also uploaded the datasets I created to Kaggle, and they got a modest amount of attention there:

- [NHL team data by season](https://www.kaggle.com/datasets/ryanhdar/nhl-team-data-by-season-2015-christmas-2025)
- [NHL team data by season with playoff appearance column](https://www.kaggle.com/datasets/ryanhdar/nhl-team-data-and-playoff-result)

## 2026 update: 13/16 playoff teams correct

**I correctly predicted 13/16 of the 2026 NHL playoff teams!** This is not a good metric, as I did not consider division/wild card configurations. Still, this is a fun way to compare my model and shows it could be worth working on further (as a baseline, predicting the 2026 playoff teams to be the 2025 playoff teams results in a 10/16 score).

### Hits (13)

- **East (6/8):** Tampa, Pittsburgh, Carolina, Montreal, Boston, Philadelphia
- **West (7/8):** Colorado, Dallas, Minnesota, Vegas, LA, Utah, Edmonton

### False positives (3)

Teams I predicted to make the playoffs that missed.

| Team       | My odds | My league rank | My conference rank | Actual finish                           |
| ---------- | ------- | -------------- | ------------------ | --------------------------------------- |
| Washington | 99.0%   | 4/32           | 2/16 East          | 4 points out, 3rd in the East wild card |
| Islanders  | 75.8%   | 9/32           | 6/16 East          | 8 points out, 6th in the East wild card |
| Winnipeg   | 15.5%   | 20/32          | 7/16 West          | 8 points out, 6th in the West wild card |

### False negatives (3)

Teams I predicted to miss the playoffs that made it.

| Team    | My odds | My league rank | My conference rank | Actual finish                             |
| ------- | ------- | -------------- | ------------------ | ----------------------------------------- |
| Buffalo | 33.6%   | 16/32          | 10/16 East         | 14 points clear, 1st in the Atlantic      |
| Ottawa  | 17.4%   | 19/32          | 13/16 East         | 4 points clear, 2nd in the East wild card |
| Anaheim | 0.04%   | 30/32          | 14/16 West         | 6 points clear, 3rd in the Pacific        |

## Original results (January 2026)

Finding a way to measure my results is not the most straightforward, as sports odds can change dramatically in just a few games. I decided a reasonable metric was to see how closely my predictions resembled moneypuck.com, a site whose predictions are relied upon by many fantasy hockey general managers and sports betters. Against the labels that are saved in `data/intermediate/playoff.csv`, taking the model's top 8 teams in each conference matches 13/16 teams that moneypuck also predicted to make the playoffs as of January 2026, which is not bad!.

My model's percentage odds can be viewed at the bottom of the final_model.ipynb file inside the notebooks folder. Unfortunately, but unsurprisingly and accurately, my Canucks are dead last.

## Next steps

The main addition I want to make to this project is to integrate a real-time data pipeline. This way, the model constantly gets fresh data from the newest NHL games, and it can update its playoff odds in real-time. Adding division/wild card considerations is also obviously important.
