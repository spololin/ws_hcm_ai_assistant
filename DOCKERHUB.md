# WebSoft HCM AI Assistant (beta)

ИИ-ассистент подойдёт в первую очередь разработчикам, администраторам, аналитикам, тестировщикам,
разрабатывающим на платформе **Websoft HCM**. Ассистент может получать данные по любым объектам системы.
Он подключается к MCP-клиенту (Cursor, VS Code, Kilo Code, Claude Code, OpenCode и другим)
по протоколу MCP и предоставляет модели точные сведения об инсталляции HCM: объекты и их
поля, схемы объектов, связи полей, функции системы, tools и библиотек, контекст объектов,
код и настройки объектов, а также читает данные из БД.
Модель перестаёт выдумывать имена объектов, полей и функций SP-XML.

Ассистент работает on-premise и подключается к базе HCM и каталогу `WebSoftServer`.
Он только читает. Запросы выполняются в транзакции с безусловным откатом, каталог
подключается в режиме `ro`. Наружу сервер ничего не отправляет.

Ассистент — независимая разработка, а не продукт компании Websoft. Он не
связан с ней и ею не поддерживается. Название Websoft HCM используется только
для обозначения платформы, с которой работает ассистент.

## Теги

- `latest` — последний релиз;
- `<версия>` — конкретный релиз, например `2.8.0-beta.42`.

## Запуск

Образу нужны доступ к базе HCM, подключённый каталог `WebSoftServer`
и ключ лицензии.

```bash
docker run -d --name ws_hcm_ai_assistant --restart unless-stopped \
  -p 3100:3000 -p 3101:3001 \
  -e LICENSE_KEY=<ключ из .env.example репозитория> \
  -e MCP_AUTH_TOKEN=<токен, например openssl rand -hex 16> \
  -e DB_TYPE=mssql -e DB_SERVER=... -e DB_DATABASE=... \
  -e DB_USER=... -e DB_PASSWORD=... \
  -e HCM_PATH=/hcm \
  -e DASHBOARD_SQLITE_PATH=/app/data/mcp-usage.sqlite \
  -v /path/to/WebSoftServer:/hcm:ro \
  -v "$PWD/logs":/app/logs \
  -v ws_hcm_ai_assistant_data:/app/data \
  spololin/ws_hcm_ai_assistant:latest
```

Проверка после запуска: `curl http://localhost:3100/readyz` → `"status":"ready"`.

Готовый `docker-compose.yml`, `.env.example`, инструкция по установке,
подключению клиентов и условия использования —
в репозитории дистрибутива: https://github.com/spololin/ws_hcm_ai_assistant

Основной реестр — `ghcr.io/spololin/ws_hcm_ai_assistant`.
