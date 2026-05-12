# UCI Spambase — Multi-Model Benchmark Suite

Email Security: Side-by-side benchmark across linear, bagging, and boosting families on the UCI Spambase dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9294, f1=0.9293 |
| RandomForest | accuracy=0.9425, f1=0.9422 |
| ExtraTrees | accuracy=0.9501, f1=0.95 |
| HistGradientBoosting | accuracy=0.9457, f1=0.9457 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-05-22`) represent a synthetic retrospective demonstration timeline.
