# TechStore — Интернет-магазин электроники

Проект выполнен практических занятий 1–4 по «Фронтенд и бэкенд разработка».

## Какие практики покрывает проект

| Практика | Тема | Что реализовано |
|----------|------|-----------------|
| ПР1 | CSS-препроцессоры (SASS) | Переменные, миксины, вложенность в `frontend/src/pages/StorePage/StorePage.scss` |
| ПР2 | Express.js API | CRUD для товаров в `backend/app.js` |
| ПР3 | JSON + Postman | Скриншоты в `frontend/public/postman/`, отображаются на странице «Скриншоты Postman» |
| ПР4 | React + API | Связка фронтенда и бэкенда, интернет-магазин |

## Запуск

### 1. Клонировать репозиторий

```bash
git clone https://github.com/Cuxon/front.git
cd FiB
```

### 2. Установка зависимости

```bash
# Бэкенд
cd backend
npm install

# Фронтенд
cd ../frontend
bun install
```

### 3. Запустить

Нужно два терминала:

```bash
# Терминал 1 — запуск сервера (порт 3000)
cd backend
npm start

# Терминал 2 — запуск клиента (порт 3001)
cd frontend
bun start
```

После запуска открыть в браузере: [http://localhost:3001](http://localhost:3001)

## Страницы приложения

- **Магазин** (`/`) — каталог товаров с возможностью добавления, редактирования и удаления
- **Скриншоты Postman** (`/postman`) — результаты тестирования API(собственный + внешний API)

## Скриншоты теста Postman

Расположены в `frontend/public/postman/`:

**Собственный API:**
- `get_all.png` — GET /api/products
- `get_by_id.png` — GET /api/products/:id
- `post_create.png` — POST /api/products
- `patch_update.png` — PATCH /api/products/:id
- `delete.png` — DELETE /api/products/:id

**Внешний API (JSONPlaceholder):**
- `external_1.png` — `external_5.png`

## Технологии

- **Frontend:** React, SASS, Axios, React Router
- **Backend:** Node.js, Express.js, CORS, nanoid
