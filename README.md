# Thompson Sampling — Multi-Armed Bandit (Python)

This repository contains a Jupyter Notebook implementation of Thompson Sampling for the Multi-Armed Bandit problem. The notebook is designed as an educational, reproducible demonstration using a click-through dataset of 10 ads.

## Project structure

- `thompson_sampling.ipynb` — Main notebook that: 
  - Loads `Ads_CTR_Optimisation.csv` (binary click data for 10 ads),
  - Implements a Thompson Sampling class (Beta-Bernoulli model),
  - Runs the algorithm across simulated users,
  - Produces visualizations and comparative analyses vs Epsilon-Greedy and UCB,
  - Provides learning/process and regret analyses.

- `Ads_CTR_Optimisation.csv` — Dataset (each row = user, each column = ad, values 0/1 indicating click).

## Requirements

This project uses standard scientific Python libraries. Minimal tested requirements:

- Python 3.8+ (3.10 recommended)
- numpy
- pandas
- matplotlib
- seaborn
- scipy

You can install the required packages (recommended to use a virtual environment):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install numpy pandas matplotlib seaborn scipy
```

## How to run

Open the `thompson_sampling.ipynb` notebook in Jupyter Notebook / JupyterLab or VS Code and run the cells sequentially. The notebook includes data loading, algorithm implementation, and many visualizations. Expected runtime for the default configuration (10,000 users) is a few seconds to a few minutes depending on your machine.

Quick steps:

1. Ensure the `Ads_CTR_Optimisation.csv` file is in the same folder as the notebook.
2. Start Jupyter and open the notebook:

```powershell
jupyter lab
# or
jupyter notebook
```

3. Run cells from top to bottom. The notebook prints progress every 1,000 users and produces visualizations.

## Notebook highlights

- Clean, documented implementation of Thompson Sampling in the `ThompsonSampling` class.
- Visual analysis: true vs estimated CTR, selection frequency, cumulative rewards, regret, learning-window analysis, and comparison to Epsilon-Greedy and UCB.
- Metrics computed: total rewards, efficiency vs optimal, CTR estimation error (MAE), selection entropy.

## Tips & customization

- To reduce runtime for experimentation, decrease `n_users` in the notebook (e.g., 1,000).
- To reproduce results, the notebook sets NumPy and random seeds at the top.
- Try different priors by changing the initial `alpha`/`beta` values in the `ThompsonSampling` class.
- To test contextual variants, extend the dataset to include features and implement contextual bandits.

## License & attribution

This notebook was created for educational purposes and is based on the "Thompson Sampling" implementation commonly used in machine learning teaching materials. Adapt and reuse the code under your preferred license.

## Contact

If you have questions or suggestions, open an issue or send a message to the project maintainer.
