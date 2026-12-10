# Выпуск и демонстрация Cloud-Comment

## Получение проверенной версии

Для сборки и запуска нужны Git, Docker с Compose и сеть при первой загрузке образов и зависимостей. Приложение и одноразовый запуск тестов описаны в корневом `docker-compose.yaml`.

```sh
git clone https://github.com/skripcsb/Cloud-Comment.git Cloud-Comment-lab6
cd Cloud-Comment-lab6
git switch --detach lab-6
docker compose config --quiet
```

Для проверки конкретного коммита вместо `lab-6` укажите его SHA. Стандартные настройки уже заданы в Compose. Файл `.env` нужен, если требуется изменить адреса или параметры демоданных.

## Два режима

```sh
docker compose run --build --rm -T tests
docker compose up --build app
```

Первая команда выполняет 23 теста `SiteControllerTests` из ЛР4. Gradle Wrapper загружает зависимости и обнаруживает тесты при сборке, а контейнер заново выполняет тесты из локального кэша. Смотрите итог после запуска контейнера. MockMvc использует заглушки сервисов, поэтому `tests` работает без сети и доступа к базе приложения. При указании имени `tests` Compose сам активирует профиль `test`. [Профили Compose](https://docs.docker.com/compose/how-tos/profiles/#auto-starting-profiles-and-dependency-resolution)

Успешный прогон выводит `Tests: 23, passed: 23, failed: 0, skipped: 0` и возвращает код 0. При падении теста `docker compose run` возвращает ненулевой код. В GitHub Actions используется тот же вызов и отдельная проверка сборки JAR. [Workflow Site API Contract](../.github/workflows/site-api-contract.yml)

Вторая команда запускает HTTP-вход `app` на Caddy, backend и PostgreSQL. Backend ждёт готовности PostgreSQL, применяет миграции, затем отвечает на запрос проверки состояния. Caddy запускается после готовности backend. В другом терминале проверьте готовность приложения.

```sh
curl http://localhost/api/health
```

В PowerShell используйте `curl.exe`. Ожидается HTTP 200 и JSON с `status: "UP"` и `application: "cloud-comment"`.

## Демонстрационные данные

При первоначальном запуске с чистой базой и `CLOUD_COMMENT_DEMO_SEED_ENABLED=true` backend подготавливает локального владельца, сайт с премодерацией и примеры комментариев. Значение `true` действует по умолчанию.

- Панель владельца открывается на `http://localhost`.
- Локальный демовладелец — `demo-owner@cloudcomment.local`, пароль — `CloudCommentDemo!2026`.
- Виджет демосайта открывается на `http://localhost/demo-page.html`. Можно отправить сообщение как гость, найти его в «Модерации», одобрить и обновить демостраницу.
- Для проверки собственного сайта создайте его через «Сайты», укажите свободный домен, origin `http://localhost` и режим премодерации. В карточке откройте «Установка». Демостраница `/demo-page.html?siteId=<UUID>` использует указанный сайт.

На защите выберите FR и выполните действия из строки таблицы. Для сценария регистрации используйте новый адрес вместо демоаккаунта. [Таблица демонстрации](04-testing.md#таблица-демонстрации-выпуска)

## Отдельный стенд

Если основной локальный проект уже работает, задайте другой проект Compose и свободные порты. Ниже пример содержимого `.env` для отдельной копии. Он согласует адреса панели, виджета и демоданных.

```dotenv
COMPOSE_PROJECT_NAME=cloud-comment-lab6
HTTP_PORT=18086
POSTGRES_PORT=15436
CLOUD_COMMENT_PUBLIC_BASE_URL=http://localhost:18086
CLOUD_COMMENT_WIDGET_BASE_URL=http://widget.localhost:18086
CLOUD_COMMENT_DEMO_PAGE_URL=http://localhost:18086/demo-page.html
CLOUD_COMMENT_DEMO_ALLOWED_ORIGINS=http://localhost:18086,http://127.0.0.1:18086
```

Используйте порт `18086` во всех HTTP-примерах и указывайте `http://localhost:18086` как разрешённый origin тестового сайта. Отдельное имя проекта создаёт собственную сеть и том PostgreSQL.

## Остановка

Из корня той же копии выполните команду ниже. Том PostgreSQL сохранится, поэтому следующий запуск покажет данные предыдущей демонстрации.

```sh
docker compose down
```

Для новой демонстрации с чистой базой используйте отдельное имя проекта Compose.
