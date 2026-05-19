# Big Analysis SQL Assistant — Gemini CLI Extension

Расширение для [Gemini CLI](https://github.com/google-gemini/gemini-cli), превращающее его в SQL-ассистента для базы **Big Analysis** (PostgreSQL) через Metabase.

В одном пакете:
- 🔌 MCP-сервер [`@cognitionai/metabase-mcp-server`](https://github.com/CognitionAI/metabase-mcp-server) (read-only режим)
- 📜 Системный промпт: ассистент возвращает чистый SQL по запросу на естественном языке
- 📚 JSON-схема 24 таблиц `big_*` подгружается в контекст модели автоматически

## Требования

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) установлен
- Node.js **20.19.0+** и `npx` (для запуска MCP-сервера)
- Доступ к Metabase с включённой возможностью создавать API-ключи

## Установка

### Вариант 1: из GitHub (рекомендуется)

```bash
gemini extensions install https://github.com/YOUR_USERNAME/gemini-big-analysis-sql
```

Замени `YOUR_USERNAME` на свой логин после форка/публикации репозитория.

При установке Gemini CLI спросит:

```
? Metabase URL: https://metabase.example.com
? Metabase API Key: ********
```

Ключ хранится в системном keychain (не в открытом виде в файлах).

### Вариант 2: локально (для тестов / правок)

```bash
git clone https://github.com/YOUR_USERNAME/gemini-big-analysis-sql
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

После установки запусти `gemini` и проверь, что extension активен:

```
/extensions list
```

Должна появиться запись `big-analysis-sql`. Если есть — задавай вопросы на русском:

```
Покажи количество активных клиентов по филиалам за прошлый месяц
```

Ассистент вернёт SQL, потом можно попросить выполнить его через MCP-сервер Metabase.

## Управление

```bash
gemini extensions list                       # список установленных
gemini extensions disable big-analysis-sql   # выключить (везде)
gemini extensions disable big-analysis-sql --scope=workspace  # только в текущем проекте
gemini extensions enable big-analysis-sql
gemini extensions uninstall big-analysis-sql
gemini extensions config big-analysis-sql    # сменить URL/API-ключ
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
├── schema.md               # JSON-схема таблиц base Big Analysis
└── README.md               # этот файл
```

## Лицензия

MIT (или укажи свою при публикации).
