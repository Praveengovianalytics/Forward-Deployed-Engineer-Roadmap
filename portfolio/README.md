<sub>[🏠 Roadmap](../README.md) · [🗺️ Phases](../phases/1-foundations.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [🎤 Interviews](../interview.md) · [✅ Tracker](../2027-tracker.md)</sub>

# 🏗️ The 2027 FDE portfolio: three projects

> | # | project | proves you can | built from |
> | :---: | --- | --- | --- |
> | 1 | [Permission-aware knowledge assistant](#1-permission-aware-enterprise-knowledge-assistant) | work with messy enterprise data and access rules | [Phase 1](../phases/1-foundations.md) + [Phase 2](../phases/2-applied-ai-rag.md) |
> | 2 | [Workflow agent over MCP](#2-workflow-agent-over-mcp) | connect AI to real tools safely | [Phase 3](../phases/3-agents-mcp.md) |
> | 3 | [Incident-investigation agent with evals](#3-incident-investigation-agent-with-evals) | prove it works with numbers | [Phase 4](../phases/4-evals-security-deploy.md) |

**Start 2027 with a new portfolio.** Each project mirrors something FDEs are hired to do: get an AI system
working on messy customer data, connect it to real tools safely, and prove it works with numbers.

Rules for all three:

- **Live** (a URL or a recorded demo), behind a simple login.
- **Realistic data**: public datasets or synthetic data that looks like a business's, never anyone's private data.
- **Four artefacts**: README, architecture diagram, eval report, one-page business case ([template](#business-case-template)).
- **Honest numbers**: report what you measured, including what failed.

---

## 1. Permission-aware enterprise knowledge assistant

*Grows from phases 1 and 2.*

**The customer story:** "Our staff waste hours searching policies and past tickets, and some documents are
restricted."

- Ingest 200+ documents from two sources (e.g. a document folder and a ticket export), keep them fresh.
- Hybrid search + reranking, answers with citations.
- Users and roles: a document is only retrievable by users allowed to see it (test this explicitly).
- Evals: answer accuracy and citation correctness on a golden set; a "leak test" proving restricted content never appears for the wrong user.

**Show in the README:** a side-by-side of the same question asked by two users with different access.

**Stack ideas:** FastAPI · PostgreSQL + [pgvector](https://github.com/pgvector/pgvector) · any LLM API · a small React UI. **Inspiration:** FDE Cookbook recipe 02, "Search and Q&A over 10 million bank documents".

## 2. Workflow agent over MCP

*Grows from phase 3.*

**The customer story:** "Our team triages hundreds of requests a day by hand and copies data between tools."

- Your own **MCP server** in front of a real system (your database, a CRM sandbox, a ticket tracker).
- An agent that reads a request, looks up context, drafts the action, and **waits for human approval** before writing.
- Audit log of every tool call; undo for the last action.
- Evals: task completion rate and correct-action rate on 50 sample requests; time saved per request (measured on your samples).

**Show in the README:** a recorded run from request to approved action, plus the audit log.

**Stack ideas:** [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) · an agent framework or plain loop · [Temporal](https://docs.temporal.io/) for durability. **Inspiration:** FDE Cookbook recipes 08 (tool gateway) and 12 (approvals and undo).

## 3. Incident-investigation agent with evals

*Grows from phase 4.*

**The customer story:** "When an alert fires at 2 a.m., the on-call engineer spends an hour gathering logs before
they can even start."

- Ingest sample logs, metrics and a runbook (generate realistic synthetic incidents).
- An agent that triages an alert, pulls the relevant logs and metrics, proposes the likely cause and the runbook step, and cites its evidence.
- A golden set of 30 incidents with known causes; measure root-cause accuracy and time to first useful answer.
- Prompt-injection tests (a malicious log line) added to the eval suite; cost per investigation.

**Show in the README:** the eval table before and after one improvement.

**Stack ideas:** [OpenTelemetry](https://opentelemetry.io/docs/) or [Langfuse](https://langfuse.com/docs) tracing · [promptfoo](https://www.promptfoo.dev/docs/intro/) or your own eval runner. **Inspiration:** FDE Cookbook recipes 19 (eval system) and 20 (prove the assistant got worse).

---

## Or: one repo, five boxes

The [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook)'s 90-day plan suggests a single portfolio repo
that ticks five boxes: an agent with two or more tool calls, retrieval with its failure modes written down, an
MCP server, an eval suite, and a README that makes the business case. The three projects above cover all five;
if you only have time for one, build that repo.

## Want more project ideas?

The [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook) frames 30 real-world design problems as
interview questions with runnable apps (for example permission-aware search over bank documents, a tool gateway
for internal services, approvals and undo for a refund agent, an eval system for a team that ships prompts daily).
Pick one, build your own version, and credit it.

---

## Business case template

Copy this into each project as `BUSINESS_CASE.md`:

```markdown
# <Project>: business case

**Customer & user:** who has the problem, in one sentence.
**Problem today:** the workflow, the pain, a number (hours, errors, cost).
**What I built:** one paragraph, one diagram link.
**Result (measured):** the eval numbers and how they were measured; time or cost saved on the sample.
**Cost to run:** per request and per month at the expected volume.
**Risks & limits:** what it does not do, security considerations, what a real rollout needs next.
**Next step:** what I would build in the next two weeks with this customer.
```

<div align="center">

[🏠 Roadmap](../README.md) · [🎤 Interviews](../interview.md) · **[✅ Tracker →](../2027-tracker.md)**

</div>
