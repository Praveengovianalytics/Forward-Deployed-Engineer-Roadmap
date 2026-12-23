<div align="center">

# Forward Deployed Engineer Roadmap 2027

**Start 2027 with a new portfolio and grow with AI.**

![Forward Deployed Engineer Roadmap 2027, with Praveen, AI Sparks](assets/fde-roadmap-2027-poster.jpg)

A free, beginner-friendly plan to become a **Forward Deployed Engineer (FDE)**, for **freshers** and **career switchers**.<br>
5 phases · 3 portfolio projects · a track for your background · a tracker for the whole year

[![Stars](https://img.shields.io/github/stars/Praveengovianalytics/Forward-Deployed-Engineer-Roadmap?style=flat&color=f5a524)](https://github.com/Praveengovianalytics/Forward-Deployed-Engineer-Roadmap/stargazers)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![YouTube](https://img.shields.io/badge/watch-AI%20Sparks-red?logo=youtube)](https://www.youtube.com/@PraveenGovindaraj-ai-sparks)

**[Start here](#-start-here-in-60-seconds)** ·
**[Pick your path](#-pick-your-path)** ·
**[The 5 phases](#-the-roadmap-5-phases)** ·
**[Portfolio](#-the-2027-portfolio)** ·
**[Why FDE](#-why-fde-the-facts)** ·
**[Interviews](interview.md)** ·
**[Tracker](2027-tracker.md)** ·
**[Resources](resources.md)**

</div>

---

## 🚀 Start here in 60 seconds

| step | do this | link |
| :---: | --- | --- |
| **1** | Read what an FDE actually does (2 minutes) | [What is an FDE?](#-what-is-a-forward-deployed-engineer) |
| **2** | Find your starting point: fresher or switcher | [Pick your path](#-pick-your-path) |
| **3** | Copy the year plan into a GitHub issue and tick as you go | [2027 tracker](2027-tracker.md) |
| **4** | Open Phase 1 and start this week | [Phase 1: Foundations](phases/1-foundations.md) |

> ⭐ **Star the repo** so you can find it again, and **fork it** to keep your own progress.

---

## 🧭 Pick your path

| I am... | my edge | my biggest gap | go to |
| --- | --- | --- | --- |
| 🎓 **a fresher / student** | time, nothing to unlearn | proof of real customer work | [Freshers track →](tracks/freshers.md) |
| 💻 **a software engineer** | production code, APIs, deployment | applied AI, evals, discovery | [Software engineer →](tracks/switchers.md#software-engineer) |
| 🤖 **an AI / ML engineer** | LLMs, RAG, agents | customer work, legacy systems | [AI / ML engineer →](tracks/switchers.md#ai-or-ml-engineer) |
| 📊 **a data scientist** | data, metrics, evals | software engineering, shipping | [Data scientist →](tracks/switchers.md#data-scientist) |
| 📈 **a data analyst** | SQL, business questions | Python engineering, AI | [Data analyst →](tracks/switchers.md#data-analyst) |
| 🤝 **a consultant / BA** | discovery, business cases | hands-on engineering | [Consultant →](tracks/switchers.md#consultant) |
| 🛠️ **a support / solutions engineer** | customers, debugging | deeper building | [Support / solutions →](tracks/switchers.md#support-or-solutions-engineer) |

Each track says which phases to speed through, where to go deep, and gives you a one-line pitch for interviews.

---

## 🗺️ The roadmap: 5 phases

```mermaid
flowchart LR
  P1["1 · Foundations<br/>Jan - Feb"] --> P2["2 · Applied AI & RAG<br/>Mar"]
  P2 --> P3["3 · Agents & MCP<br/>Apr - mid May"]
  P3 --> P4["4 · Evals, security, deploy<br/>mid May - Jun"]
  P4 --> P5["5 · Portfolio & interviews<br/>Jul - Aug"]
  D["Discovery practice: every week, all year"] -.-> P1 & P2 & P3 & P4 & P5
```

| phase | what you learn | mini-project | you are done when |
| --- | --- | --- | --- |
| **[1 · Foundations](phases/1-foundations.md)**<br><sub>6-8 weeks</sub> | Python, FastAPI, SQL / PostgreSQL, OAuth, Git, Linux, **DSA**, legacy integration | Customer data hub | a FastAPI service over PostgreSQL with auth and tests is live |
| **[2 · Applied AI & RAG](phases/2-applied-ai-rag.md)**<br><sub>4-5 weeks</sub> | LLM basics, structured outputs, tool calling, hybrid search, reranking, context engineering | Ask the handbook | answers cite real documents and respect who may see what |
| **[3 · Agents & MCP](phases/3-agents-mcp.md)**<br><sub>4-6 weeks</sub> | agent loop, memory, durable workflows, human approval, **MCP servers**, coding agents | Ticket triage agent | an agent finishes a multi-step task through your own MCP server |
| **[4 · Evals, security, deploy](phases/4-evals-security-deploy.md)**<br><sub>4-5 weeks</sub> | golden datasets, LLM-as-a-judge, tracing, prompt injection, PII, Docker, one cloud | Eval report | a measured before / after score, app live in the cloud |
| **[5 · Discovery & portfolio](phases/5-discovery-portfolio.md)**<br><sub>all year, focus Jul-Aug</sub> | discovery calls, scoping, business cases, interviews | the 3 portfolio projects | 3 projects live, 5 mock discovery calls done |

<details>
<summary><b>⏱️ How long will it really take?</b> (read this before you plan)</summary>
<br>

The week counts assume about **10-12 hours a week** and that you can already code. Be honest about your start:

- **No software experience:** one community roadmap ([thecoder8890](https://github.com/thecoder8890/forward-deployed-engineer-roadmap)) estimates **12-24 months**.
- **Experienced software engineer:** about **90-120 days** (FDE Cookbook).
- **Solutions architect or professional services:** about **60-90 days** (FDE Cookbook).

The "done when" test is what matters, not the calendar.

</details>

<details>
<summary><b>⚠️ Reality check for freshers</b></summary>
<br>

roadmap.sh says plainly: *"FDE is not a beginner role."* Anthropic and OpenAI postings ask for 4-5+ years and up to
25-50% travel. But doors exist: Palantir hires **new grads** as Forward Deployed Software Engineers, and many FDEs
start in solutions, support or implementation roles. This roadmap gets you ready for those doors and builds the
proof that opens the bigger ones. See the [freshers track](tracks/freshers.md).

</details>

---

## 🏗️ The 2027 portfolio

The part that gets interviews. Three systems, each **live**, each with an architecture diagram, an eval report
and a one-page business case.

| # | project | the customer story | grows from |
| :---: | --- | --- | --- |
| 1 | **[Permission-aware knowledge assistant](portfolio/README.md#1-permission-aware-enterprise-knowledge-assistant)** | "Staff waste hours searching, and some documents are restricted." | phases 1-2 |
| 2 | **[Workflow agent over MCP](portfolio/README.md#2-workflow-agent-over-mcp)** | "We triage hundreds of requests a day by hand." | phase 3 |
| 3 | **[Incident-investigation agent with evals](portfolio/README.md#3-incident-investigation-agent-with-evals)** | "At 2 a.m. on-call spends an hour gathering logs." | phase 4 |

Full specs and the business-case template: **[portfolio/ →](portfolio/README.md)**

---

## 👷 What is a Forward Deployed Engineer?

A software engineer who works **directly with a customer** to take a product, today usually an AI product, from a
demo to a working system **inside the customer's real data, systems and workflows**, and brings what they learned
back to the product team. Palantir says it pioneered the role and describes FDEs embedding with customers "until
the problem is theirs".

| 🛠️ Engineer | 🔎 Problem finder | 🤝 Trust builder |
| --- | --- | --- |
| writes production code: APIs, data pipelines, RAG, agents, integrations | sits with the customer, finds the real bottleneck, turns a vague ask into a definition of done | proves it works with evals and numbers, keeps it secure, explains trade-offs |

**The pitch in one line:** AI made demos easy and production hard. The engineer who can sit with a customer, find
the real problem, build inside their stack and prove it moved a number is the one companies cannot find enough of.

---

## 📊 Why FDE: the facts

| fact | source |
| --- | --- |
| Postings for "forward-deployed" engineers rose **more than 1,000%** in Jan-Aug 2026 vs the same months of 2025 | Lightcast data, [Fortune, Sep 2026](https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/) |
| In India, FDE postings rose **nearly 19-fold** year on year in June 2026 | Indeed data, [People Matters, Oct 2026](https://www.peoplematters.in/news/workforce-planning/demand-for-forward-deployed-engineers-jumps-19-fold-in-india-report-52770) |
| Anthropic's FDE posting asks you to deliver "MCP servers, sub-agents, and agent skills" | [Anthropic careers, Dec 2026](https://job-boards.greenhouse.io/anthropic/jobs/5302966008) |
| Palantir hires **new grads** as Forward Deployed Software Engineers | [Palantir careers, Dec 2026](https://jobs.lever.co/palantir/e500bcf3-19d8-4d3c-b340-4d76e4a55b40) |
| roadmap.sh warns "FDE is not a beginner role"; the AI labs ask for 4-5+ years | [roadmap.sh](https://roadmap.sh/forward-deployed-engineer), postings |

Salaries, posting requirements and the caveats behind these numbers: **[the role and the market →](role-and-market.md)**

---

## 📚 Everything in this repo

| page | what you get |
| --- | --- |
| 🧭 [tracks/freshers.md](tracks/freshers.md) · [tracks/switchers.md](tracks/switchers.md) | your starting point, what to skip, your pitch |
| 🗺️ [phases/](phases/1-foundations.md) | 5 phases: skills, checklist, free resources, mini-project, done-when |
| 🏗️ [portfolio/](portfolio/README.md) | 3 capstone projects + business-case template |
| 🎤 [interview.md](interview.md) | coding, AI system design, discovery case, behavioural |
| 🏢 [employers.md](employers.md) | what AI labs, cloud / data platforms and startups emphasise |
| 📊 [role-and-market.md](role-and-market.md) | the role's origin, posting requirements, demand data, salaries |
| 📚 [resources.md](resources.md) | free courses and the community roadmaps this builds on |
| ✅ [2027-tracker.md](2027-tracker.md) | the whole year as checkboxes |
| 🤝 [CONTRIBUTING.md](CONTRIBUTING.md) | suggest a resource, share your portfolio |

<details>
<summary><b>💡 How to get the most out of it</b></summary>
<br>

1. **Fork it** and open an issue in your fork called "My 2027 FDE plan" with the [tracker](2027-tracker.md) pasted in.
2. Work **one phase at a time**. Every phase ends with a mini-project; three of them grow into your portfolio.
3. **Build in public**: one LinkedIn / X post per finished mini-project. Writing about what you built is practice for a customer-facing job.
4. Practise **discovery every week**, even in January. It is the skill most roadmaps skip and the one interviews test hardest.

</details>

---

## 🙏 Built on the shoulders of

An original synthesis, cross-checked against [roadmap.sh](https://roadmap.sh/forward-deployed-engineer), real FDE
job postings, and these community roadmaps. Go star them too:
[Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap) ·
[Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) ·
[Priyanka Vergadia's FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook) ·
[awesome-fde-resources](https://github.com/global-fde/awesome-fde-resources)

<div align="center">

**Companion to the AI Sparks video "How to Become a Forward Deployed Engineer in 2027"**<br>
[YouTube @PraveenGovindaraj-ai-sparks](https://www.youtube.com/@PraveenGovindaraj-ai-sparks) · by Praveen Govindaraj · Apache-2.0

If this helps, ⭐ star the repo and tell me what you built: the best 2027 portfolios may feature in a future video.

</div>
