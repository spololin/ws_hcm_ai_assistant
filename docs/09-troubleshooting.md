# Если что-то пошло не так

Сначала посмотрите таблицу частых неполадок ниже и уведомления в дашборде, потому что ассистент
сам пишет, что не так и что сделать. Если это не помогло, откройте Issue по шаблону «Ошибка» и приложите:

- вывод `curl http://localhost:3100/healthz`;
- вывод `docker compose ps`;
- `logs/startup-<дата>.log` и `logs/errors-<дата>.log`;
- выгрузку телеметрии (глава [«Обратная связь»](07-feedback.md));
- что делали и что ожидали увидеть.

**Пароли базы и `MCP_AUTH_TOKEN` в Issue не вставляйте.**

## Частые неполадки

| Где | Что видно | Причина и что делать |
| --- | --- | --- |
| `docker compose up` | `Укажите HCM_HOST_PATH в .env — путь к каталогу WebSoftServer` | В `.env` нет пути к каталогу `WebSoftServer`. Заполните `HCM_HOST_PATH` |
| Журнал контейнера, контейнер перезапускается | `MCP_AUTH_TOKEN не задан: сервер виден всем, кто видит порт` | Токен пустой. Задайте `MCP_AUTH_TOKEN` в `.env` и выполните `docker compose up -d` |
| Журнал контейнера, контейнер перезапускается | `Config validation error: "DB_PORT" must be a number` | Пустое значение у переменной-числа или флага, здесь `DB_PORT=`. Удалите строку или закомментируйте её `#`, тогда действует значение по умолчанию. См. главу [«Справочник настроек .env»](13-settings.md#как-устроен-env) |
| Журнал контейнера, контейнер перезапускается | ошибка подключения к базе | Неверные `DB_*` в `.env`, или база не видна с сервера с Docker. См. раздел [«Сеть и порты»](02-database-user.md#сеть-и-порты) |
| `/readyz` | долго `"status":"starting"` | Первая загрузка схемы ещё не закончилась. Ход загрузки виден в `docker compose logs -f` |
| MCP-клиент | `401 Unauthorized` | Токен клиента не совпадает с `MCP_AUTH_TOKEN`. См. главу [«Подключение MCP-клиентов»](04-clients.md#если-не-подключается) |
| Дашборд | «Токен не подошёл» | Введите токен заново, он должен совпадать с `MCP_AUTH_TOKEN` в `.env` |
| Дашборд, `/readyz` | «Гибридный поиск не работает», `"search_mode":"bm25"` | Модель поиска не скачалась, см. [раздел ниже](#гибридный-поиск-не-работает) |
| Дашборд | «Запись в HCM не работает» | Open API HCM не принимает запись, см. [«Если запись не работает»](11-write-api.md#если-запись-не-работает) |
| После правки `.env` | Ассистент работает с прежними настройками | Настройки применяет только `docker compose up -d`. `docker compose restart` и перезапуск в Docker Desktop оставляют прежние значения |

## Кажется, что консоль зависла

Так и должно быть. Последняя строка старта `server ready` содержит адреса MCP и дашборда. После неё
ассистент в консоль почти ничего не пишет. Запросы и вызовы инструментов уходят в файлы
`logs/access-<дата>.log` и `logs/mcp-usage-<дата>.log`, а статистика вызовов видна в дашборде.

Проверка: выполните `curl http://localhost:3100/readyz`. В ответе должно быть `"status":"ready"`.

## Гибридный поиск не работает

В дашборде появляется уведомление «Гибридный поиск не работает». Ассистент при этом работает, а
поиск по функциям платформы выполняется по словам. Чаще всего модель поиска не скачалась. В
уведомлении написано, что случилось и что делать. Тот же текст есть в ответе `/readyz`, поле
`search_hint`.

### Антивирус или прокси перехватывает HTTPS

Причину называет `search_error`: `SELF_SIGNED_CERT_IN_CHAIN` или
`UNABLE_TO_GET_ISSUER_CERT_LOCALLY`. Так бывает, когда антивирус проверяет защищённые соединения
(Kaspersky, ESET, Avast, Dr.Web) или прокси подставляет свой сертификат. Система ему доверяет,
поэтому браузер работает. А у контейнера свой набор корневых сертификатов, и соединение из него
не проходит.

Модель поиска — единственное, что ассистент скачивает из интернета, поэтому достаточно
[скачать её вручную](#скачать-модель-вручную). Если хотите, чтобы ассистент скачивал её сам,
подключите сертификат:

1. Выгрузите корневой сертификат перехватчика в файл `certs/ca.pem` рядом с
   `docker-compose.yml`. Как это сделать в вашей ОС, написано [ниже](#как-выгрузить-сертификат).
2. Добавьте в `.env` строку:

   ```ini
   NODE_EXTRA_CA_CERTS=/app/certs/ca.pem
   ```

   Если `.env` создан из `.env.example` версии 2.3.1 или новее, строка там уже есть
   закомментированной, и достаточно убрать `#`. При обновлении `.env` не меняется, поэтому у тех,
   кто ставил раньше, этой строки нет.
3. Выполните `docker compose up -d`. Нужна именно эта команда, потому что `docker compose restart`
   и перезапуск в Docker Desktop оставляют прежние настройки и `.env` не перечитывают. Через несколько минут
   `/readyz` покажет `"search_mode":"hybrid_building"`, а после расчёта векторов — `"hybrid"`.

Отключать проверку сертификатов (`NODE_TLS_REJECT_UNAUTHORIZED=0`) не нужно, потому что это
выключит её для всех соединений ассистента.

#### Как выгрузить сертификат

Файл должен быть в формате PEM, то есть текстом, который начинается с `-----BEGIN CERTIFICATE-----`.
Сертификатов в нём может быть несколько, лишние не мешают.

**Кто перехватывает соединение.** На macOS и Linux это показывает команда:

```bash
openssl s_client -connect huggingface.co:443 -servername huggingface.co </dev/null 2>/dev/null | openssl x509 -noout -issuer
```

Если в `issuer` указан антивирус, прокси или ваша компания, соединение перехватывает он. Если
там Amazon или другой публичный центр сертификации, перехвата нет и причина в другом. Если там
что-то незнакомое, разберитесь, кто это, прежде чем доверять ему.

**Windows.** В PowerShell из папки ассистента:

```powershell
$req = [Net.HttpWebRequest]::Create('https://huggingface.co/')
try { $req.GetResponse().Dispose() } catch {}
$leaf = [Security.Cryptography.X509Certificates.X509Certificate2]$req.ServicePoint.Certificate
$chain = New-Object Security.Cryptography.X509Certificates.X509Chain
[void]$chain.Build($leaf)
$chain.ChainElements | ForEach-Object { $_.Certificate.Subject }
New-Item -ItemType Directory -Force certs | Out-Null
$chain.ChainElements | Select-Object -Skip 1 | ForEach-Object {
  "-----BEGIN CERTIFICATE-----"
  [Convert]::ToBase64String($_.Certificate.RawData, 'InsertLineBreaks')
  "-----END CERTIFICATE-----"
} | Out-File -Encoding ascii certs\ca.pem
```

Скрипт печатает цепочку сертификатов. Первым напечатан сертификат сайта, за ним сертификат того, кто
перехватывает соединение, например `Kaspersky Anti-Virus Personal Root Certificate`. В файл скрипт
сохраняет всё, кроме сертификата сайта.

**macOS.** Сертификат перехватчика лежит в Связке ключей. В терминале из папки ассистента,
подставив часть имени из `issuer`:

```bash
mkdir -p certs && security find-certificate -a -p -c "Kaspersky" > certs/ca.pem
```

Без терминала: «Связка ключей» → найдите сертификат → «Файл» → «Экспортировать объекты» → формат
«Privacy Enhanced Mail (.pem)» → сохраните как `certs/ca.pem`.

**Linux.** Обычно HTTPS перехватывает прокси, и его сертификат администратор уже установил в
систему. Достаточно скопировать системный набор корневых сертификатов целиком, в нём есть и этот.
Debian, Ubuntu:

```bash
mkdir -p certs && cp /etc/ssl/certs/ca-certificates.crt certs/ca.pem
```

RHEL, Fedora, Astra и другие системы с `ca-trust`:

```bash
mkdir -p certs && cp /etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem certs/ca.pem
```

Сертификат, добавленный вручную, лежит в `/usr/local/share/ca-certificates/` (Debian, Ubuntu) или
`/etc/pki/ca-trust/source/anchors/` (RHEL). Его файл `.crt` уже в формате PEM, достаточно
скопировать его как `certs/ca.pem`.

**Проверка.** Скачивается ли модель с этим файлом, можно проверить до перезапуска ассистента.
Ответ `200` означает, что всё в порядке:

```bash
docker run --rm -v ./certs:/certs:ro -e NODE_EXTRA_CA_CERTS=/certs/ca.pem -e U=https://huggingface.co/Xenova/multilingual-e5-small/resolve/main/config.json --entrypoint node ghcr.io/spololin/ws_hcm_ai_assistant:latest -e "fetch(process.env.U).then(r=>console.log(r.status)).catch(e=>console.log(e.message,e.cause))"
```

### Скачать модель вручную

Если у контейнера нет доступа в интернет или вы не хотите возиться с сертификатом, скачайте модель
сами и положите в папку `models` рядом с `docker-compose.yml`. Ассистент подключит модель оттуда и
в интернет не обратится, а векторы посчитает сам.

Нужны четыре файла, самый большой из них `model_quantized.onnx` весит около 113 МБ:

```text
models/
  Xenova/multilingual-e5-small/
    config.json
    tokenizer.json
    tokenizer_config.json
    onnx/model_quantized.onnx
```

**Windows.** В PowerShell из папки ассистента:

```powershell
$base = 'https://huggingface.co/Xenova/multilingual-e5-small/resolve/main'
$dir = 'models\Xenova\multilingual-e5-small'
New-Item -ItemType Directory -Force "$dir\onnx" | Out-Null
foreach ($f in 'config.json','tokenizer.json','tokenizer_config.json','onnx/model_quantized.onnx') {
  curl.exe -L --fail -o "$dir\$($f -replace '/','\')" "$base/$f"
}
```

Используйте именно `curl.exe` из PowerShell. Он доверяет тем же сертификатам, что и Windows,
поэтому скачивает файлы и при антивирусе, который перехватывает HTTPS. `curl` из Git Bash или
Cmder может оказаться другим, со своим набором сертификатов.

**macOS и Linux.** В терминале из папки ассистента:

```bash
base=https://huggingface.co/Xenova/multilingual-e5-small/resolve/main
dir=models/Xenova/multilingual-e5-small
mkdir -p "$dir/onnx"
for f in config.json tokenizer.json tokenizer_config.json onnx/model_quantized.onnx; do curl -L --fail -o "$dir/$f" "$base/$f"; done
```

**Через браузер.** Откройте четыре ссылки и разложите скачанные файлы по папкам, как на схеме
выше:

- https://huggingface.co/Xenova/multilingual-e5-small/resolve/main/config.json
- https://huggingface.co/Xenova/multilingual-e5-small/resolve/main/tokenizer.json
- https://huggingface.co/Xenova/multilingual-e5-small/resolve/main/tokenizer_config.json
- https://huggingface.co/Xenova/multilingual-e5-small/resolve/main/onnx/model_quantized.onnx

Если на сервере с ассистентом интернета нет вовсе, скачайте файлы на любом другом компьютере и
перенесите папку `models` целиком.

Затем задайте в `.env` `SEARCH_HYBRID_ENABLED=true` и выполните `docker compose up -d`. Через
несколько минут `/readyz` покажет `"search_mode":"hybrid_building"`, а после расчёта векторов —
`"hybrid"`.
