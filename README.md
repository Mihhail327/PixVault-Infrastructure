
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
Этот вариант README уже неплох, но он сильно устарел по сравнению с тем, что мы сделали. Сейчас он описывает локальную сборку и старые названия, в то время как у нас уже есть **Docker Hub**, **семантические версии** и **новая структура папок** внутри `Projects/`.

Давай причешем его, чтобы он выглядел профессионально и соответствовал реальности.

### Что я изменил:

1. **Версионирование**: Добавил упоминание v1.0.1 и твои правила семантического версионирования.
2. **Docker Hub**: Теперь это основной способ запуска. Больше не нужно скачивать соседние репозитории, чтобы просто запустить проект.
3. **Пути**: Исправил пути на `./Projects/...`, так как они теперь внутри этого репо.
4. **Порты**: Указал актуальные порты из твоего последнего `docker-compose.yml`.

---

### Обновленный README.md

```markdown
# 📸 PixVault Infrastructure (v1.0.1)

Инфраструктурный слой проекта **PixVault**, отвечающий за оркестрацию, контейнеризацию и развертывание всех компонентов системы.

Согласно внутренним стандартам, для всех образов используется **семантическое версионирование**.

---

## 🏗 Архитектура

Проект разделен на независимые модули, что обеспечивает чистоту CI/CD и модульность:

- **[PixVault-Backend](https://github.com/Mihhail327/PixVault-Backend)** — API-сервис (Python/Flask). Образ: `mixas327/pixvault-backend:1.0.1`.
- **[PixVault-Frontend](https://github.com/Mihhail327/PixVault)** — Клиент (Node.js/Nginx). Образ: `mixas327/pixvault-frontend:1.0.1`.
- **PixVault-Infrastructure** — Оркестрация через Docker Compose и reverse-proxy.

---

## 🚀 Быстрый старт (Production mode)

Благодаря публикации образов в Docker Hub, вам не нужно иметь исходный код сервисов для запуска.

1. **Клонируйте репозиторий**:
   ```powershell
   git clone [https://github.com/Mihhail327/PixVault-Infrastructure.git](https://github.com/Mihhail327/PixVault-Infrastructure.git)
   cd PixVault-Infrastructure

```

2. **Запустите проект**:
```powershell
docker-compose up -d

```



После запуска проект доступен по адресу: **http://localhost**

---

## 📦 Структура репозитория

```
PixVault-Infrastructure/
├── nginx/                  # Конфигурация Nginx (Proxy)
├── Projects/               # Исходный код (Submodules/Folders)
│   ├── PixVault-Backend/   # Бэкенд v1.0.1
│   └── PixVault/           # Фронтенд v1.0.1
├── docker-compose.yml      # Манифест оркестрации
└── README.md

```

**

---

## 🛠 Разработка и сборка (Dev mode)

Если вы вносите изменения в код, необходимо пересобрать образы с обновлением версии.

### Сборка новых версий:

```powershell
# Сборка бэкенда v1.0.2
docker build -t mixas327/pixvault-backend:1.0.2 ./Projects/PixVault-Backend

# Сборка фронтенда v1.0.2
docker build -t mixas327/pixvault-frontend:1.0.2 ./Projects/PixVault

```

### Публикация:

```powershell
docker push mixas327/pixvault-backend:1.0.2
docker push mixas327/pixvault-frontend:1.0.2

```

**

---

## 🔧 Полезные команды

* **Просмотр логов**: `docker-compose logs -f`
* **Остановка стека**: `docker-compose down`
* **Проверка контейнеров**: `docker ps`

---

## 📚 Принципы проекта

* **Strict Semantic Versioning**: Каждое изменение в Docker Hub сопровождается инкрементом версии (MAJOR.MINOR.PATCH).
* **Clean Infrastructure**: Репозиторий инфраструктуры отделен от логики приложений.
* **Portability**: Использование публичных образов позволяет развернуть проект на любом сервере за одну минуту.

```

---

### Как это сохранить:
1. Замени текст в своем файле `README.md` на этот.
2. Сделай финальный пуш в гит:
   ```powershell
   git add README.md
   git commit -m "docs: revamp README to v1.0.1 with Docker Hub links"
   git push origin main

```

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

