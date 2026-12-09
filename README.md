# Claude Service

Центральный сервис-мост **Telegram ↔ Claude Code CLI** на сервере. Живёт **рядом с
проектами** (`/home/boris/projects/ClaudeService`), а не внутри какого-либо из них, и
обслуживает их все: чат с Claude, очередь задач с приоритетом, переключение проектов,
мониторинг VPS, git-операции.

## Архитектура (push-модель)

```
Telegram → nginx /devbot/webhook → devbot (Docker) → Redis tg:queue
                                                        │
                          watch-triggers.sh (systemd tg-bridge) маршрутизирует:
                            now  → инжект в tmux-сессию agent (окно main)
                            hold → tg:hold:<project>        (по простою сессии)
                            prio → tg:hold:prio:<project>   (раньше обычных)
                                                        │
                                             Claude Code CLI (tmux)
   ^ исходящие: Claude сам шлёт итог через scripts/tg-send.sh / tg-ask.sh
```

Мост **только доставляет** входящие и не ждёт/не скрапит ответ — итог Claude отправляет сам.
Свой **Redis**, **без Postgres** (весь стейт в Redis). Публичный nginx проекта проксирует
webhook в devbot по общей docker-сети `claude-net`.

## Очередь и префиксы

| Ввод | Поведение |
|------|-----------|
| обычный текст | инжектится в активную сессию **сразу** |
| `!текст` | в очередь **текущего** проекта (доставится по простою) |
| `!!!текст` | в **приоритет** очереди текущего проекта |
| `!<код> текст` | в очередь **другого** проекта (`код` ∈ реестр: game, cm, uq) |
| `!!!<код> текст` | в приоритет очереди другого проекта |

У каждого проекта **своя очередь**: живёт только сессия текущего проекта, поэтому
кросс-проектная задача ждёт в очереди своего проекта и вливается при переключении на него.
Первый токен после `!` считается кодом проекта, только если совпадает с id из реестра —
иначе это обычный текст.

## Проекты (реестр)

Единый источник правды — `scripts/projects.sh` (`PROJECT_DIRS` + `PROJECT_NAMES`). Мост при
старте публикует реестр в Redis `cs:projects` (HASH id→имя); оттуда devbot строит меню
«📁 Проект» и валидирует коды. **Добавить проект = 2 шага:**
1. Строка в `PROJECT_DIRS` + `PROJECT_NAMES` (`scripts/projects.sh`).
2. Перезапустить мост: `sudo systemctl restart tg-bridge` (он перечитает реестр и обновит
   `cs:projects`). Пересобирать devbot **не нужно** — меню строится динамически.

### Запись диалога в историю проекта

Переписка с ботом может складываться в `docs/history/<дата>.md` того проекта, который
сейчас активен: сообщения пользователя пишет мост, ответы — `tg-send.sh` и `tg-ask.sh`.
Вывод терминала туда не попадает — он через эти точки не проходит.

Нужно это публичным учебным репозиториям (`my_portal`), где переписка «что попросили →
что вышло» лежит рядом с кодом. **По умолчанию выключено везде.** Включается созданием
файла `docs/history/.enabled` в каталоге проекта; удаление файла запись прекращает.

Домашние пути, IP-адреса и всё похожее на токен заменяются заглушками (`history-log.sh`).

tmux-сессия называется `agent`, в ней одно окно `main` и один процесс: Grok или Claude.

Переключение проекта: кнопка «📁 Проект» или `scripts/switch-project.sh <id>`. Та же модель
перезапускается в каталоге проекта, контекст чата теряется. `~/.claude-current-project`
пишется только после успеха.

Переключение модели: кнопка «🧠 Модель». Тот же проект, процесс заменяется, контекст чата
теряется. Выбор лежит в `~/.cs-current-model`. После обновления бота нижнюю клавиатуру
обновляет `/keyboard_update`.

## Состав

| Путь | Назначение |
|------|-----------|
| `docker-compose.yml` | devbot + Redis (сеть claude-net); сервер Telegram Bot API (профиль `bot-api`) |
| `devbot/` | Node-сервис: webhook, кнопки меню, очередь |
| `scripts/watch-triggers.sh` | мост Redis→tmux (systemd `tg-bridge`) |
| `scripts/switch-project.sh` | переключение проекта с верификацией |
| `scripts/start-claude.sh` | автостарт сессии после ребута (`claude-autostart`) |
| `scripts/projects.sh` | реестр проектов (единый источник правды) |
| `scripts/tg-send.sh` | отправка итога пользователю |
| `scripts/check-bridge.sh` | аудит обратной связи по всем проектам реестра |
| `scripts/tg-ask.sh` | вопрос с inline-кнопками вариантов |
| `scripts/history-log.sh` | запись диалога в `docs/history/` проекта (по флагу) |
| `scripts/reboot-vps.sh` | перезагрузка VPS |
| `scripts/systemd/` | юниты `tg-bridge`, `claude-autostart`; исключение чата из needrestart |
| `deploy/` | nginx-сниппет, `.env.example` |

