# Module 2 — House Prices: предобработка и регрессия

**Автор:** Ожогин Валентин Викторович | **Группа:** АСОиУбз-23-1 | **Дата:** 09-12-2026

## Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) |
|---|---|---|---|---|
| Linear Regression | 0.1388 | 0.0941 | 0.8858 | $22 086 |
| Ridge | 0.1340 | 0.0910 | 0.8935 | $21 640 |
| **Lasso** | **0.1282** | 0.0885 | **0.9025** | **$21 066** |
| ElasticNet | 0.1284 | 0.0890 | 0.9022 | $21 071 |

**Лучшая модель:** Lasso (R² = 0.90). Время обучения: < 0.12 сек на модель.

## Структура проекта

```text
module-2-house-prices/
├── README.md
├── notebook.ipynb
├── requirements.txt
├── data/
│   ├── test.csv
│   ├── train.csv
│   └── house_prices_info.md
├── models/
│   ├── enet_model.pkl
│   ├── lasso_model.pkl
│   ├── ridge_model.pkl
│   ├── lr_model.pkl
│   ├── scaler.pkl
│   ├── feature_cols.json
│   └── metrics.json
└── examples/
    ├── eda_plots.png
    ├── residuals.png
    └── predictions_scatter.png
```
## Быстрый старт

import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/valek12f-maker/ml-course-ozhogin/main/module-2-house-prices/models"

model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/lasso_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/scaler.pkl").content))
features = requests.get(f"{BASE_URL}/feature_cols.json").json()

print("Модель Lasso успешно загружена!")