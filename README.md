<img src=".github/project-cover.svg" width="100%" alt="Match Placement · Estimate PUBG placement from match statistics.">

[Analysis notebook](PUBG%20Game%20Winner%20Prediction.ipynb)

# PUBG match placement prediction

[Read the analysis notebook](PUBG%20Game%20Winner%20Prediction.ipynb)

This regression study estimates a player’s final placement percentile from match statistics. It compares linear regression with a random forest and examines features such as distance travelled and boosts used.

## Reproduce the analysis

1. Place the match dataset in the repository root as `pubg.csv`. The CSV is external and must include the target column `winPlacePerc`.
2. Open the notebook in Jupyter and check the imports in the setup cells.
3. Run the cells in order, starting with data loading and cleaning. Check available memory before loading the full CSV.

Read the model scores as regression metrics. They do not measure the percentage of matches where the model picked the winner.
