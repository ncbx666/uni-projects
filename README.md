# Университетские задания

Решения домашних заданий и лабораторных работ: Python, Jupyter-ноутбуки и C++.

## Курсы

| Курс | Когда | Задания |
|------|-------|---------|
| [Машинное обучение](courses/machine_learning/) | осень 2026, 1-й семестр | [Регрессия](courses/machine_learning/lab01_regression/) |
| [Yandex AI Studio](courses/yandex_ai_studio/) | ноябрь 2026 | [Диалог CloudGymMate](courses/yandex_ai_studio/lab05_cloudgymmate/), [Фитнес-трекер](courses/yandex_ai_studio/lab06_fitness_tracker/), [RAG по книге о фитнесе](courses/yandex_ai_studio/lab07_rag/), [Веб-поиск](courses/yandex_ai_studio/lab08_web_search/), [Интерпретатор кода](courses/yandex_ai_studio/lab09_code_interpreter/) |
| [Глубокое обучение](courses/deep_learning/) | зима 2024–2025 | [RNN](courses/deep_learning/lab01_rnn_sinuses/), [GAN](courses/deep_learning/lab02_gan_mnist/) |
| [Численные методы](courses/numerical_methods/) | весна 2024 | [СЛАУ](courses/numerical_methods/hw01_linear_systems/), [интерполяция](courses/numerical_methods/hw02_interpolation/) |
| [Алгоритмы](courses/algorithms/) | весна 2023 | [строки](courses/algorithms/hw01_strings/), [Прим](courses/algorithms/hw02_prim/), [поток](courses/algorithms/hw03_max_flow/), [Кун](courses/algorithms/hw04_kuhn/), [подстроки](courses/algorithms/hw05_substring_search/) |

Работы до 2026 года перенесены из архивного репозитория
[UniversityRep](https://github.com/ncbx666/UniversityRep).

## Структура

```
courses/
└── <курс>/
    ├── README.md            # о курсе и список заданий
    └── hw01_<тема>/
        ├── README.md        # задача, подход, как запустить
        └── solution.py      # или notebook.ipynb, *.cpp
```

## Запуск

Нужен [uv](https://docs.astral.sh/uv/).

```bash
uv sync                     # окружение и зависимости
uv run pre-commit install   # хуки перед коммитом
uv run ruff check           # линтер
```

Зависимость для конкретного задания ставится через `uv add <пакет>`.
