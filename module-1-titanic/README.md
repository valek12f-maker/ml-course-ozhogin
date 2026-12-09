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

| **Модель**          | **Accuracy** | **F1** | **ROC-AUC** |
| ------------------- | -----------: | -----: | ----------: |
| Logistic Regression |        0.804 |  0.729 |       0.849 |
| Decision Tree       |        0.782 |  0.702 |       0.813 |
| Random forest       |        0.810 |  0.730 |       0.849 |
| XGBoost             |        0.793 |  0.713 |       0.820 |
| LightGBM            |        0.787 |  0.720 |       0.826 |

**Дата обучения моделей:** 02.12.26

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