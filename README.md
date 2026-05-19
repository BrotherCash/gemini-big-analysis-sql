# Big Analysis SQL Assistant — Gemini CLI Extension

Расширение для [Gemini CLI](https://github.com/google-gemini/gemini-cli), превращающее его в SQL-ассистента для базы **Big Analysis** (PostgreSQL) через Metabase.

В одном пакете:
- 🔌 MCP-сервер [`@cognitionai/metabase-mcp-server`](https://github.com/CognitionAI/metabase-mcp-server) (read-only режим)
- 📜 Системный промпт: ассистент возвращает чистый SQL по запросу на естественном языке
- 📚 JSON-схема 24 таблиц `big_*` подгружается в контекст модели автоматически
- ⚡ Slash-команды: `/sql:run`, `/sql:explain`, `/sql:check-schema`, `/sql:find-card`

## ⚠️ Важно: область действия

Системный промпт extension'а жёстко переключает Gemini в режим **«только SQL, без объяснений»**. Если оставить extension включённым глобально, *любая* сессия `gemini` — даже не связанная с аналитикой — будет вести себя как SQL-ассистент. На общие вопросы («объясни как работает rsync», «помоги с Python») ответы выйдут странными.

**Поэтому установку рекомендуется ограничивать workspace'ом** — отдельной папкой, в которой ты работаешь с аналитикой OML. Шаги ниже это учитывают.

## Требования

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) установлен
- Node.js **20.19.0+** и `npx` (для запуска MCP-сервера)
- Доступ к Metabase с включённой возможностью создавать API-ключи

## Установка

### Вариант 1: из GitHub, только в нужной папке (рекомендуется)

```bash
# 1. Установить пакет (Gemini CLI положит его в ~/.gemini/extensions/)
gemini extensions install https://github.com/BrotherCash/gemini-big-analysis-sql

# 2. Сразу выключить глобально
gemini extensions disable big-analysis-sql

# 3. Перейти в рабочую папку и включить только тут
cd ~/path/to/analytics
gemini extensions enable big-analysis-sql --scope=workspace
```

При установке Gemini CLI спросит:

```
? Metabase URL: https://metabase.example.com
? Metabase API Key: ********
```

Ключ хранится в системном keychain (не в открытом виде в файлах).

Теперь SQL-ассистент работает **только** при запуске `gemini` из `~/path/to/analytics` (или его подпапок). В других местах Gemini ведёт себя как обычно.

### Вариант 2: глобально (если устраивает SQL-режим везде)

```bash
gemini extensions install https://github.com/BrotherCash/gemini-big-analysis-sql
```

Без шагов с `disable`/`enable --scope=workspace` extension активен в каждой сессии `gemini` независимо от папки.

### Вариант 3: локально, для разработки extension'а

```bash
git clone https://github.com/BrotherCash/gemini-big-analysis-sql
cd gemini-big-analysis-sql
gemini extensions link .
```

`link` создаёт симлинк, так что любые правки в `GEMINI.md` или `schema.md` подхватываются после перезапуска `gemini` без переустановки.

## Как получить Metabase API Key

1. Залогинься в Metabase под админом.
2. **Settings → Admin → Authentication → API Keys → Create API Key**.
3. Дай ключу права с доступом к нужной БД (для read-only ассистента достаточно роли с правом на чтение).
4. Скопируй ключ — он показывается один раз.

## Использование

После установки перейди в рабочую папку и запусти `gemini`. Проверь, что extension активен:

```
/extensions list
```

Должна появиться запись `big-analysis-sql` со статусом `enabled`. Если есть — задавай вопросы на русском:

```
Покажи количество активных клиентов по филиалам за прошлый месяц
```

Ассистент вернёт SQL, потом можно попросить выполнить его через MCP-сервер Metabase.

## Slash-команды

По умолчанию (просто `gemini` + вопрос) ассистент работает в режиме «строгий SQL-only» — возвращает только код. Команды переключают режим под конкретную задачу:

### `/sql:run <описание запроса>`
Сгенерировать SQL **и сразу выполнить** через Metabase MCP, вернуть результат таблицей. Используй, когда нужны цифры, а не код.
```
/sql:run покажи топ-10 клиентов по платежам за прошлый месяц
```

### `/sql:explain <SQL>`
Объяснить готовый SQL человеческим языком на русском, с бизнес-смыслом и предупреждениями о потенциальных проблемах.
```
/sql:explain SELECT c.name, SUM(p.amount) FROM big_analysis_clients c JOIN big_analysis_payments p ON p.client_id = c.client_id WHERE p.date >= '2025-01-01' GROUP BY c.name
```

### `/sql:check-schema <имя таблицы>`
Сверить локальную `schema.md` с актуальной структурой таблицы в Metabase. Возвращает дельту и готовый JSON-патч.
```
/sql:check-schema big_analysis_orders
```

### `/sql:find-card <тема>`
Найти существующие сохранённые вопросы в Metabase по теме, чтобы переиспользовать чей-то SQL вместо изобретения велосипеда.
```
/sql:find-card платежи по филиалам
```

Полный список доступен через `/help` после запуска `gemini`.

## Управление

```bash
gemini extensions list                                          # список установленных
gemini extensions enable  big-analysis-sql --scope=workspace    # включить в текущей папке
gemini extensions disable big-analysis-sql --scope=workspace    # выключить в текущей папке
gemini extensions enable  big-analysis-sql                      # включить везде
gemini extensions disable big-analysis-sql                      # выключить везде
gemini extensions uninstall big-analysis-sql                    # удалить пакет полностью
gemini extensions config   big-analysis-sql                     # сменить URL/API-ключ
```

## Обновление схемы

Если в базе появились новые таблицы — открой `schema.md`, дополни JSON внутри fenced-блока, закоммить, и пользователи получат обновление через:

```bash
gemini extensions update big-analysis-sql
```

## Структура репозитория

```
gemini-big-analysis-sql/
├── gemini-extension.json   # манифест: MCP-сервер + настройки
├── GEMINI.md               # системный промпт SQL-ассистента
├── schema.md               # JSON-схема таблиц базы Big Analysis
├── commands/sql/           # slash-команды (/sql:run, /sql:explain, ...)
│   ├── run.toml
│   ├── explain.toml
│   ├── check-schema.toml
│   └── find-card.toml
└── README.md               # этот файл
```
