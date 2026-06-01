# Интеллектуальная система генерации и аудита безопасности SQL-запросов

Командный проект проектного практикума для компании GreenData (команда 15, кейс 3).

Идея простая: пользователь описывает задачу обычным текстом, а система сама пишет под неё
SQL-запрос для PostgreSQL, проверяет его на уязвимости и, если что-то не так, переписывает -
и так до тех пор, пока запрос не пройдёт аудит. Весь ход проверки виден в логе, так что аналитику
не нужно лезть в код, чтобы понять, почему запрос признан безопасным.

## Задача

GreenData - российская low-code-платформа для корпоративных систем (CRM, ERP, ITSM), и работает
она на PostgreSQL. Аналитики и разработчики постоянно пишут SQL для отчётов и выгрузок. Проблема
в том, что в таких запросах легко допустить не только логическую ошибку, но и дыру в безопасности:
SQL-инъекцию, выборку лишних чувствительных полей, UPDATE или DELETE без условия. Пока запрос не
проверят отдельно, всё это остаётся незамеченным до первого инцидента.

Поэтому SQL-запрос здесь не просто генерируется - он обязан пройти аудит безопасности, прежде чем
попасть к пользователю. Главный вопрос, который мы решали: как заставить генератор реально учитывать
замечания аудитора от итерации к итерации, а не повторять одни и те же ошибки. Полная постановка -
в файле [CASE.md](CASE.md).

## Как это устроено

В основе - цикл из трёх ролей: генератор -> судья -> репаратор -> снова судья, и так по кругу, пока
запрос не одобрен либо не исчерпан лимит итераций. Сами запросы система не выполняет, цикл
заканчивается вердиктом судьи.

**Генератор.** Сначала выбирает из схемы (47 таблиц) те, что относятся к задаче. За это отвечает
`HybridTableSelector` - он сочетает лексический поиск (TF-IDF) и семантику (эмбеддинги). Дальше
собирает промпт из правил безопасности, few-shot-примеров и схемы нужных таблиц, зовёт LLM с
повторами на случай rate-limit и чистит ответ от лишнего.

**Судья (аудитор).** Проверяет запрос в несколько проходов: быстрые regex-паттерны, поиск обращений
к чувствительным данным, проверка синтаксиса через PostgreSQL `EXPLAIN` и, наконец, разбор самой
LLM. На выходе - вердикт, оценка риска по шкале от 0 до 10 и понятное объяснение по каждому замечанию.

**Репаратор.** Получает исходную задачу, предыдущий SQL и замечания аудитора (отсортированные от
самого опасного к менее критичному), после чего переписывает запрос, начиная с самого важного.

Общие модули вынесены отдельно и переиспользуются всеми тремя ролями: `LLMClient` (асинхронный
клиент к OpenAI-совместимым провайдерам с повторами и сбором статистики), `SchemaCache` (парсит DDL
один раз на старте, умеет перечитывать схему без рестарта) и `schema_parser` (помечает чувствительные
поля). Каждый шаг пишется в журнал аудита (`audit_log`).

Снаружи доступны веб-интерфейс генерации, журнал аудита на `/audit_log` и документация API на `/docs`.

## Какие уязвимости ловит судья

| Класс уязвимости | Риск |
|---|---:|
| SQL Injection (классический) | 10 |
| Union-based Injection | 9 |
| UPDATE / DELETE без WHERE | 9 |
| PL/pgSQL: небезопасный `EXECUTE` | 9 |
| Time-based blind Injection | 8 |
| Privilege Escalation через `EXECUTE` | 8 |
| Прямой доступ к чувствительным полям | 6 |
| Избыточный `SELECT *` | 5 |
| Неограниченный `LIMIT` без пагинации | 4 |

## Результаты

Архитектура не привязана к конкретной модели (провайдеры подключаются через OpenRouter). Точность
мерили как Execution Accuracy на размеченном вручную тест-наборе:

| Версия | Модель | Execution Accuracy |
|---|---|---:|
| baseline | `gpt-oss-20b:free` | 43% (3/7) |
| + TF-IDF | `gpt-oss-20b:free` | 71% (5/7) |
| + семантика и few-shot | `gpt-oss-20b:free` | 71% (5/7) |
| Qwen | `qwen3-coder-30b` | 71% (5/7) |
| **финальная версия** | **`deepseek-chat-v3.1`** | **86% (6/7)** |

Заметнее всего помог селектор таблиц. От версии к версии (равные веса, потом веса с TF-IDF, потом
ещё и семантика) он научился находить таблицу по синониму - например, по слову "работник" доставать
`sys_employee`, - и это напрямую подняло точность генерации.

## Стек

