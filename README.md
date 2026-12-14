# Технологии работы с открытыми данными

**Выполнила:** Звездина Александра Романовна, группа Д-Э 17-24

Работа 2 состоит из трёх частей. Таблицы, графики и выводы сохранены в блокнотах и доступны при просмотре на GitHub.

| Работа | Блокнот |
| :---: | --- |
| 1 | [Объектно-ориентированное программирование](src/pz1_oop.ipynb) |
| 2.1 | [Анализ данных о сотрудниках в pandas](src/pz2_1_pandas.ipynb) |
| 2.2 | [Анализ урожайности в pandas](src/pz2_2_agro.ipynb) |
| 2.3 | [Предобработка данных Iris](src/pz2_3_preprocessing.ipynb) |
| 3 | [Линейная регрессия](src/pz3_linear_regression.ipynb) |
| 4 | [Метрики, нормы и геометрия пространства признаков](src/pz4_metrics.ipynb) |
| 5 | [Масштабирование данных](src/pz5_scaling.ipynb) |
| 6 | [Полиномиальная регрессия](src/pz6_polynomial_regression.ipynb) |
| 7 | [Кросс-валидация и выбор степени полинома](src/pz7_cross_validation.ipynb) |
| 8 | [Регуляризация и кросс-валидация](src/pz8_regularization.ipynb) |
| 9 | [Логистическая регрессия](src/pz9_logistic_regression.ipynb) |
| 10 | [Алгоритм k ближайших соседей](src/pz10_knn.ipynb) |

## Запуск

Для расчётов использовался Python 3.11. Из корня проекта установите зависимости и откройте JupyterLab.

~~~bash
python -m pip install -r requirements.txt
python -m jupyterlab
~~~

В папке [src](src) выберите блокнот и выполните ячейки сверху вниз. Каждый блокнот можно запустить отдельно.

## Данные

Для работы 2.1 нужны [pandas.xlsx](data/pandas.xlsx) и [pandas.csv](data/pandas.csv). Первые 17 записей совпадают. В CSV есть ещё одна запись с пропуском в столбце зарплаты.

В работе 2.3 я использовала [учебную таблицу Iris](data/iris_teach.csv), а в работе 3 проверила модель на [данных о ценах домов](data/hprice1.csv). Для работы 9 в проекте сохранена [таблица измерений пингвинов](data/penguins.csv) из [Palmer Penguins](https://github.com/allisonhorst/palmerpenguins/blob/main/inst/extdata/penguins.csv).

В остальных работах данные создаются в коде или загружаются из scikit-learn.
