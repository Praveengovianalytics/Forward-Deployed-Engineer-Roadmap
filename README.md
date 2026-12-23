# Forward Deployed Engineer Roadmap 2027

![Forward Deployed Engineer Roadmap 2027, with Praveen, AI Sparks](assets/fde-roadmap-2027-poster.jpg)

**Start 2027 with a new portfolio and grow with AI.**

A beginner-friendly, month-by-month plan to become a **Forward Deployed Engineer (FDE)** in 2027, written for
**freshers** (new graduates) and **career switchers** (analysts, backend developers, consultants, support and
solutions engineers). It ends where hiring managers look first: a portfolio of **three live, deployed AI systems**
with evals and a business case.

> Companion repo to the AI Sparks video **"How to Become a Forward Deployed Engineer in 2027"** on
> [YouTube @PraveenGovindaraj-ai-sparks](https://www.youtube.com/@PraveenGovindaraj-ai-sparks).
> Built by Praveen Govindaraj. Licence: Apache-2.0.

---

## What is a Forward Deployed Engineer?

An FDE is a software engineer who works **directly with a customer** to take a product (today, usually an AI
product) from a demo to a working system **inside the customer's real data, systems and workflows**, and then
brings what they learned back to the product team.

Palantir says it pioneered the role and describes FDEs embedding with customers "until the problem is theirs".
AI companies such as Anthropic now hire FDEs to get agents and LLM apps into production at
their customers. Read more in [the role and the market](role-and-market.md).

Three hats, one person:

| hat | what it means day to day |
| --- | --- |
| **Engineer** | writes production code: APIs, data pipelines, RAG, agents, integrations |
| **Problem finder** | sits with the customer, finds the real workflow bottleneck, turns a vague ask into a definition of done |
| **Trust builder** | proves it works with evals and numbers, keeps it secure, explains trade-offs to engineers and executives |

## Why FDE, why 2027: the facts

| fact | source |
| --- | --- |
| Postings for "forward-deployed" engineers rose **more than 1,000%** in January-August 2026 vs the same months of 2025 | Lightcast data, [Fortune, Sep 2026](https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/) |
| In India, FDE postings rose **nearly 19-fold** year on year in June 2026 | Indeed data, [People Matters, Oct 2026](https://www.peoplematters.in/news/workforce-planning/demand-for-forward-deployed-engineers-jumps-19-fold-in-india-report-52770) |
| Anthropic's FDE posting asks you to deliver "MCP servers, sub-agents, and agent skills" | [Anthropic careers, Dec 2026](https://job-boards.greenhouse.io/anthropic/jobs/5302966008) |
| Palantir hires **new grads** as Forward Deployed Software Engineers | [Palantir careers, Dec 2026](https://jobs.lever.co/palantir/e500bcf3-19d8-4d3c-b340-4d76e4a55b40) |
| But roadmap.sh warns "FDE is not a beginner role", and the AI labs ask for 4-5+ years | [roadmap.sh](https://roadmap.sh/forward-deployed-engineer), postings |

More, with caveats, in [the role and the market](role-and-market.md).

**The pitch in one line:** AI made demos easy and production hard. The engineer who can sit with a customer, find
the real problem, build the system inside their stack and prove it moved a number is the one companies cannot find
enough of. That skill set does not go out of date when the next model ships.

---

## The roadmap at a glance

```mermaid
flowchart LR
  P1["1. Software & data foundations<br/>Jan - Feb"] --> P2["2. Applied AI, RAG &<br/>context engineering<br/>Mar"]
  P2 --> P3["3. Agents, tools & MCP<br/>Apr - mid May"]
  P3 --> P4["4. Evals, security &<br/>cloud deployment<br/>mid May - Jun"]
  P4 --> P5["5. Portfolio & job hunt<br/>Jul - Aug"]
  D["Discovery & communication<br/>(every week, all year)"] -.-> P1 & P2 & P3 & P4 & P5
```

| # | phase | suggested pace | you are done when |
| --- | --- | --- | --- |
| 1 | [Software & data foundations](phases/1-foundations.md) | 6-8 weeks | you ship a FastAPI service over PostgreSQL with auth, tests and a Git history you are proud of |
| 2 | [Applied AI, RAG & context engineering](phases/2-applied-ai-rag.md) | 4-5 weeks | your RAG app answers from real documents, cites them, and respects who may see what |
| 3 | [Agents, tools & MCP](phases/3-agents-mcp.md) | 4-6 weeks | an agent completes a multi-step task through your own MCP server, with a human approval step |
| 4 | [Evals, security & cloud deployment](phases/4-evals-security-deploy.md) | 4-5 weeks | you can show a before/after eval score and the app runs in the cloud in a container |
| 5 | [Discovery, portfolio & interviews](phases/5-discovery-portfolio.md) | ongoing, focus Jul-Aug | three [portfolio projects](portfolio/README.md) are live and you have run 5 mock discovery calls |

The week counts are **a suggested pace** for about 10-12 hours a week if you can already code. Be honest about
your start: community roadmaps estimate **12-24 months** with no prior software experience and 60-120 days for
experienced engineers or solutions architects. The "done when" test is what matters, not the calendar.

> **Reality check:** roadmap.sh says "FDE is not a beginner role", and Anthropic and OpenAI postings ask for 4-5+
> years. Freshers get in through new-grad programmes (Palantir hires FDSE New Grads) or adjacent roles first.
> This roadmap gets you job-ready for those doors and builds the proof that opens the bigger ones. Track yourself with the [2027 tracker](2027-tracker.md).

---

## Pick your starting track

| you are... | start here | your edge |
| --- | --- | --- |
| a **fresher** / student | [tracks/freshers.md](tracks/freshers.md) | time and nothing to unlearn: do every phase, build in public |
| a **software engineer** | [switchers: software engineer](tracks/switchers.md#software-engineer) | production code; go deep on evals and discovery |
| an **AI / ML engineer** | [switchers: AI or ML engineer](tracks/switchers.md#ai-or-ml-engineer) | you build the AI; learn to make it work at the customer |
| a **data scientist** | [switchers: data scientist](tracks/switchers.md#data-scientist) | measurement; invest in software engineering |
| a **data analyst**, **consultant** or **support / solutions engineer** | [switchers](tracks/switchers.md) | business sense or customer skills; build hard |


---

## The 2027 portfolio (the part that gets interviews)

Three end-to-end systems, each **live**, each with an architecture diagram, an eval report and a one-page
business case. Full specs in [portfolio/](portfolio/README.md).

1. **Permission-aware enterprise knowledge assistant**: RAG over documents where each user only sees what they are allowed to see.
2. **Workflow agent over MCP**: an agent that reads and writes a business tool (CRM, tickets, database) through your own MCP server, with human approval for risky actions.
3. **Incident-investigation agent with evals**: an agent that triages an alert, pulls logs and metrics, proposes a cause, and is measured against a golden dataset.

---

## Repo map

```
README.md                  you are here
role-and-market.md         what FDEs do, who hires them, demand data with sources and dates
employers.md               what to emphasise for AI labs, cloud & data platforms, operational software
phases/                    the five phases: skills, checklist, free resources, mini-project, done-when
portfolio/                 the three capstone projects + case-study template
tracks/                    freshers.md, switchers.md
interview.md               discovery practice, case questions, system design, behavioural
resources.md               the best free courses and the community roadmaps this builds on (credited)
2027-tracker.md            a checkbox plan for the year: copy it into an issue or your notes
CONTRIBUTING.md            how to suggest a resource or fix
```

---

## How to use this repo

1. **Star and fork it**, then open an issue in your fork called "My 2027 FDE plan" and paste in the [tracker](2027-tracker.md).
2. Work **one phase at a time**. Every phase ends with a mini-project you can show; three of them grow into your portfolio.
3. **Build in public**: one LinkedIn / X post per finished mini-project. FDE work is customer-facing; writing about what you built is practice for the job.
4. Practise **discovery every week** (phase 5), even in January. It is the skill most roadmaps skip and the one interviews test hardest.

## Built on the shoulders of

This roadmap is an original synthesis. It was cross-checked against [roadmap.sh's FDE roadmap](https://roadmap.sh/forward-deployed-engineer),
real FDE job postings, and the community roadmaps credited in [resources.md](resources.md), especially
[Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap),
[pierpaolo28/Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap),
[Priyanka Vergadia's FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook) and
[global-fde/awesome-fde-resources](https://github.com/global-fde/awesome-fde-resources). Go star them too.

If this helps you, star the repo and tell me what you built: the best 2027 portfolios may feature in a future AI Sparks video.
