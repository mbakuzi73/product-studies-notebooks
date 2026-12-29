# Ноутбуки к курсам Product studies

Короткие ноутбуки для продактов: взять открытые данные, обучить модель или взять готовую, понять, чего она стоит, и повторить на своих данных. Объяснения к ним на [New Runtime, Product studies](https://newruntime.com/product-studies/ru/).

<!-- chapters -->
## Экскурс в ML

| Глава | Ноутбук | Данные |
| --- | --- | --- |
| 1. [Как модель учится](https://newruntime.com/product-studies/ru/machine-learning/how-models-learn/) | [01-how-models-learn.ru.ipynb](01-how-models-learn.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/01-how-models-learn.ru.ipynb) | [Apartment for Rent Classified](https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified): Архив машинного обучения Калифорнийского университета в Ирвайне, 2019 год. Имена авторов не указаны, CC BY 4.0 |
| 2. [Линейные модели](https://newruntime.com/product-studies/ru/machine-learning/linear-models/) | [02-linear-models.ru.ipynb](02-linear-models.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/02-linear-models.ru.ipynb) | [Iranian Churn](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset): Иранский оператор связи. UCI опубликовал данные в 2020 году без имён авторов, CC BY 4.0 |
| 3. [Деревья и бустинг](https://newruntime.com/product-studies/ru/machine-learning/trees-and-boosting/) | [03-trees-and-boosting.ru.ipynb](03-trees-and-boosting.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/03-trees-and-boosting.ru.ipynb) | [Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing): S. Moro, P. Rita, P. Cortez, CC BY 4.0 |
| 4. [Как понять, что модель хороша](https://newruntime.com/product-studies/ru/machine-learning/is-it-good/) | [04-is-it-good.ru.ipynb](04-is-it-good.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/04-is-it-good.ru.ipynb) | [Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset): C. Sakar, Y. Kastro (2018), CC BY 4.0 |
| 5. [Группы и странности](https://newruntime.com/product-studies/ru/machine-learning/groups-and-anomalies/) | [05-groups-and-anomalies.ru.ipynb](05-groups-and-anomalies.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/05-groups-and-anomalies.ru.ipynb) | [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail): Daqing Chen, CC BY 4.0 |

## Генеративные модели

| Глава | Ноутбук | Данные |
| --- | --- | --- |
| 1. [Как модель пишет](https://newruntime.com/product-studies/ru/generative-models/how-a-model-writes/) | [gm-01-how-a-model-writes.ru.ipynb](gm-01-how-a-model-writes.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/gm-01-how-a-model-writes.ru.ipynb) | [Открытая модель Qwen, 0,5 млрд параметров, и 12 учебных поездок](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GPTQ-Int4): Команда Qwen и авторы курса, Apache 2.0 на модель |
| 3. [Инструкция и примеры](https://newruntime.com/product-studies/ru/generative-models/prompts-and-examples/) | [gm-03-prompts-and-examples.ru.ipynb](gm-03-prompts-and-examples.ru.ipynb) · [открыть в Colab](https://colab.research.google.com/github/mbakuzi73/product-studies-notebooks/blob/main/gm-03-prompts-and-examples.ru.ipynb) | [BANKING77](https://huggingface.co/datasets/PolyAI/banking77): PolyAI (Iñigo Casanueva, Tadas Temčinas, Daniela Gerz, Matthew Henderson, Ivan Vulić), CC BY 4.0 |
<!-- /chapters -->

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