## Установка / развёртывание

Разово на сервере:

```bash
cd /home/boris/projects/ClaudeService
cp deploy/.env.example .env        # заполни DEVBOT_TOKEN, TELEGRAM_ADMIN_CHAT_ID, WEBHOOK_URL
docker network create claude-net   # разово
docker compose up -d --build       # redis + devbot

# nginx проекта (публичный HTTPS) → подключить к сети и добавить webhook-локацию:
docker network connect claude-net <nginx-container>
#   вставь блок из deploy/nginx.snippet.conf в server{} и перезагрузи nginx

# systemd-мост и автостарт:
sudo bash scripts/install-systemd.sh

# запусти tmux-сессию 'agent' на хосте (её слушает мост; внутри Grok или Claude)
```

Или одной командой: `bash install.sh` (Linux/VPS).

**Собрать сервис с нуля через сессию Claude** (плейбук промптов для чистого VPS,
универсальный — не привязан к пользователю): `docs/vps-rebuild-prompts.md`.

**Перенос на другой VPS** (кросс-проектный чеклист — все проекты + этот сервис):
`docs/vps-migration.md`.

**Windows (Docker Desktop):** контейнерную часть (redis + devbot) поднимает
`powershell -ExecutionPolicy Bypass -File .\install.ps1`. Host-оркестрация
(systemd-мост, tmux-сессия `agent`, автостарт, симлинки) — только Linux/VPS;
на Windows её нет, разворачивай эту часть на самом сервере.

Проверка: `docker compose logs devbot --tail=5` и `systemctl is-active tg-bridge`.

### Свой сервер Telegram Bot API

Глобальный для ботов сервера: бот, которому мало 50 МБ на файл, шлёт через
него до 2000 МБ. Ключи `TELEGRAM_API_ID`/`TELEGRAM_API_HASH` — с my.telegram.org
→ API development tools, вписываются в `.env` руками (не через Telegram:
переписка уходит в публичные репозитории).

```bash
docker compose --profile bot-api up -d telegram-bot-api
```

Адрес для проектов (сеть `shared-data`): `http://claudeservice-telegram-bot-api-1:8081`.
Перед переездом бота — `logOut` у облака:
`curl -s https://api.telegram.org/bot<токен>/logOut`. После него бот сразу
работает на своём сервере, а в облако вернуться может только через 10 минут.
Смешивать облако и свой сервер для одного бота нельзя.

### Смена секретов без перезапуска

`.env` монтируется в devbot каталогом (`./ → /cs-root:ro`), а `config.js`
перечитывает `DEVBOT_TOKEN`, `TELEGRAM_ADMIN_CHAT_ID` и `WEBHOOK_URL` из файла
на лету (кэш по mtime). Поэтому смена этих значений в `.env` подхватывается
**без пересоздания контейнера** — правки применяются со следующего запроса.
Исключения: `REDIS_HOST`/`REDIS_PORT` (соединение живёт с запуска) и сам
`WEBHOOK_URL` в части регистрации вебхука (setWebhook вызывается на старте).

> Один раз после обновления на эту схему контейнер нужно пересоздать
> (`docker compose up -d` подхватит новый mount), дальше рестарт не требуется.

## Подключение проекта

Достаточно добавить строку в `PROJECT_DIRS` (`scripts/projects.sh`) — симлинки
обратной связи и контракт `[TG]` в `CLAUDE.md` проект получает сам: их
создаёт `project_ensure_bridge` при переключении (`switch-project.sh`) и при
автостарте (`start-claude.sh`). Руками ничего доделывать не нужно.

Проверить состояние всех проектов (что ответы уйдут отовсюду):

```bash
scripts/check-bridge.sh          # все проекты; ненулевой код = есть проблемы
scripts/check-bridge.sh pt       # один проект
```

Если нужно подключить каталог вне реестра — те же симлинки руками:

```bash
cd <project>/scripts
ln -sf /home/boris/projects/ClaudeService/scripts/tg-send.sh tg-send.sh
ln -sf /home/boris/projects/ClaudeService/scripts/tg-ask.sh  tg-ask.sh
```

Скрипты резолвят свой реальный путь через `readlink`, поэтому `.env` и Redis берут из
ClaudeService независимо от того, из какого проекта их вызвали.

## Конвенции для Claude (добавить в CLAUDE.md проекта)

- Сообщения из Telegram приходят с префиксом `[TG]`.
- Итог: `scripts/tg-send.sh "…"`; варианты: `scripts/tg-ask.sh "Вопрос?" "в1" "в2"`.
- Долгие задачи не обрезаются — шли итог, когда реально закончил.
