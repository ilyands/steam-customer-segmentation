# Steam Customer Segmentation

Segmenting Steam users by how they buy and play, using unsupervised learning (K-Means, validated with hierarchical clustering and DBSCAN), and turning each segment into a marketing recommendation.

**Dataset:** [Steam Video Games (Kaggle)](https://www.kaggle.com/datasets/tamber/steam-video-games), 200,000 records of game purchases and hours played from 12,393 users and 5,155 games. The file has no header and no prices, so "purchase" means *the game is in the user's library* (free games included).

## What's inside

1. **Exploration:** shape, types, missing values, duplicates, descriptive statistics and charts.
2. **Preparation:** cleaning, aggregation from records to one row per user (5 behavioral features), log transform and standardization, with the rationale for every decision.
3. **Modeling:** K-Means (K = 5, chosen with elbow, silhouette and business criteria), validated with seed stability, Ward hierarchical clustering, DBSCAN and a correlated-feature sensitivity check.
4. **Interpretation:** automatic, order-independent naming of the clusters; profile table, heatmap, characteristic games and a description of each segment.
5. **Business recommendations:** goal, strategy and promotions per segment, retention priorities, missing data and limitations.

## Results

| Segment | % of users | % of all games | % of hours played | Typical profile |
|---|---|---|---|---|
| Casual Samplers | 37% | 4% | 0.8% | 1 game (often free), ~2.5 h |
| Dedicated Players | 22% | 7% | 38.6% | 2 games, ~193 h, 93% of time in one game |
| Accumulators | 16% | 9% | 1.0% | ~4 games, play 43% of them |
| Active Collectors | 16% | 78% | 59.6% | ~26 games, ~566 h, spread across titles |
| Non-Playing Buyers | 8% | 2% | 0% | own games but never played |

- Active Collectors and Dedicated Players are **38% of users but 98% of all hours**.
- A big library does not mean heavy play: Dedicated Players play more per game (107 h) than Collectors (29 h) with a fraction of the library.
- **Validation:** silhouette 0.46; ARI ≥ 0.999 across random seeds; ARI 0.67 against Ward (moderate agreement, since users form a continuum rather than isolated groups); DBSCAN fails on this data (35 micro-groups with 22% noise, or one dominant cluster) and is discarded.

**Limitations:** no prices, dates or real spending; hours are cumulative; segments overlap at the edges and are best read as typical profiles. Recommendations are hypotheses to validate with A/B tests.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook steam_customer_segmentation.ipynb
```

Or open the notebook in VS Code and select a Python kernel. The data file must stay at `data/steam-200k.csv`.

> The notebook is already executed, so GitHub shows all outputs and charts without running anything. Runtime is under a minute; results are reproducible (`random_state=42`).

**Tools:** Python, pandas, NumPy, scikit-learn, SciPy, matplotlib, seaborn.
