# Модуль 1 - Titanic

## Описание

Практическая работа по машинному обучению на датасете **Titanic - Machine Learning from Disaster**.

Цель работы - пройти полный цикл ML-проекта: от анализа и подготовки данных до обучения моделей, оценки качества и выполнения предсказаний.

## Что выполнено

1) Проведён EDA и построены визуализации
2) Обработаны пропущенные значения
3) Выполнен Feature Engineering
4) Закодированы категориальные признаки
5) Обучены модели **Logistic Regression**,  **Decision Tree**, **Random forest**, **XGBoost**, **LightGBM**.
6) Рассчитаны Accuracy, Precision, Recall, F1 и ROC-AUC
7) Построены Confusion Matrix и ROC-кривые
8) Выполнена интерпретация коэффициентов Logistic Regression и важности признаков Decision Tree
9) Реализована функция `predict_passenger()`
10) Выполнено 5 демонстрационных предсказаний
11) Модели сохранены в `.pkl`
12) Метрики и параметры сохранены в `.json`
13) Реализована загрузка модели из GitHub через raw-ссылку.

## Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | **0.8045** | **0.7833** | **0.6812** | **0.7287** | **0.8486** |
| Decision Tree | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 |

**Лучшая модель:** Logistic Regression (ROC-AUC = 0.8486)

**Дата обучения моделей:** 09.12.26

## Датасет

Titanic — Machine Learning from Disaster  
Источник: Kaggle  
https://www.kaggle.com/c/titanic  

## Структура

```text
module-1-titanic/
|- README.md
|- notebook.ipynb
|- requirements.txt
|- data/
|- models/
```

### Основные файлы

1) 'notebook.ipynb' - полный отчёт по Модулю 1
2) 'data/' - исходные данные
3) 'models/' - обученные модели и метаданные
5) 'requirements.txt' - зависимости проекта.

## Запуск

Установить зависимости:

```bash
pip install -r requirements.txt
```
После этого открыть `Titanic.ipynb` и выполнить ячейки последовательно.
