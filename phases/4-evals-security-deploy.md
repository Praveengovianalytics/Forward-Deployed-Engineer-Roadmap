<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 4: Evals, security & cloud deployment

**Suggested pace:** 4-5 weeks (mid May - June 2027) · **Goal:** prove it works, keep it safe, run it where the
customer runs things. Enterprises adopt AI systems they can trust and audit, not the cleverest demo.

## Skills

| area | learn | why an FDE needs it |
| --- | --- | --- |
| Evals | golden datasets, task success rate, groundedness / hallucination checks, **LLM-as-a-judge** with human spot checks, regression runs before every prompt or model change | "it seems better" does not survive a customer review; a number does |
| Observability | tracing every model and tool call, latency and cost per request, logging failures | you will debug agents you did not watch run |
| AI security | prompt injection, data exfiltration through tools, least-privilege tool access, the OWASP Top 10 for LLM apps | agents that can act can be tricked into acting |
| Privacy & governance | PII detection and redaction, **role-based access control (RBAC)**, data retention, audit trails | regulated customers ask these first |
| Deployment | **Docker**, one cloud (AWS, GCP or Azure), managed databases, secrets, CI/CD | your prototype must run in their environment, not your laptop |
| Cost in production | caching, batching, model routing, budgets and alerts | pilots die when the bill surprises the customer |

## Checklist

- [ ] Write a golden dataset of 50 questions / tasks with expected outcomes for your phase 2 or 3 project
- [ ] Automate an eval run and print a score; run it before and after a change
- [ ] Add an LLM-as-a-judge check and compare it to your own labels on 20 cases
- [ ] Trace a full agent run and find the slowest step
- [ ] Try to prompt-inject your own agent; fix what you find and add the attack to your evals
- [ ] Redact PII from logs
- [ ] Containerise the app and deploy it to one cloud with CI/CD

## Free resources

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [Anthropic docs: define success criteria and build evaluations](https://docs.claude.com/en/docs/test-and-evaluate/define-success)
- [Docker: get started](https://docs.docker.com/get-started/) (official)
- Free tiers and learning paths: [AWS Skill Builder](https://skillbuilder.aws/), [Google Cloud Skills Boost](https://www.cloudskillsboost.google/), [Microsoft Learn](https://learn.microsoft.com/training/)
- [Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap), steps 8-12 (evaluation and observability, safety and security, latency and cost, fine-tuning, system design)
- [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook), Part 3 "Serving, latency and cost" and Part 4 "Evals, safety and governance"
- [Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap): LLM evaluation, enterprise RAG blueprint and air-gapped deployment sections

## Mini-project: "Eval report"

Take your phase 3 agent, build its golden dataset, run evals, change one thing (prompt, model, retrieval), and
publish a one-page before/after report with the numbers. Deploy the agent in a container on one cloud.

**Done when** the report shows a measured change, the app is live behind auth, and secrets are not in your repo.

Previous: [Phase 3](3-agents-mcp.md) · Next: [Phase 5: Discovery, portfolio & interviews](5-discovery-portfolio.md)
