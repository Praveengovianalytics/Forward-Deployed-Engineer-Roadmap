<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · **1** · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 1 · Software & data foundations

> | ⏱️ pace | 🎯 outcome | 📦 you ship | ➡️ next |
> | --- | --- | --- | --- |
> | 6-8 weeks · Jan-Feb 2027 | move data in and out of real systems, safely | a live "customer data hub" API | [Phase 2](2-applied-ai-rag.md) |

## Why this comes first

Enterprise customers rarely have clean data or clean APIs. Before any AI framework, an FDE must be able to read a
customer's database, call their APIs behind authentication, and ship a reliable service. roadmap.sh also calls DSA
"the first gate in FDE interviews", so it starts here and continues every week.

**Skip ahead?** If you can already build and deploy an authenticated API over PostgreSQL with tests, do the
[self-test](#-self-test) and move on.

## 🧩 What to learn, with the best free links

| # | skill | learn | best free links |
| :---: | --- | --- | --- |
| 1 | **Python** | functions, classes, typing, virtual envs, packaging, async basics | [Python tutorial](https://docs.python.org/3/tutorial/) · [CS50's Python](https://cs50.harvard.edu/python/) · [pytest: get started](https://docs.pytest.org/en/stable/getting-started.html) |
| 2 | **Git & the shell** | branches, pull requests, rebase, Linux, Bash, env vars | [Learn Git Branching](https://learngitbranching.js.org/) · [Pro Git book](https://git-scm.com/book/en/v2) · [The Missing Semester (MIT)](https://missing.csail.mit.edu/) |
| 3 | **SQL & PostgreSQL** | joins, window functions, indexes, transactions | [SQLBolt](https://sqlbolt.com/) · [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [Select Star SQL](https://selectstarsql.com/) |
| 4 | **APIs with FastAPI** | REST, JSON, validation, errors, pagination, rate limits | [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) · [Pydantic docs](https://docs.pydantic.dev/latest/) |
| 5 | **Auth** | API keys, OAuth 2.0 flows, SSO concepts, secrets | [OAuth 2.0 simplified](https://www.oauth.com/) · [OAuth 2.0 overview](https://oauth.net/2/) · [FastAPI security](https://fastapi.tiangolo.com/tutorial/security/) |
| 6 | **Data integration** | ETL / ELT, CSV / JSON / Parquet, webhooks, scheduled jobs | [DuckDB docs](https://duckdb.org/docs/) · [dbt Fundamentals (free)](https://courses.getdbt.com/courses/fundamentals) |
| 7 | **Light front end** | enough TypeScript and React for a clickable demo | [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html) · [react.dev: learn](https://react.dev/learn) |
| 8 | **DSA** (every week) | arrays, hash maps, trees, graphs, BFS / DFS, complexity | [NeetCode roadmap](https://neetcode.io/roadmap) · [LeetCode](https://leetcode.com/) |
| 9 | **System design basics** | client-server, queues, caching, idempotency, retries | [System Design Primer](https://github.com/donnemartin/system-design-primer) |
| 10 | **Legacy systems** | SOAP / XML, flat files, SFTP drops, reading old code | practise by wrapping one old CSV-export or SOAP service in a clean REST API |

**Community roadmap for this phase:** roadmap.sh's [FDE roadmap](https://roadmap.sh/forward-deployed-engineer),
stages "Computer Science Basics", "Full Stack Development" and "Data Engineering".

## ✅ Checklist

- [ ] A small Python package with type hints and `pytest` tests
- [ ] Every exercise in Git with branches and pull requests, even solo
- [ ] A PostgreSQL schema and 20 real queries against it (joins, window functions, an index you can justify)
- [ ] A FastAPI service with request / response models and OpenAPI docs
- [ ] One endpoint protected by OAuth 2.0 (GitHub or Google login)
- [ ] A scheduled job that loads data from a CSV and a public API; a webhook receiver
- [ ] 2-3 DSA problems a week, starting now
- [ ] A one-page design note: what happens when the upstream API is down?

## 📦 Mini-project: Customer data hub

| | |
| --- | --- |
| **Build** | A FastAPI service that pulls records from a public API on a schedule, stores them in PostgreSQL, exposes authenticated search endpoints, plus a small React page |
| **Data** | any public API (open government data, a public transport feed, GitHub issues) |
| **Show** | live URL or demo video, README with a diagram, the design note |
| **Grows into** | the data layer of [portfolio project 1](../portfolio/README.md#1-permission-aware-enterprise-knowledge-assistant) |

**Done when** a friend can log in and search the data, and you can explain what happens when the upstream API fails.

## 🧪 Self-test

Can you, without a tutorial: create a Postgres table and an index, write a FastAPI endpoint that queries it behind
OAuth, add a test, open a pull request, and deploy it? If yes, go to Phase 2.

## ⚠️ Common mistakes

- Watching tutorials for weeks without shipping anything. Build from week one.
- Skipping auth and tests because "it's just a demo". Customers' systems are never just a demo.
- Leaving DSA to the month before interviews.

<div align="center">

[🏠 Roadmap](../README.md) · **[Phase 2: Applied AI & RAG →](2-applied-ai-rag.md)**

</div>
