# Установка для разработки

## Требования

- Python 3.7+
- Git
- pip

## Клонирование репозитория

```bash
git clone https://github.com/khanov-im/tasktracker-docs.git
cd tasktracker-docs
```

## Установка зависимостей

```bash
pip install mkdocs mkdocs-material
```

## Локальный запуск

```bash
mkdocs serve
```

Документация будет доступна по адресу: [http://127.0.0.1:8000](http://127.0.0.1:8000)

Сервер автоматически перезагружает страницы при изменении `.md`-файлов.

## Структура проекта

```
tasktracker-docs/
├── mkdocs.yml              # Конфигурация проекта
└── docs/
    ├── index.md            # Главная страница
    ├── user-guide/
    │   ├── quick-start.md  # Быстрый старт
    │   └── tasks.md        # Работа с задачами
    ├── api/
    │   ├── overview.md     # Обзор API
    │   └── endpoints/
    │       └── tasks.md    # Эндпоинты задач
    └── dev/
        └── setup.md        # Эта страница
```

## Сборка и публикация

Опубликовать документацию на GitHub Pages:

```bash
mkdocs gh-deploy --force
```

Документация будет доступна по адресу:  
[https://khanov-im.github.io/tasktracker-docs/](https://khanov-im.github.io/tasktracker-docs/)
