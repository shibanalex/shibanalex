# Aleksei Shuban

I build Python backends and data pipelines in Moscow. I also write chamber music, which led me to build tools for working with scores and MIDI on Linux.

### Selected Work

- **[Ubermensch](https://github.com/shibanalex/Ubermensch)** — A local Linux assistant that indexes notes and messages with SQLite FTS5 and connects to Obsidian and MCP tools.
- **[deribit-price-tracker](https://github.com/shibanalex/deribit-price-tracker)** — Async `aiohttp` Deribit index price collector (`btc_usd`, `eth_usd`) + `FastAPI`, `PostgreSQL` (`SQLAlchemy 2.0`, `Alembic`), `Celery` + `Redis`, Docker Compose, 14 `pytest` tests, zero global state.
- **[wb-analytics-automation](https://github.com/shibanalex/wb-analytics-automation)** — Marketplace ETL pipeline (`orders` / `sales` / `stocks`): anomaly detection & cleaning, SQLite SQL reporting, idempotent CSV / Google Sheets export, Telegram stock-risk alerts, Docker + `systemd` timer.
- **[Proofline Python SDK, PR #135](https://github.com/prooflinedev/sdk-python/pull/135)** — Proposed `upload_coverage_files` for sync and async clients, with tests for file validation and the request size limit.
- **[Allegro_Composers](https://github.com/shibanalex/Allegro_Composers)** — Symbolic music workflows (MusicXML parsing, bowed-string playability solving, MIDI CC1/CC11 expressive humanization).

### Stack

- **Backend & Async:** Python 3.11–3.13, `asyncio`, `aiohttp`, `FastAPI`, `Pydantic v2`, `SQLAlchemy 2.0`, `Alembic`, `Celery`, `pytest`
- **Data & Automation:** `PostgreSQL`, `SQLite (WAL / FTS5)`, `Redis`, `Playwright`, `curl_cffi`, ETL pipelines, Telegram Bots, Google Sheets API
- **Systems & AI:** Linux (Arch, `systemd`, `bubblewrap`), Docker, Git, MCP, Claude / Gemini / OpenAI APIs, RAG

### Contact

- Email: `schuban.work@gmail.com`
- Telegram: [@SchubanWork](https://t.me/SchubanWork)
- Schedule: [cal.com/alex-schubann](https://cal.com/alex-schubann)
