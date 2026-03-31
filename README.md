REST API сервис на Go с использованием базы данных и ORM (GORM), реализующий CRUD-операции для управления задачами.

Проект демонстрирует работу с базой данных, архитектуру backend-приложения и использование ORM для упрощения взаимодействия с SQL.

---

## 🚀 Возможности

* CRUD операции с задачами
* Подключение к базе данных (PostgreSQL / SQLite)
* Использование GORM
* Валидация входящих данных
* Обработка ошибок
* Чистая структура проекта

---

## 🧱 Технологии

* Go
* GORM
* PostgreSQL / SQLite

---

## 📁 Структура проекта

gorm_crud_api/
├── cmd/server/main.go
├── internal/
│   ├── http/
│   ├── domain/
│   └── storage/
├── go.mod
└── README.md
```

---

## ⚙️ Запуск проекта

### 1. Клонирование

```bash id="4r0k0q"
git clone https://github.com/antonysovereign/gorm_crud_api
cd gorm_crud_api
```

---

### 2. Настройка БД

Если используется PostgreSQL:

```bash id="xzk0cd"
export DB_DSN="host=localhost user=postgres password=postgres dbname=tasks port=5432 sslmode=disable"
```

---

### 3. Установка зависимостей

```bash id="m36h3h"
go mod tidy
```

---

### 4. Запуск

```bash id="9q0u0t"
go run cmd/server/main.go
```

---

## 📡 API

### Получить все задачи

```id="3jpm3z"
GET /tasks
```

### Создать задачу

```id="0h5q8f"
POST /tasks
```

```json id="p5zv8c"
{
  "title": "Task title"
}
```

### Получить задачу по ID

```id="d4k2kn"
GET /tasks/{id}
```

### Обновить задачу

```id="h8x0js"
PUT /tasks/{id}
```

### Удалить задачу

```id="5g9zv0"
DELETE /tasks/{id}
```

---

## 🧠 Особенности

* Использование ORM (GORM)
* Работа с SQL базой данных
* Разделение логики (HTTP / бизнес-логика / доступ к данным)
* Автоматическая миграция схемы (если реализована)