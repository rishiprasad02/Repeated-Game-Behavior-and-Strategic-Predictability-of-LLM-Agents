# Reproduction Instructions

## Run Experiments
1. Open run_repeated_games_experiments.py in a Google Colab session.
2. Fill in TAMU API credentials in Cell 1.
3. Run all cells.
4. Download pd_experiments.json and rps_experiments.json.

## Run Analysis
1. Open repeated_games_analysis.py in a Google Colab session.
2. Run the cell.
3. Upload pd_experiments.json and rps_experiments.json when prompted.
4. Download all PNG plots and CSV's generated.

## Variability in Results
Since the LLM agents are stochastic, they may produce different game play actions per round compared to my results.

## TAMU API Calls
Across both games, a total of 4,500 API calls will be made approximately. This may take 1-2 days.
The run_repeated_games_experiments.py can resume from a checkpointed JSON file. Simply upload pd_experiments.json or rps_experimens.json to the colab session
and resume the experiment.