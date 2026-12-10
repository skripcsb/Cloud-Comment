# Архитектура добавления сайта

## CR-1 — повтор запроса при потере ответа

Схема уточняет путь добавления сайта из карты функций ЛР1 и диаграммы деятельности ЛР2. Сплошные стрелки показывают текущий вызов. Пунктир отмечает будущую запись о результате операции для выбранного решения. [Карта функций](00-project.md#карта-функций) · [Диаграмма деятельности](diagrams/activity.png) · [Разбор CR-1](02-validation.md#cr-1--повтор-добавления-сайта-при-потере-ответа)

```mermaid
flowchart LR
    Owner["Владелец сайта"] --> Form["Панель React<br/>SiteCreate → createSite"]
    Form -->|"POST /api/sites"| Controller["Spring MVC<br/>SiteController.createSite"]
    Controller --> Service["SiteService.createSite<br/>нормализация и проверка домена"]
    Service --> Repo["JdbcSiteRepository"]
    Repo --> Sites[("PostgreSQL<br/>sites и разрешённые origins")]
    Service -.->|"CR-1 · та же транзакция"| Attempts[("PostgreSQL<br/>ключ, данные запроса и результат")]
```

| Компонент | Текущая версия | Изменение для CR-1 |
| --- | --- | --- |
| Панель | Форма передаёт поля в API-клиент, а по полученному `id` открывает карточку. [SiteCreate.tsx](../frontend/admin/src/pages/Sites/SiteCreate.tsx#L304) · [sites.ts](../frontend/admin/src/api/sites.ts#L24) | Создать ключ при первой отправке формы. При сетевом сбое повторить тот же запрос с тем же ключом. |
| HTTP API | Контроллер получает владельца из сессии, валидирует тело и возвращает `201 Created` с DTO сайта. [SiteController.java](../backend/src/main/java/com/cloudcomment/site/api/SiteController.java#L55) | Принять необязательный заголовок `Idempotency-Key`. Для ссылки на прежний результат использовать тот же формат ответа. |
| Прикладной сервис | Сервис приводит домен к нижнему регистру и отклоняет повтор для того же владельца. Обработчик сопоставляет `BUSINESS_ERROR` с HTTP 409. [SiteService.java](../backend/src/main/java/com/cloudcomment/site/application/SiteService.java#L103) · [ApiErrorHandler.java](../backend/src/main/java/com/cloudcomment/shared/web/error/ApiErrorHandler.java#L272) | Перед повторной вставкой проверить пару «владелец и ключ» и сравнить нормализованные входные данные. При совпадении вернуть результат первой операции. |
| JDBC и PostgreSQL | Ограничение `uq_sites_owner_domain` обеспечивает уникальность пары `owner_id, domain`, в том числе при конкурентных запросах. [JdbcSiteRepository.java](../backend/src/main/java/com/cloudcomment/site/persistence/JdbcSiteRepository.java#L273) · [V1__create_core_schema.sql](../backend/src/main/resources/db/migration/V1__create_core_schema.sql#L34) | Добавить таблицу результатов с уникальной парой `owner_id, request_key`. Сохранение сайта и результата выполнить атомарно в одной транзакции. |
