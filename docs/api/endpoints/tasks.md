# Эндпоинты задач

Базовый путь: `/tasks`

---

## GET /tasks

Возвращает список задач текущего пользователя.

### Параметры запроса

| Параметр | Тип | Описание |
|---|---|---|
| `status` | string | Фильтр по статусу: `todo`, `in_progress`, `review`, `done` |
| `assignee` | integer | ID исполнителя |
| `page` | integer | Номер страницы (по умолчанию: 1) |
| `per_page` | integer | Элементов на странице (по умолчанию: 20, макс: 100) |

### Пример запроса

```http
GET /v1/tasks?status=in_progress&page=1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### Пример ответа

```json
{
  "data": [
    {
      "id": 42,
      "title": "Написать документацию API",
      "status": "in_progress",
      "priority": "high",
      "assignee_id": 7,
      "due_date": "2026-04-10T00:00:00Z",
      "created_at": "2026-03-31T10:00:00Z"
    }
  ],
  "meta": {
    "total": 1,
    "page": 1,
    "per_page": 20
  }
}
```

---

## POST /tasks

Создаёт новую задачу.

### Тело запроса

```json
{
  "title": "Название задачи",
  "description": "Описание задачи в формате Markdown",
  "priority": "medium",
  "assignee_id": 7,
  "due_date": "2026-04-15T00:00:00Z",
  "tags": ["docs", "api"]
}
```

### Пример ответа — `201 Created`

```json
{
  "id": 43,
  "title": "Название задачи",
  "status": "todo",
  "created_at": "2026-03-31T12:30:00Z"
}
```

---

## PATCH /tasks/{id}

Обновляет поля существующей задачи. Передаются только изменяемые поля.

```http
PATCH /v1/tasks/43
Content-Type: application/json

{
  "status": "done"
}
```

---

## DELETE /tasks/{id}

Удаляет задачу безвозвратно.

```http
DELETE /v1/tasks/43
```

Возвращает `204 No Content` при успехе.