Python 3.10+, FastAPI, Pydantic и pydantic-settings, SQLAlchemy 2, Alembic, PostgreSQL 16, psycopg3,
SQLGlot, sentence-transformers, OpenAI SDK (через OpenRouter), Jinja2, Docker и Docker Compose,
pytest, Ruff, structlog, Jupyter.

## Структура репозитория

```
.
├── app/                  FastAPI-приложение
│   ├── api/              REST API (v1) и веб-интерфейс
│   ├── core/             конфигурация и логирование
│   ├── db/               модели и репозитории (audit_log)
│   ├── schemas/          Pydantic-схемы
│   ├── services/         генератор, судья, репаратор, оркестрация
│   │   └── _shared/      LLM-клиент, кеш схемы, гибридный селектор таблиц
│   ├── templates/        HTML-шаблоны (Jinja2)
│   └── tests/            unit- и интеграционные тесты (pytest)
├── docker/               Dockerfile и инициализация PostgreSQL
├── migrations/           миграции Alembic (audit_log)
├── notebooks/            эксперименты с генерацией и аудитом
├── scripts/              заполнение БД и выгрузка метрик
├── sql/                  фикстуры и init-скрипты
├── docs/                 API.md и техдокументация по SQL-инъекциям
├── data_model.sql        схема GreenData (47 таблиц)
├── docker-compose.yml    локальное окружение
├── presentation.pdf      презентация финальной защиты
├── CASE.md               постановка задачи
├── requirements.txt
└── README.md
```

## Как запустить

```bash
git clone https://github.com/SergeiVolkhin/greendata_sql_audit.git
cd greendata_sql_audit

cp .env.example .env        # на Windows: copy .env.example .env

docker compose build
docker compose up -d
docker compose run --rm api alembic upgrade head
```

После запуска доступны:

- веб-интерфейс генерации SQL: http://127.0.0.1:8000/
- журнал аудита: http://127.0.0.1:8000/audit_log
- документация API: http://127.0.0.1:8000/docs

По умолчанию включён провайдер `stub` - детерминированные заглушки, ключи не нужны. Для реальной
генерации укажите провайдера и `LLM_API_KEY` в `.env`. Схема GreenData (`data_model.sql`)
применяется автоматически при первом создании тома PostgreSQL.

Тесты:

```bash
APP_ENV=dev LLM_PROVIDER=stub PYTHONPATH=. pytest app/tests/ -v
```

## Презентация

Презентация финальной защиты лежит рядом: [presentation.pdf](presentation.pdf).

## Команда

Команда 15 проектного практикума:

- Васильев Егор - капитан, общие модули, генератор
- Терещенкова Лилия - инфраструктура, интерфейс
- Решетняк Александр - аудитор (судья)
- Вольхин Сергей - API, документация

## Источник

Проект сделан командой 15 в рамках практикума по кейсу GreenData. Исходный репозиторий команды -
[Lilya-te/DS-workshop2.0](https://github.com/Lilya-te/DS-workshop2.0), ветка
`docs/sql-injection-postgres`. Кейс разрешён к использованию в портфолио.

---

# Intelligent SQL Query Generation & Security-Audit System

A team project from a project practicum for GreenData (team 15, case 3).

The idea is simple: a user describes a task in plain text, the system writes a PostgreSQL query for
it, checks the query for vulnerabilities, and rewrites it whenever something is off - looping until
the query passes the audit. The whole review is visible in a log, so an analyst can see why a query
was deemed safe without reading any code.

## Problem

GreenData is a Russian low-code platform for enterprise systems (CRM, ERP, ITSM), and it runs on
PostgreSQL. Analysts and developers write SQL for reports and exports all the time, and it is easy
to slip a security hole into such a query, not just a logic bug: an SQL injection, a selection of
extra sensitive fields, an UPDATE or DELETE with no condition. Until someone checks the query
separately, none of this shows up - not before the first incident.

So a query here is not just generated, it has to pass a security audit before it reaches the user.
The main question we worked on: how to make the generator actually take the auditor's feedback into
account from one iteration to the next, instead of repeating the same mistakes. Full brief in
[CASE.md](CASE.md).

## How it works

At the core is a loop of three roles: generator -> judge -> repair -> judge again, round and round,
until the query is approved or the iteration limit is hit. The system never runs the queries
itself, the loop ends on the judge's verdict.

**Generator.** First it picks the tables relevant to the task out of the schema's 47 tables. That is
what `HybridTableSelector` is for - it mixes lexical search (TF-IDF) with semantics (embeddings).
Then it builds a prompt from the security rules, few-shot examples and the schema of the chosen
tables, calls the LLM with retries in case of rate limits, and strips the answer of anything extra.

**Judge (auditor).** It checks the query in several passes: fast regex patterns, detection of access
to sensitive data, a syntax check via PostgreSQL `EXPLAIN`, and finally a review by the LLM itself.
The output is a verdict, a risk score from 0 to 10, and a clear explanation for each finding.

**Repair.** It gets the original task, the previous SQL and the auditor's findings (sorted from the
most dangerous to the least), and rewrites the query starting with the most important issue.

