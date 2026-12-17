# Is the game already decided?
*Predicting Victory in Professional League of Legends at the 15-Minute Mark*

This is my final project for DATA 201, and I looked at how much early-game performance can tell us about who is going to win a pro League of Legends match in the end. I examined the relationship between gold advantage and victory, using 9,224 games from the 2025 season. I also examined whether other performance metrics add anything to the prediction and whether a neural network actually provides any improvement over a logistic regression model.

Gold advantage alone at 15 minutes was actually a pretty good predictor of eventual victory. The neural network did just marginally better on the test set, with four more correct predictions out of 1,845 test games, but I'd go with logistic regression for this application, since it’s far simpler, more interpretable, and performs pretty much the same. The 15-minute mark can tell you a lot about how a game is going, but that doesn't necessarily mean it's time to call it GG.

This repo contains the finished Python notebook code, visualizations, model experiments, written analysis, and the compressed dataset.

## Final results

| Method | Test accuracy |
|---|---:|
| Majority-class benchmark (Blue wins) | 53.28% |
| Gold leader wins | 73.55% |
| Gold-only logistic regression | 73.39% |
| Four-predictor logistic regression | 73.93% |
| Neural network | 74.15% |

## Sources

- [Oracle's Elixir match data downloads](https://oracleselixir.com/tools/downloads)
- [Data and variable definitions](https://oracleselixir.com/definitions)
