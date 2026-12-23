<img src=".github/project-cover.svg" width="100%" alt="Match Placement, with the safe circle closing on a map of players">

# PUBG Match Placement

How much do a player's match statistics say about where they finish? This notebook trains two models to predict `winPlacePerc`, a placement score from 0 (last) to 1 (first).

[Open the notebook](PUBG%20Game%20Winner%20Prediction.ipynb)

## Results

| Model | R² on the test set |
|---|---|
| Linear regression | 0.8305 |
| **Random forest, 50 trees** | **0.9133** |

R² says how much of the variation in placement the model explains. It is not the share of winners it picked.

The strongest signals were **distance walked**, **boosts used** and **weapons picked up**. Players who keep moving and stay healed tend to last longer.

## How it was done

1. Loaded about 4.5 million rows, then removed the ID columns and one row with no result.
2. Took a sample of 100,000 rows to keep memory use down.
3. Split it 80/20 into training and test data, and scaled the features.
4. Trained both models on the same split and compared them.

## Run it

```bash
git clone https://github.com/abrar225/PUBG-Game-Winner-Prediction.git
cd PUBG-Game-Winner-Prediction
pip install jupyter pandas matplotlib seaborn scikit-learn
jupyter notebook
```

The data isn't included. Save the match data as `pubg.csv` in this folder. It must have a `winPlacePerc` column, as in Kaggle's [PUBG Finish Placement Prediction](https://www.kaggle.com/c/pubg-finish-placement-prediction) competition.
