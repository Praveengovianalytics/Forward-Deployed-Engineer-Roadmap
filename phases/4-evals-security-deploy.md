<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · **4** · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 4 · Evals, security & cloud deployment

> | ⏱️ pace | 🎯 outcome | 📦 you ship | ➡️ next |
> | --- | --- | --- | --- |
> | 4-5 weeks · mid May-Jun 2027 | prove it works, keep it safe, run it where the customer runs | a published eval report + a deployed agent | [Phase 5](5-discovery-portfolio.md) |

## Why it matters

"It seems better" does not survive a customer review; a number does. Enterprises adopt AI systems they can
measure, secure and audit. Agents that can act can also be tricked into acting, and a pilot dies when the bill
surprises the customer.

## 🧩 What to learn, with the best free links

| # | skill | learn | best free links |
| :---: | --- | --- | --- |
| 1 | **Evals** | golden datasets, task success, groundedness, regression runs before every change | [Anthropic: define success & build evals](https://docs.claude.com/en/docs/test-and-evaluate/define-success) · [Hamel Husain: LLM evals FAQ](https://hamel.dev/blog/posts/evals-faq/) · [promptfoo](https://www.promptfoo.dev/docs/intro/) |
| 2 | **LLM-as-a-judge** | judge prompts, checking the judge against your own labels | [Hamel Husain: evals FAQ](https://hamel.dev/blog/posts/evals-faq/) · FDE Cookbook recipe 19, an eval system ([cookbook](https://github.com/priyankavergadia/fde-cookbook)) |
| 3 | **Observability** | traces of every model and tool call, latency and cost per request | [OpenTelemetry docs](https://opentelemetry.io/docs/) · [Langfuse docs](https://langfuse.com/docs) |
| 4 | **AI security** | prompt injection, data exfiltration through tools, least privilege | [OWASP Top 10 for LLM apps](https://genai.owasp.org/llm-top-10/) · FDE Cookbook recipe 21, an email assistant attackers can email |
| 5 | **Privacy & governance** | PII detection and redaction, RBAC, retention, audit trails | [Microsoft Presidio](https://microsoft.github.io/presidio/) · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) |
| 6 | **Containers & CI/CD** | Docker, image hygiene, automated tests and deploys | [Docker: get started](https://docs.docker.com/get-started/) · [GitHub Actions docs](https://docs.github.com/en/actions) · [Trivy (image scanning)](https://github.com/aquasecurity/trivy) |
| 7 | **One cloud** | compute, managed Postgres, secrets, networking basics | [AWS Skill Builder](https://skillbuilder.aws/) · [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) · [Microsoft Learn](https://learn.microsoft.com/training/) |
| 8 | **Cost in production** | caching, batching, model routing, budgets and alerts | FDE Cookbook Part 3, serving, latency and cost ([cookbook](https://github.com/priyankavergadia/fde-cookbook)) |

**Going deeper:** [Amit Shekhar's roadmap, steps 8-12](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap)
and the evaluation, enterprise RAG and air-gapped deployment sections of
[Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap).

## ✅ Checklist

- [ ] A golden dataset of 50 tasks with expected outcomes for your Phase 2 or 3 project
- [ ] An automated eval run that prints a score; run it before and after a change
- [ ] An LLM-as-a-judge check compared with your own labels on 20 cases
- [ ] A traced agent run; find the slowest and the most expensive step
- [ ] Prompt-inject your own agent, fix it, add the attack to your evals
- [ ] PII redacted from logs
- [ ] Containerised, scanned and deployed to one cloud through CI/CD, secrets outside the repo

## 📦 Mini-project: Eval report

| | |
| --- | --- |
| **Build** | Evals for your Phase 3 agent; change one thing (prompt, model or retrieval); measure again |
| **Show** | a one-page before / after report with the numbers, cost per task, one security finding and its fix |
| **Grows into** | the eval layer of all three [portfolio projects](../portfolio/README.md), especially project 3 |

**Done when** the report shows a measured change, the app is live behind auth, and no secret is in your repo.

## 🧪 Self-test

A customer asks: "How do you know it's good, how do you know it's safe, and what will it cost at 10x volume?"
If you can answer all three with your own numbers, go to Phase 5.

## ⚠️ Common mistakes

- Only testing the happy path. Put your worst failures into the golden set.
- Trusting an LLM judge you never checked against human labels.
- Deploying from your laptop. Use CI/CD from the start; customers will ask how changes ship.

<div align="center">

[← Phase 3](3-agents-mcp.md) · [🏠 Roadmap](../README.md) · **[Phase 5: Discovery & portfolio →](5-discovery-portfolio.md)**

</div>
