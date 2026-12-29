# Ноутбуки к «Экскурсу в ML»

Короткие ноутбуки для продактов: взять открытые данные, обучить модель, понять, чего она стоит, и повторить на своей таблице. Объяснения к ним на [New Runtime, Product studies](https://newruntime.com/product-studies/ru/).

| Глава | Ноутбук | Данные |
| --- | --- | --- |
| 1. [Как модель учится](https://newruntime.com/product-studies/ru/machine-learning/how-models-learn/) | [01-how-models-learn.ru.ipynb](01-how-models-learn.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/01-how-models-learn.ru.ipynb) | [Apartment for Rent Classified](https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified): Архив машинного обучения Калифорнийского университета в Ирвайне, 2019 год. Имена авторов не указаны, CC BY 4.0 |
| 2. [Линейные модели](https://newruntime.com/product-studies/ru/machine-learning/linear-models/) | [02-linear-models.ru.ipynb](02-linear-models.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/02-linear-models.ru.ipynb) | [Iranian Churn](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset): Иранский оператор связи. UCI опубликовал данные в 2020 году без имён авторов, CC BY 4.0 |
| 3. [Деревья и бустинг](https://newruntime.com/product-studies/ru/machine-learning/trees-and-boosting/) | [03-trees-and-boosting.ru.ipynb](03-trees-and-boosting.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/03-trees-and-boosting.ru.ipynb) | [Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing): S. Moro, P. Rita, P. Cortez, CC BY 4.0 |
| 5. [Группы и странности](https://newruntime.com/product-studies/ru/machine-learning/groups-and-anomalies/) | [05-groups-and-anomalies.ru.ipynb](05-groups-and-anomalies.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/05-groups-and-anomalies.ru.ipynb) | [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail): Daqing Chen, CC BY 4.0 |

## Как запустить

В Colab нажмите Runtime, затем Run all. Видеокарта не нужна. На своём компьютере:

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook
```

Не загружайте в Colab личные данные клиентов. Сначала уберите имена, телефоны и почту.

## Откуда это

Порядок тем подсказан открытым курсом [Deep Learning School при ФПМИ МФТИ](https://www.youtube.com/playlist?list=PL37Psif05eTDOGriDFkzTNfYeFty_g8ip). Код и тексты здесь свои. Код под лицензией MIT, у данных лицензии их авторов.
