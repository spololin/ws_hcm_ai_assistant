# Установка и первый запуск

Всё, что ниже, выполняется **на сервере, где работает Docker**. Это может быть ваш компьютер или
отдельный сервер в сети. Понадобится: Docker, пользователь базы HCM с правом на чтение (глава
[«Пользователь базы данных»](02-database-user.md)) и путь к каталогу `WebSoftServer`.

## Шаг 1. Файлы ассистента

Склонируйте репозиторий в PowerShell, bash или cmd:

```bash
git clone https://github.com/spololin/ws_hcm_ai_assistant.git
```

Если у вас архив файлов ассистента (`ws_hcm_ai_assistant-<версия>-files.zip`), распакуйте его в
любую папку. В архиве те же файлы, а документация лежит одним PDF в папке `docs`.

В результате должна быть папка `ws_hcm_ai_assistant` с файлами `docker-compose.yml`, `.env.example`, `prompts.md`
и папками `sql`, `certs`. Дальше все команды выполняются в этой папке.

## Шаг 2. Файл настроек

Скопируйте `.env.example` в `.env` или переименуйте его. Docker Compose читает настройки только
из `.env`.

Заполните в `.env`:

| Переменная | Что писать |
| --- | --- |
| `HCM_HOST_PATH` | Путь к каталогу `WebSoftServer`, см. [раздел ниже](#расположение-каталога-websoftserver) |
| `DB_TYPE` | `mssql` или `postgres` |
| `DB_SERVER`, `DB_PORT`, `DB_DATABASE` | Адрес, порт и имя базы HCM |
| `DB_USER`, `DB_PASSWORD` | Пользователь базы из главы [«Пользователь базы данных»](02-database-user.md) |
| `MCP_AUTH_TOKEN` | Токен подключения, любая случайная строка. Его передают MCP-клиенты, и его же нужно ввести при входе в дашборд |

`LICENSE_KEY` не меняйте. Остальные переменные можно не трогать, у них рабочие значения по
умолчанию. Что значит каждая, описано в главе [«Справочник настроек .env»](13-settings.md).

`MCP_AUTH_TOKEN` обязателен, с пустым значением ассистент не запустится. Токен можно получить
так:

```powershell
[guid]::NewGuid().ToString('N')
```

```bash
openssl rand -hex 16
```

Подключайте базу DEV-контура, а не рабочую, потому что модель видит то, что вернули ей
инструменты, в том числе строки базы.

## Шаг 3. Образ

Образ опубликован в двух реестрах. Основной — реестр GitHub `ghcr.io`, его `docker compose`
скачивает сам при первом запуске. Скачать образ заранее можно командой:

```bash
docker pull ghcr.io/spololin/ws_hcm_ai_assistant:latest
```

Если `ghcr.io` не открывается, возьмите образ с Docker Hub. Для этого раскомментируйте в `.env`
строку `ASSISTANT_IMAGE`:

```ini
ASSISTANT_IMAGE=docker.io/spololin/ws_hcm_ai_assistant
```

Тогда скачать образ заранее можно так:

```bash
docker pull docker.io/spololin/ws_hcm_ai_assistant:latest
```

## Шаг 4. Запуск

```bash
docker compose up -d
```

В результате команда должна напечатать `Container ws_hcm_ai_assistant Started`.

## Шаг 5. Готовность

Первый старт занимает 1–5 минут, потому что ассистент читает схемы и данные из базы. Порт при
этом уже отвечает.

```bash
curl http://localhost:3100/readyz
```

- если ответ `{"status":"starting", ...}`, загрузка ещё не закончилась, подождите;
- если ответ `{"status":"ready", ...}`, ассистент готов к работе;
- если ответа нет, смотрите журнал `docker compose logs -f` и главу
  [«Если что-то пошло не так»](09-troubleshooting.md).

В ответе `ready` поле `hcm_version` показывает сборку вашей HCM, а `db_type` — СУБД. С токеном
ответ подробнее, в нём есть и число разобранных объектов платформы:

```bash
curl -H "Authorization: Bearer <MCP_AUTH_TOKEN>" http://localhost:3100/readyz
```

Ход загрузки виден в журнале:

```bash
docker compose logs -f
```

Строки вида `step load-objects ok` и `step build-schemas ok` — этапы загрузки. После них
появляются `bootstrap ready` и последняя строка старта `server ready` с адресами MCP и дашборда.

Проверка: откройте `http://<хост>:3100/dashboard/` и войдите с токеном `MCP_AUTH_TOKEN`. На
«Обзоре» в карточке «Ассистент» должны быть видны версия ассистента, сборка вашей HCM и СУБД.

![Карточка «Ассистент» на «Обзоре» после первого запуска](img/overview-assistant.png)

## Шаг 6. MCP-клиент

Подключите MCP-клиент по главе [«Подключение MCP-клиентов»](04-clients.md). Адрес сервера —
`http://<хост>:3100/mcp`, заголовок — `Authorization: Bearer <MCP_AUTH_TOKEN>`.

---

## Расположение каталога WebSoftServer

Ассистенту нужен доступ на чтение к корню `WebSoftServer`. При старте он читает
`wtv/wtv_common.xml` и файлы `*.xmd` со схемой объектов. Дальше, когда модель просит показать код,
он читает файлы по ссылкам `x-local://…` и от веб-корня: обработчики событий, удалённые действия,
выборки, агенты, показатели, шаблоны страниц, библиотеки. Один раз после старта ассистент обходит
каталоги `wtv`, `wt/web`, `components`, `custom` и ищет, откуда отправляются уведомления.

Поэтому **подключайте корень `WebSoftServer` целиком**, а не отдельные папки.

### Вариант 1. Папка на сервере с Docker

Укажите путь в `HCM_HOST_PATH`:

```ini
# Windows, Docker Desktop
HCM_HOST_PATH=C:/Program Files/WebSoft/WebSoftServer
# Linux
HCM_HOST_PATH=/opt/websoft/WebSoftServer
# macOS
HCM_HOST_PATH=/Users/me/WebSoftServer
# Docker Engine внутри WSL (диски Windows видны как /mnt/c)
HCM_HOST_PATH=/mnt/c/Program Files/WebSoft/WebSoftServer
```

В пути Windows пишите прямые слеши и не берите путь в кавычки.

На Linux каталог должен читаться пользователем с uid 1000, потому что под ним работает процесс
внутри контейнера. Проверка: `sudo -u '#1000' ls <путь>`.

### Вариант 2. Сетевая папка

Подключите её как том Docker. В конце `docker-compose.yml` есть готовый закомментированный блок
`hcm-share` для cifs и nfs. Раскомментируйте нужный, замените в сервисе строку тома
`"${HCM_HOST_PATH:?...}:/hcm:ro"` на `hcm-share:/hcm:ro` и заполните `HCM_SHARE_*` в `.env`.

Пример для папки Windows под доменной учётной записью, путь
`\\wt-srv01.corp.local\D$\Websoft\WebSoftServer`:

```ini
HCM_SHARE_HOST=wt-srv01.corp.local
HCM_SHARE_NAME='D$/Websoft/WebSoftServer'
HCM_SHARE_USER=ivanov
HCM_SHARE_PASSWORD=...
HCM_SHARE_DOMAIN=CORP
```

- Домен указывается отдельной переменной, а не в логине. Том подключает ядро Linux внутри Docker,
  и запись `CORP\ivanov` оно не разбирает. Для локальной учётной записи сервера `HCM_SHARE_DOMAIN`
  не заполняйте. Домен — часть до обратного слеша в выводе `whoami`.
- Имя папки со знаком `$` берите в одинарные кавычки, иначе Compose примет `$` за подстановку
  переменной. Административная папка `D$` требует учётную запись с правами администратора на
  сервере.
- Пароль не должен содержать запятую и кавычки, потому что параметры подключения разделяются
  запятыми.
- Том создаётся при первом `docker compose up` и дальше не меняется. После правки `HCM_SHARE_*`
  пересоздайте его. Команда удаляет контейнер и том сетевой папки, логи и настройки остаются:

  ```bash
  docker compose down && docker volume rm ws_hcm_ai_assistant_hcm-share
  ```

- Ошибки подключения видны прямо в выводе `docker compose up`. `mount error(13)` означает
  неверный логин, пароль или домен, `mount error(2)` — неверный путь в `HCM_SHARE_NAME`. Если
  видно `could not resolve address`, имя сервера не разрешается. Тогда укажите в
  `HCM_SHARE_HOST` IP-адрес вместо имени.

Запасной путь — подключить сетевую папку средствами операционной системы и указать получившийся
путь в `HCM_HOST_PATH`. На Windows с Docker Desktop подключённый сетевой диск (`Z:\`) контейнеру
**не виден**. Подключайте папку внутри WSL (`sudo mount -t cifs …`) и указывайте путь `/mnt/…`.

### Вариант 3. Каталог внутри другого контейнера

Если HCM работает в Docker и каталог лежит на томе, подключите тот же том к сервису ассистента.
Если каталог лежит в слоях образа HCM, скопируйте его наружу:

```bash
docker cp <контейнер-hcm>:/path/to/WebSoftServer ./WebSoftServer
```

и укажите путь к копии.

### Вариант 4. Каталога рядом нет

Скопируйте его один раз на сервер с Docker. Минимально нужны `wtv/` и `wt/web/`. Для поиска мест
отправки уведомлений нужны ещё `components/` и `custom/`, а для чтения журналов сервера HCM нужен
каталог `Logs/`. После обновления платформы копию нужно обновить:

```powershell
robocopy \\сервер\WebSoftServer C:\ws_hcm_ai_assistant\WebSoftServer /MIR
```

```bash
rsync -a --delete сервер:/opt/websoft/WebSoftServer/ ./WebSoftServer/
```

Ассистент читает каталог при старте, поэтому после обновления копии перезапустите контейнер:
`docker compose up -d`.

## Если не получилось

| Где | Что видно | Причина и что делать |
| --- | --- | --- |
| `docker compose up` | `Укажите HCM_HOST_PATH в .env — путь к каталогу WebSoftServer` | В `.env` нет пути к каталогу. Заполните `HCM_HOST_PATH` |
| Журнал контейнера | `MCP_AUTH_TOKEN не задан: сервер виден всем, кто видит порт` | Токен пустой. Задайте `MCP_AUTH_TOKEN` в `.env` и выполните `docker compose up -d` |
| `docker compose up` | `mount error(13)`, `mount error(2)` | Ошибка подключения сетевой папки, см. [вариант 2](#вариант-2-сетевая-папка) |
| `/readyz` | долго `"status":"starting"` | Первая загрузка схемы ещё не закончилась. Через сетевую папку она дольше. Ход загрузки виден в `docker compose logs -f` |

Остальные неполадки описаны в главе [«Если что-то пошло не так»](09-troubleshooting.md).
