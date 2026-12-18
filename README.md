# F1

Exploratory analysis of Formula 1 race data.

## Data

[Formula 1 Race Data](https://www.kaggle.com/datasets/jtrotman/formula-1-race-data) from Kaggle. The CSVs are not in the repo; download them into `data/`:

```sh
uv run kaggle datasets download jtrotman/formula-1-race-data -p data --unzip
```

## Run locally

```sh
uv sync
uv run --with jupyterlab jupyter lab notebooks/eda.ipynb
```

## Author

- Natalya Inichkina