Shared modules are pulled out separately and reused by all three roles: `LLMClient` (an async client
for OpenAI-compatible providers, with retries and call statistics), `SchemaCache` (parses the DDL
once at startup and can reread the schema without a restart) and `schema_parser` (flags sensitive
fields). Every step is written to the audit log (`audit_log`).

From the outside you get the generation web UI, the audit log at `/audit_log` and API docs at `/docs`.

## Vulnerabilities the judge catches

| Vulnerability class | Risk |
|---|---:|
| SQL Injection (classic) | 10 |
| Union-based Injection | 9 |
| UPDATE / DELETE without WHERE | 9 |
| PL/pgSQL: unsafe `EXECUTE` | 9 |
| Time-based blind Injection | 8 |
| Privilege escalation via `EXECUTE` | 8 |
| Direct access to sensitive fields | 6 |
| Excessive `SELECT *` | 5 |
| Unbounded `LIMIT` without pagination | 4 |

## Results

The architecture is not tied to a specific model (providers are plugged in via OpenRouter). Accuracy
was measured as Execution Accuracy on a hand-labeled test set:

| Version | Model | Execution Accuracy |
|---|---|---:|
| baseline | `gpt-oss-20b:free` | 43% (3/7) |
| + TF-IDF | `gpt-oss-20b:free` | 71% (5/7) |
| + semantics and few-shot | `gpt-oss-20b:free` | 71% (5/7) |
| Qwen | `qwen3-coder-30b` | 71% (5/7) |
| **final version** | **`deepseek-chat-v3.1`** | **86% (6/7)** |

The table selector made the biggest difference. Version after version (equal weights, then weights
with TF-IDF, then semantics on top) it learned to find a table by a synonym - pulling `sys_employee`
from the word "worker", for instance - and that lifted generation accuracy directly.

## Stack

Python 3.10+, FastAPI, Pydantic and pydantic-settings, SQLAlchemy 2, Alembic, PostgreSQL 16,
psycopg3, SQLGlot, sentence-transformers, OpenAI SDK (via OpenRouter), Jinja2, Docker and Docker
Compose, pytest, Ruff, structlog, Jupyter.

## Repository structure

```
.
├── app/                  FastAPI application
│   ├── api/              REST API (v1) and web UI
│   ├── core/             configuration and logging
│   ├── db/               models and repositories (audit_log)
│   ├── schemas/          Pydantic schemas
│   ├── services/         generator, judge, repair, orchestration
│   │   └── _shared/      LLM client, schema cache, hybrid table selector
│   ├── templates/        HTML templates (Jinja2)
│   └── tests/            unit and integration tests (pytest)
├── docker/               Dockerfile and PostgreSQL init
├── migrations/           Alembic migrations (audit_log)
├── notebooks/            generation and audit experiments
├── scripts/              DB seeding and metrics export
├── sql/                  fixtures and init scripts
├── docs/                 API.md and SQL-injection technical docs
├── data_model.sql        GreenData schema (47 tables)
├── docker-compose.yml    local environment
├── presentation.pdf      final defense presentation
├── CASE.md               problem statement
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/SergeiVolkhin/greendata_sql_audit.git
cd greendata_sql_audit

cp .env.example .env        # on Windows: copy .env.example .env

docker compose build
docker compose up -d
docker compose run --rm api alembic upgrade head
```

Once it is up:

- SQL generation web UI: http://127.0.0.1:8000/
- audit log: http://127.0.0.1:8000/audit_log
- API docs: http://127.0.0.1:8000/docs

The default provider is `stub` - deterministic stubs, no keys needed. For real generation set a
provider and `LLM_API_KEY` in `.env`. The GreenData schema (`data_model.sql`) is applied
automatically the first time the PostgreSQL volume is created.

Tests:

```bash
APP_ENV=dev LLM_PROVIDER=stub PYTHONPATH=. pytest app/tests/ -v
```

## Presentation

The final defense presentation is right here: [presentation.pdf](presentation.pdf).

## Team

Project practicum, team 15:

- Egor Vasiliev - captain, shared modules, generator
- Liliya Tereshchenkova - infrastructure, interface
- Alexander Reshetnyak - auditor (judge)
- Sergei Volkhin - API, documentation

## Source

Built by team 15 for the GreenData practicum case. The team's original repository is
[Lilya-te/DS-workshop2.0](https://github.com/Lilya-te/DS-workshop2.0), branch
`docs/sql-injection-postgres`. The case is approved for portfolio use.
