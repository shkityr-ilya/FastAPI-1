# Сервис объявлений купли/продажи

FastAPI-сервис для управления объявлениями: создание, обновление, удаление, получение по ID и поиск по полям.

## Поля объявления

| Поле | Тип | Описание |
|---|---|---|
| `id` | int | Идентификатор (генерируется автоматически) |
| `title` | str | Заголовок |
| `description` | str | Описание |
| `price` | float | Цена |
| `author` | str | Автор |
| `creation_date` | date | Дата создания (ставится автоматически при создании) |

## Запуск

```bash
uvicorn main:app --reload
```

Сервис поднимется на `http://127.0.0.1:8000`. Документация — `/docs` (Swagger) и `/redoc`.

## Методы

### GET /advertisement — список и поиск

Возвращает все объявления. При передаче параметров — только совпадения (точное сравнение, без частичного совпадения):

- `title`, `description`, `author` — регистронезависимое точное совпадение;
- `price` — точное совпадение;
- `creation_date` — дата в формате `YYYY-MM-DD`.

Пример:

```
GET /advertisement?author=Иван
GET /advertisement?price=1500
```

### GET /advertisement/{ad_id} — по ID

Возвращает одно объявление. Если не найдено — `404`.

### POST /advertisement — создать

Тело — JSON с полями `title`, `description`, `price`, `author`. `id` и `creation_date` проставляются автоматически (`creation_date` = сегодня). Статус — `201`.

```json
{
  "title": "Продам гараж",
  "description": "Кирпичный, 18 м²",
  "price": 120000,
  "author": "Сергей"
}
```

### PUT /advertisement/{ad_id} — полная замена

Заменяет объявление целиком. Поля, не переданные в теле, затираются (`None`). `id` из пути сохраняется, `creation_date` — из тела, если передан, иначе остаётся прежний. Не найдено — `404`.

### PATCH /advertisement/{ad_id} — частичное обновление

Обновляет только переданные поля (`exclude_unset=True`). `creation_date` тоже обновляется, если передан. Не найдено — `404`.

### DELETE /advertisement/{ad_id} — удаление

Удаляет объявление. Возвращает `{"detail": "Объявление удалено"}`. Не найдено — `404`.

## Стартовые данные

При запуске в памяти 5 объявлений (id 1–5): велосипед, санки, котёнок, iPhone 14 Pro Max, репетитор по математике.

## Быстрая проверка (curl)

```bash
# список
curl http://127.0.0.1:8000/advertisement

# по автору
curl "http://127.0.0.1:8000/advertisement?author=Аня"

# по id
curl http://127.0.0.1:8000/advertisement/2

# создать
curl -X POST http://127.0.0.1:8000/advertisement \
  -H "Content-Type: application/json" \
  -d '{"title":"Гараж","description":"18 м²","price":120000,"author":"Сергей"}'

# частичное обновление
curl -X PATCH http://127.0.0.1:8000/advertisement/1 \
  -H "Content-Type: application/json" \
  -d '{"price":14000}'

# удалить
curl -X DELETE http://127.0.0.1:8000/advertisement/5
```
# ![Описание изображения](/img/1.png)