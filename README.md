# fraud-detection-mlops

Учебный проект по обнаружению мошеннических транзакций. Stage 00.1 — [исследование данных](notebooks/01_eda.ipynb): качество CSV, временные закономерности, взаимодействия признаков, география, риски утечек и варианты проверки на будущих периодах. Обучение модели — отдельная задача.

## Данные

Разместите файлы [TETA ML 1 2025](https://www.kaggle.com/competitions/teta-ml-1-2025) в `data/raw/`: `train.csv`, `test.csv`, `sample_submition.csv`. Поддерживается также имя `sample_submission.csv` (приоритетное). CSV содержат персональные поля и исключены из Git. Выводы относятся к поставке с 786 431 размеченной и 262 144 неразмеченными строками.

## Запуск из корня репозитория

Проверено на Linux, Python 3.14.4. Для выполнения достаточно Jupyter kernel и nbconvert из зависимостей. Все строки обрабатываются локально, без скачивания данных и случайной выборки.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
.venv/bin/python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 notebooks/01_eda.ipynb
```

Последняя команда запускает новый kernel и обновляет результаты в ноутбуке. При успехе последовательно выполняются все ячейки, включая проверки схемы, классов и индекса шаблона. Для интерактивного просмотра в редакторе с поддержкой Jupyter выберите `.venv` и выполните Restart Kernel and Run All.
