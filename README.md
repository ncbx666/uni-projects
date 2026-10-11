# Университетские задания

Решения домашних заданий и лабораторных работ: Python и Jupyter-ноутбуки.

## Курсы

| Курс | Семестр | Задания |
|------|---------|---------|
| [Машинное обучение](courses/machine_learning/) | 1 | [Регрессия](courses/machine_learning/lab01_regression/) |

## Структура

```
courses/
└── <курс>/
    ├── README.md            # о курсе и список заданий
    └── hw01_<тема>/
        ├── README.md        # задача, подход, как запустить
        └── solution.py      # или notebook.ipynb
```

## Запуск

Нужен [uv](https://docs.astral.sh/uv/).

```bash
uv sync                     # окружение и зависимости
uv run pre-commit install   # хуки перед коммитом
uv run ruff check           # линтер
```

Зависимость для конкретного задания ставится через `uv add <пакет>`.
