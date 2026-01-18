
---

# PixVault Infrastructure

PixVault Infrastructure — это оркестрационный слой проекта **PixVault**, отвечающий за запуск и взаимодействие всех сервисов: backend, frontend и reverse‑proxy nginx.  
Репозиторий не содержит бизнес‑логики и служит чистой точкой входа для разработки и развёртывания.

---

## 📐 Архитектура

PixVault состоит из трёх независимых репозиториев:

- **PixVaultBackend** — API‑сервис на Python  
- **PixVaultFrontend** — клиентское приложение на Node.js  
- **PixVault-Infrastructure** — инфраструктурный слой, объединяющий сервисы через Docker Compose

Такой подход обеспечивает:

- модульность  
- независимую разработку сервисов  
- teachability  
- чистую структуру для CI/CD  

---

## 📦 Структура репозитория

```
PixVault-Infrastructure/
│
├── nginx/
│   └── nginx.conf          # Конфигурация reverse proxy
│
├── docker-compose.yml      # Оркестрация backend, frontend и nginx
└── README.md
```

Backend и frontend находятся в соседних репозиториях:

```
../PixVaultBackend
../PixVaultFrontend
```

---

## 🚀 Запуск в режиме разработки

В режиме разработки Docker Compose автоматически собирает образы из Dockerfile сервисов.

### Требования

- Docker  
- Docker Compose  
- Репозитории PixVaultBackend и PixVaultFrontend должны находиться рядом с этим репо

### Команда запуска

```
docker compose up --build
```

После запуска:

- Backend: http://localhost:8000  
- Frontend: http://localhost:3000  
- Nginx (единая точка входа): http://localhost  

---

## 🏗 Продакшен‑режим (через готовые образы)

В продакшене сервисы собираются заранее, а инфраструктура использует готовые образы.

### 1. Сборка образов

```
docker build -t pixvaultbackend ../PixVaultBackend
docker build -t pixvault ../PixVaultFrontend
```

### 2. Запуск

```
docker compose up -d
```

---

## 🌐 Nginx как reverse proxy

Nginx выполняет две задачи:

- отдаёт статический frontend  
- проксирует запросы `/api` на backend  

Конфигурация находится в:

```
nginx/nginx.conf
```

---

## 🧩 Принципы архитектуры

PixVault-Infrastructure построен вокруг нескольких ключевых идей:

- **Чистая инфраструктура**  
  Репозиторий не содержит кода сервисов, только конфигурации.

- **Независимость сервисов**  
  Backend и frontend имеют собственные Dockerfile и могут собираться отдельно.

- **Прозрачность и teachability**  
  Проект можно использовать как учебный пример микросервисной архитектуры.

- **Готовность к CI/CD**  
  Структура легко расширяется пайплайнами сборки и публикации образов.

---

## 🔧 Полезные команды

Остановить стек:

```
docker compose down
```

Пересобрать конкретный сервис:

```
docker compose build backend
```

Просмотр логов:

```
docker compose logs -f
```

---

## 📚 Назначение репозитория

Этот репозиторий — не просто «ещё один compose».  
Он демонстрирует:

- грамотное разделение сервисов и инфраструктуры  
- чистую структуру для микросервисного проекта  
- практику сборки и запуска через Docker  
- подход, который можно масштабировать и показывать как пример  

---

