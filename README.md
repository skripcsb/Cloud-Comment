# Cloud-Comment

Паспорт и план лабораторной работы: [docs/00-project.md](docs/00-project.md). [История изменений](CHANGELOG.md).

## Статус требований

Требования и сценарии зафиксированы в спецификации ЛР2. Строки выпуска с шагами, ожидаемыми и фактическими результатами приведены в таблице демонстрации. [Спецификация](docs/01-requirements.md) · [Таблица демонстрации](docs/04-testing.md#таблица-демонстрации-выпуска)

| Номер | Краткая формулировка | Приоритет | Состояние |
| --- | --- | --- | --- |
| FR-1 | Регистрация и вход владельца | Обязательно | Проверено для выпуска |
| FR-2 | Добавление сайта | Обязательно | Проверено для выпуска |
| FR-3 | Получение кода виджета | Обязательно | Проверено для выпуска |
| FR-4 | Просмотр комментариев | Обязательно | Проверено для выпуска |
| FR-5 | Отправка комментария | Обязательно | Проверено для выпуска |
| FR-6 | Модерация комментариев | Обязательно | Проверено для выпуска |
| FR-7 | Ответ владельца | Обязательно | Проверено для выпуска |
| FR-8 | Оформление виджета | Желательно | Уже есть |
| FR-9 | Восстановление доступа | Потом | Нужно сделать |

Cloud-Comment — сервис комментариев, который владелец сайта может подключить несколькими строками кода. Проект включает backend API, публичный JS-виджет, admin frontend и локальную инфраструктуру для разработки.

## Требования

Для запуска из чистой копии нужны Git, работающий Docker с плагином Compose и доступ к репозиториям образов и зависимостей при первой сборке. Приложение по умолчанию использует локальные порты `80` и `5432`.

Для разработки вне контейнеров используйте Node.js и npm для фронтендов и JDK 25 для Gradle Wrapper.

## Быстрый локальный запуск

Выполняйте команды из корня репозитория. Все сервисы описаны в `docker-compose.yaml`. Для запуска с настройками по умолчанию достаточно чистой копии репозитория. Свои значения можно задать в `.env` по образцу `.env.example`. [Подготовка демоданных и смена портов](docs/05-deployment.md)

### 1. Автотесты

```sh
docker compose config --quiet
docker compose run --build --rm -T tests
```

Сервис `tests` запускает `SiteControllerTests` из ЛР4. Итог успешного запуска — `Tests: 23, passed: 23, failed: 0, skipped: 0` и код завершения 0. При падении теста команда завершается с ненулевым кодом.

### 2. Приложение

```sh
docker compose up --build app
```

После запуска откройте `http://localhost/api/health`. Ответ должен содержать `status: "UP"` и `application: "cloud-comment"`. Панель доступна на `http://localhost`, демонстрационный виджет — на `http://localhost/demo-page.html`. Caddy обслуживает входные HTTP-запросы, backend работает внутри сети Compose, а PostgreSQL по умолчанию доступен локально на порту `5432`.

Для остановки откройте второй терминал в корне проекта.

```sh
docker compose down
```

### Проверка основной функции

1. После запуска откройте `http://localhost/api/health` и убедитесь, что ответ содержит `status: "UP"`.
2. Откройте `http://localhost/demo-page.html`, дождитесь загрузки виджета и отправьте тестовый комментарий. Убедитесь, что он отображается с учётом настроек модерации.
3. Войдите на `http://localhost` с локальной демоучётной записью `demo-owner@cloudcomment.local` / `CloudCommentDemo!2026` и найдите комментарий в панели. Эти данные предназначены только для локального примера.

Для защиты выберите обязательный сценарий и сравните результат с таблицей. [Таблица демонстрации](docs/04-testing.md#таблица-демонстрации-выпуска)

Полностью очистить локальную базу данных и volume можно командой:

```sh
docker compose down -v
```

## Переменные окружения

Корневой файл `.env` используется локально для Docker Compose и обоих Vite frontend-приложений. Для разработки копируйте `.env.example` в `.env`.

Файл `.env.production.example` служит production-like шаблоном. Production-профиль backend требует значения подключения к базе из переменных окружения и не подставляет локальные учетные данные по умолчанию.

| Переменная | Где используется | Локальное значение |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | backend | `local` |
| `SERVER_PORT` | backend | `8080` |
| `SPRING_DATASOURCE_URL` | backend | `jdbc:postgresql://localhost:5432/cloud_comment` |
| `SPRING_DATASOURCE_USERNAME` | backend | `cloud_comment` |
| `SPRING_DATASOURCE_PASSWORD` | backend | `cloud_comment` |
| `HTTP_PORT` | Docker Compose / Caddy | `80` |
| `POSTGRES_DB` | Docker Compose / PostgreSQL | `cloud_comment` |
| `POSTGRES_USER` | Docker Compose / PostgreSQL | `cloud_comment` |
| `POSTGRES_PASSWORD` | Docker Compose / PostgreSQL | `cloud_comment` |
| `POSTGRES_PORT` | Docker Compose / PostgreSQL host port | `5432` |
| `VITE_CLOUD_COMMENT_API_BASE_URL` | widget и admin frontend | `http://localhost/api` |
| `CLOUD_COMMENT_PUBLIC_BASE_URL` | Docker Compose / backend / сборка widget | `http://localhost` |
| `CLOUD_COMMENT_WIDGET_BASE_URL` | Docker Compose / backend / сборка loader | `http://widget.localhost` |
| `VITE_CLOUD_COMMENT_WIDGET_BASE_URL` | прямой Vite build loader | обязательный отдельный origin, не совпадающий с origin API |

## Backend

Backend находится в каталоге `backend/`. Для локального запуска всего стека обычно достаточно Docker Compose, но тесты можно выполнить отдельно.

Windows:

```powershell
cd backend
.\gradlew.bat test
```

macOS / Linux:

```sh
cd backend
./gradlew test
```

### Проверки контракта добавления сайта

Класс `SiteControllerTests` проверяет оба примера добавления сайта. [Контракт POST /api/sites](docs/interface-contract.md)

Для запуска этого класса нужен JDK 25. Gradle Wrapper загружает Gradle и зависимости при первом запуске. MockMvc выполняет HTTP-проверки с заглушками сервисов без отдельного запуска API и PostgreSQL.

Из каталога `backend` выполните команды ниже. `bootJar` собирает исполняемый JAR в `backend/build/libs`.

**Windows**

```powershell
.\gradlew.bat test --tests 'com.cloudcomment.site.api.SiteControllerTests' --no-daemon
.\gradlew.bat bootJar --no-daemon
```

**macOS / Linux**

```sh
bash ./gradlew test --tests 'com.cloudcomment.site.api.SiteControllerTests' --no-daemon
bash ./gradlew bootJar --no-daemon
```

Workflow `Site API Contract` для pull request в `main` выполняет тот же запуск тестов через Compose, что и README, затем отдельно собирает образ backend и его JAR.

## Публичный виджет

Виджет комментариев собирается как отдельный frontend bundle:

```sh
npm --prefix widget-frontend install
npm --prefix widget-frontend run check
npm --prefix widget-frontend run build
```

Сборка создаёт тонкий loader, статическую frame-страницу и отдельный iframe-runtime:

```text
widget-frontend/dist/widget/cloud-comment-widget.js
widget-frontend/dist/widget/frame.html
widget-frontend/dist/widget/cloud-comment-widget-frame.js
widget-frontend/dist/widget/cloud-comment-widget.css
```

Когда Caddy запущен через Docker Compose, скрипт доступен по адресу:

```text
http://localhost/widget/cloud-comment-widget.js
```

Loader не рендерит форму и не хранит bearer на странице клиента. Он создаёт sandboxed iframe, получает одноразовый bootstrap-ticket по browser-observed `Origin` и передаёт его внутрь через закрытый `MessageChannel`. Отдельный `widget`-origin обязателен: локальный Compose использует `http://widget.localhost`, а production CD публикует только `frame.html`, frame-JS и CSS на `https://cloud-comment-team.github.io/Cloud-Comment/`. API и admin SPA остаются на основном сервере. Если origin iframe совпадает с origin API, loader не создаёт iframe и показывает безопасную ошибку конфигурации.

В production CD через SSH разрешает имя `traefik` внутри application-контейнера и передаёт Caddy только текущий адрес edge-прокси с маской `/32`. Широкий `private_ranges` допустим только в локальном Docker Compose. Backend остаётся за локальным Caddy и доверяет только loopback через `CLOUD_COMMENT_TRUSTED_PROXIES=127.0.0.1/32,::1/128`.

Пример автоматического подключения:

```html
<script
  src="http://localhost/widget/cloud-comment-widget.js"
  data-site-id="c680d246-8876-4049-975c-73ccf029408f"
  data-api-base-url="http://localhost/api"
  data-frame-base-url="http://widget.localhost"
></script>
```

Пример ручного подключения:

```html
<div id="comments"></div>
<script src="http://localhost/widget/cloud-comment-widget.js"></script>
<script>
  window.CloudCommentWidget.init({
    siteId: "c680d246-8876-4049-975c-73ccf029408f",
    target: "#comments",
    apiBaseUrl: "http://localhost/api",
    frameBaseUrl: "http://widget.localhost"
  });
</script>
```

## Admin frontend

Admin frontend находится в каталоге `frontend/admin`.

```sh
npm --prefix frontend/admin install
npm --prefix frontend/admin run build
npm --prefix frontend/admin run lint
```

Локальная сборка admin frontend читает публичный URL backend API из `VITE_CLOUD_COMMENT_API_BASE_URL`.

## Полезные проверки

Проверить итоговую Docker Compose конфигурацию без запуска контейнеров:

```sh
docker compose config
```

Проверить backend API после запуска стека:

```sh
curl http://localhost/api/health
```

Проверить frontend-сборки:

```sh
npm --prefix widget-frontend run check
npm --prefix widget-frontend run build
npm --prefix frontend/admin run build
npm --prefix frontend/admin run lint
```

## Troubleshooting

Если порт `80` занят, задайте другой порт и согласованные URL. [Пример отдельного запуска на порту 18086](docs/05-deployment.md#отдельный-стенд)

Если порт `5432` занят локальным PostgreSQL, укажите другой хостовый порт в `POSTGRES_PORT`.

Если Docker daemon не запущен, `docker compose` не сможет собрать или поднять стек. Запустите Docker Desktop и проверьте доступность командой:

```sh
docker info
```

Если PowerShell блокирует `npm.ps1`, используйте `npm.cmd`:

```powershell
npm.cmd --prefix widget-frontend run build
npm.cmd --prefix frontend/admin run build
```

Если после изменения миграций или схемы база работает со старыми данными, очистите локальный volume:

```sh
docker compose down -v
docker compose up --build
```
