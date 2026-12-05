# Лабораторная работа №2

Обнаружение аномалий и выбросов в данных.

Используется датасет Airline Passenger Satisfaction из первой лабораторной работы. В работе проверяется нормальность распределений, сравниваются Z-score, IQR и методы поиска аномалий по ближайшим соседям.

## Структура проекта

```text
ida-lab2/
├── data/dataset.csv
├── notebooks/01_anomaly_detection.ipynb
├── report/quality_report.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Запуск

Открыть проект в PyCharm, создать виртуальное окружение и установить зависимости:

```bash
python -m pip install -r requirements.txt
```

Открыть `notebooks/01_anomaly_detection.ipynb` и выполнить все ячейки (Run All).
