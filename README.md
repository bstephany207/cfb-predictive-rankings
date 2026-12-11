# Beyond the Committee: An Open, Predictive Ranking System for College Football

DATASCI 507 final project (University of Michigan) by Brendan Stephany.

College football's playoff field is chosen by a selection committee that publishes rankings but no formula. This project builds a fully transparent alternative: a predictive model in which every input has a public definition, turned into weekly team ratings and rankings, and tests whether those rankings predict games as well as the committee's and the AP poll's.

## Key results

Held-out test seasons 2024–2025 (1,501 FBS games), with 95% bootstrap intervals:

| Model | MAE (points) | Accuracy | Brier score |
|---|---|---|---|
| Home field only | 15.96 [15.33, 16.62] | 0.589 [0.564, 0.614] | 0.241 [0.237, 0.246] |
| Elo + home field | 13.47 [12.95, 14.02] | 0.700 [0.676, 0.722] | 0.194 [0.185, 0.204] |
| **My model** (ridge / logistic) | **13.20** [12.69, 13.74] | **0.706** [0.684, 0.728] | **0.192** [0.182, 0.201] |
| Vegas spread | 12.04 [11.56, 12.54] | 0.728 [0.706, 0.751] | 0.177 [0.168, 0.186] |

- **Engine accuracy.** The success-rate features significantly improve Elo's margin predictions (MAE −0.27 points, 95% CI −0.41 to −0.15). The Vegas spread remains significantly better than the model.
- **When to rank.** Graded on the same late-season games, weekly rankings improve steadily from 64.8% (week 1) to 70.1% (week 13) with no clear plateau.
- **Comparison with human rankings.** On 756 games following committee releases (2016–2025), the model's rankings picked 77.1% of winners and the committee's 77.8% (difference −0.7 points, 95% CI −2.9 to +1.5, McNemar p = 0.63). The model also matched the AP poll on 2,243 games.
- **2026 season** (untouched until the model was frozen): the same ordering holds: model 72.7% accuracy, Elo 72.0%, Vegas 74.6%.

The full write-up is in the IEEE-format report submitted with the project.

## Repository contents

```
cfb_predictive_rankings.ipynb   # the full pipeline: data, Elo, features, models, rankings, evaluation
requirements.txt                # Python packages
figures/                        # figures used in the report
  calibration.png               #   calibration of win probabilities, 2024-2025
  when_to_rank.png              #   week-by-week ranking accuracy and stability
  rq3_comparison.png            #   model vs. committee and AP poll
  margin_hist.png               #   distribution of final margins, 2015-2025
results/                        # model outputs (no raw CFBD data)
  weekly_ratings.csv            #   rating and rank for every team and week, 2016-2026
  rq3_paired_picks.csv          #   each ranking's pick and whether it was right, per release and game
  final_2026_rankings.csv       #   final 2026 ratings next to the committee's final ranking
```

## How to reproduce

1. **Get a free CFBD API key** at [collegefootballdata.com](https://collegefootballdata.com) (registration is free).
2. **Clone the repository and install the packages** (Python 3.10 or newer; developed on Python 3.14):
   ```
   git clone https://github.com/bstephany207/cfb-predictive-rankings.git
   cd cfb-predictive-rankings
   pip install -r requirements.txt
   ```
3. **Add your key.** Create a file named `.env` in the project folder containing one line:
   ```
   CFBD_API_KEY=your-key-here
   ```
   `.env` is listed in `.gitignore`, so your key is never committed.
4. **Run the notebook** top to bottom (Restart and Run All). The first run downloads the data, about 50 API calls, and caches every response as a CSV in `data/raw/`. Later runs read from the cache and make no API calls.

All random steps use a fixed seed (507), so a full run reproduces the numbers above and in the report.

## Method in brief

- **Data:** completed regular-season FBS-vs-FBS games from CFBD, 2012–2026, excluding 2020. Seasons 2012–2014 are used only to warm up Elo. Training: 2015–2023. Test: 2024–2025. 2026: an extra out-of-sample season.
- **Elo:** computed in-house (Elo, 1978) with a capped margin-of-victory bonus of my own design: wins by 7 or fewer update like plain Elo, the multiplier rises linearly to a maximum at 21 points, and it stays flat beyond. K = 60, home field = 55, maximum multiplier = 1.5, all chosen by Brier score on the training seasons only.
- **Features (all with public definitions):** Elo difference, a home-field indicator, and the difference in each team's rolling offensive and defensive success rate over its previous eight FBS games. CFBD's proprietary PPA statistics and Elo are not used as inputs.
- **Models:** ridge regression for the margin and logistic regression for the win probability. OLS, ridge, and LASSO differed by less than 0.01 points in season-based cross-validation.
- **Rankings:** each team's rating is its predicted margin against an average FBS team on a neutral field. Ratings for each season come from a model trained only on earlier seasons.
- **Evaluation:** paired bootstrap intervals and McNemar's exact test; the human-ranking comparison bootstraps whole releases.

## Data and terms of use

Data provided by [CollegeFootballData.com](https://collegefootballdata.com). In line with CFBD's terms, the raw API data are **not** included in this repository; the notebook downloads them with your own free key. The files in `results/` contain only this project's model outputs.

## Use of generative AI

Generative AI (Claude) helped write code, drafted text that I revised to match the findings, and suggested methods and references. All results come from code I ran, and every reference was checked against its published source, following the University of Michigan GenAI guidelines.
