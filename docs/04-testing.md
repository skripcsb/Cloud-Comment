# Протокол проверки текущей версии

## Уникальность домена у владельца

**Проверяемая версия** — `bda14fe6aac3207b5d1ae43ab318848c79ab79fd`, итог ЛР4 в `main`. Проверка выполнена 11.12.2026 на отдельном стенде Docker Compose по адресу `http://localhost:18085`.

**Проверяемое правило** — владельцу можно создать один сайт с данным нормализованным доменом. При повторном добавлении сервер возвращает `409 Conflict` и `BUSINESS_ERROR`. Это свойство текущего `POST /api/sites` затрагивает CR-1. [Контракт ЛР3](interface-contract.md#тело-запроса) · [FR-2 и US-2](01-requirements.md#us-2--добавление-сайта-fr-2) · [Разбор CR-1](02-validation.md)

Сервис нормализует домен и вызывает `existsByOwnerIdAndDomain`. PostgreSQL обеспечивает это же правило ограничением `uq_sites_owner_domain`. Стрелки от `SiteService` через JDBC к PostgreSQL показывают участок, который выполняет проверку. [SiteService.java](../backend/src/main/java/com/cloudcomment/site/application/SiteService.java#L113) · [Схема](03-architecture.md)

### Начальное состояние и действия

1. Запустить локальный стенд с демоданными по README. Получить CSRF и войти как владелец, используя сессию из раздела «Как вызвать» контракта. Во всех вызовах использовать один базовый адрес. [Локальный запуск](../README.md#быстрый-локальный-запуск) · [Как вызвать API](interface-contract.md#как-вызвать)
2. Запросить `GET /api/sites?page=1&pageSize=1` и запомнить `totalItems`. У владельца должен быть свободен домен `lab5-cr1.example.com`.
3. Отправить `POST /api/sites` с телом ниже. Ожидать `201 Created` и домен `lab5-cr1.example.com` в ответе. Сохранить `id` и повторно прочитать `totalItems`. Счётчик должен вырасти на один.

```json
{
  "name": "Lab 5 duplicate check",
  "domain": "Lab5-CR1.Example.com",
  "moderationMode": "PRE_MODERATION",
  "allowedOrigins": ["https://lab5-cr1.example.com"]
}
```

4. Отправить второй `POST /api/sites` под тем же владельцем. У домена меняется регистр, а у остальных полей используются новые допустимые значения. Ожидать `409 Conflict`, `BUSINESS_ERROR` и сообщение `Site domain already exists`.

```json
{
  "name": "Lab 5 duplicate attempt",
  "domain": "lab5-cr1.example.com",
  "moderationMode": "POST_MODERATION",
  "allowedOrigins": ["https://new.lab5-cr1.example.com"]
}
```

5. Ещё раз прочитать `totalItems` и выполнить `GET /api/sites/{id}` по идентификатору из первого ответа. Ожидать прежнее число сайтов и значения первого запроса в карточке. После проверки удалить созданный тестовый сайт.

### Наблюдение и вывод

| Наблюдение | Фактический результат |
| --- | --- |
| Первый запрос | `201 Created`. Сохранён домен `lab5-cr1.example.com`, создан сайт с `id = 848cb702-f35a-454a-b398-b63b03241fcb`. |
| Повторный запрос | `409 Conflict`, `BUSINESS_ERROR`, `Site domain already exists`. |
| Число сайтов | До первого запроса — 1. После создания — 2. После повтора — 2. |
| Чтение по исходному `id` | `200 OK`, имя `Lab 5 duplicate check`, режим `PRE_MODERATION`, origin `https://lab5-cr1.example.com`. |

Текущее правило выполнено. Два написания одного домена распознаны как один домен. После второго запроса у владельца остался один сайт с этим доменом и настройками первого запроса. Тестовый сайт удалён, демонстрационная сессия завершена.

### Автоматическая проверка

В каталоге `backend` с JDK 25 можно повторить тесты контроллера, сервиса и правил нормализации.

```powershell
.\gradlew.bat test --tests 'com.cloudcomment.site.api.SiteControllerTests' --tests 'com.cloudcomment.site.application.SiteServiceTests' --tests 'com.cloudcomment.site.domain.SiteInputRulesTests' --no-daemon
```

Прошли все 44 теста без ошибок и пропусков. `SiteControllerTests` подтверждает HTTP 409 и код ошибки, `SiteServiceTests` проверяет отказ при занятом домене владельца, `SiteInputRulesTests` проверяет нормализацию домена и origins. [Тест контроллера](../backend/src/test/java/com/cloudcomment/site/api/SiteControllerTests.java#L391) · [Тест сервиса](../backend/src/test/java/com/cloudcomment/site/application/SiteServiceTests.java#L180)

## Проверка обязательных сценариев

Тем же коммитом собран изолированный Docker Compose стенд с отдельной базой. Для проверки использован существующий `local-mvp.spec.ts` в headless Chromium. Из каталога `frontend/admin` на подготовленном стенде запущены команды ниже. При другом порте подставьте адрес панели и адрес виджета из конфигурации стенда. [Исходник теста](../frontend/admin/e2e/local-mvp.spec.ts#L146)

```powershell
npm.cmd ci
npx.cmd playwright install chromium --only-shell
$env:E2E_BASE_URL = 'http://localhost:18085'
$env:E2E_WIDGET_BASE_URL = 'http://widget.localhost:18085'
npm.cmd run e2e:local
```

Результат — `1 passed`. Один сквозной тест проверил следующие шаги.

| Требование и сценарий | Наблюдение |
| --- | --- |
| FR-1 / US-1 | Владелец зарегистрирован, после входа и обновления страницы доступна панель «Сегодня». |
| FR-2 / US-2 | Форма создала сайт. Открылась карточка с именем, доменом и выданным идентификатором. |
| FR-3 / US-3 | В разделе установки показан код виджета с `data-site-id` этого сайта. |
| FR-4 / US-4 | Из виджета и публичного API получены комментарии к открытой странице. |
| FR-5 / US-5 | Посетитель отправил сообщение в виджете. При постмодерации оно видно в обсуждении, а ответ на проверке доступен автору. |
| FR-6 / US-6 | Владелец одобрил комментарии и прочитал изменённые статусы через панель и API. Публичный список скрывает ответ, ожидающий модерации. |
| FR-7 / US-7 | Ответ владельца ссылается на нужный комментарий и виден один раз в этой ветке публичного обсуждения. |

Обязательный путь пройден. Для проверки ЛР5 выбрано действующее правило уникальности домена из FR-2. Сценарий приёмки ключа повтора относится к CR-1 для следующей версии. [Критерий приёмки](02-validation.md#приёмка-следующей-версии)
