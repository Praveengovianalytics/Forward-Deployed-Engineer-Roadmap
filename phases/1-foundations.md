<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 1: Software & data foundations

**Suggested pace:** 6-8 weeks (January - February 2027) · **Why first:** enterprise customers rarely have clean
data or clean APIs. Before any AI framework, you need to move data in and out of real systems safely.

## Skills

| area | learn | why an FDE needs it |
| --- | --- | --- |
| Python | functions, classes, typing, virtual environments, packaging, async basics | the default language for AI integration work |
| APIs | REST, JSON, **FastAPI** with Pydantic validation, error handling, pagination, rate limits | you will wrap customer systems and serve your own |
| Front end (light) | TypeScript and React basics, enough to build a usable demo UI | customers judge a demo by what they can click |
| SQL & databases | joins, window functions, indexes, transactions, **PostgreSQL** | most customer data lives in relational databases |
| Data integration | ETL / ELT, CSV / JSON / Parquet, webhooks, scheduled jobs | getting the customer's data into shape is half the job |
| Auth | API keys, **OAuth 2.0** flows, SSO concepts, secrets handling | every enterprise system sits behind authentication |
| Git & the shell | branches, pull requests, rebase, Linux, Bash, environment variables | you will work in other teams' repos and servers |
| System design (basics) | client-server, queues, caching, idempotency, retries | integrations fail; design for it |
| **DSA** | arrays, hash maps, trees, graphs, BFS / DFS, complexity; 2-3 problems a week | roadmap.sh calls DSA "the first gate in FDE interviews" |
| Legacy systems | SOAP / XML, flat files, SFTP drops, reading old code | real customers run 20-year-old systems |

## Checklist

- [ ] Build and type-check a small Python package with tests (`pytest`)
- [ ] Ship a FastAPI service with request / response models and OpenAPI docs
- [ ] Model a small schema in PostgreSQL and write 20 real queries against it
- [ ] Load data from a CSV and a public API on a schedule (a tiny ETL job)
- [ ] Receive and verify a webhook
- [ ] Protect an endpoint with OAuth 2.0 (e.g. GitHub or Google login)
- [ ] Use Git branches and pull requests for everything, even solo work
- [ ] Explain your design on one page: what happens when the upstream API is down?
- [ ] Solve 2-3 DSA problems a week from now until you are hired (keep going through every phase)

## Free resources

- [The Python Tutorial](https://docs.python.org/3/tutorial/) (official)
- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) (official)
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) (official)
- [Pro Git book](https://git-scm.com/book/en/v2) (free)
- [NeetCode roadmap](https://neetcode.io/roadmap) for structured DSA practice
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) (shell, Git, tooling; MIT)
- [OAuth 2.0 simplified](https://www.oauth.com/) and the [OAuth 2.0 overview](https://oauth.net/2/)
- [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html) and [react.dev learn](https://react.dev/learn)

## Mini-project: "Customer data hub"

A FastAPI service that pulls records from a public API on a schedule, stores them in PostgreSQL, exposes
authenticated endpoints and a tiny React page to search them. Deploy it anywhere free. This becomes the data
layer of your [portfolio project 1](../portfolio/README.md#1-permission-aware-enterprise-knowledge-assistant).

**Done when** a friend can log in, search the data, and you can explain what happens when the upstream API fails.

Next: [Phase 2: Applied AI, RAG & context engineering](2-applied-ai-rag.md)
