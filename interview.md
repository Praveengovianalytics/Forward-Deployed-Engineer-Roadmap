<sub>[🏠 Roadmap](README.md) · [🧭 Pick your path](README.md#-pick-your-path) · [🗺️ Phases](phases/1-foundations.md) · [🏗️ Portfolio](portfolio/README.md) · **🎤 Interviews** · [✅ Tracker](2027-tracker.md) · [📚 Resources](resources.md)</sub>

# 🎤 FDE interview prep

> FDE interview loops vary by company, but most combine **four kinds of rounds**. Prepare for all four.
> Loops change often; check each company's own careers pages and recent candidate reports.

| round | what they test | jump to |
| --- | --- | --- |
| 1 · Coding | DSA and practical coding, often with an AI agent | [Coding](#1-coding) |
| 2 · AI system design | design an assistant or agent end to end | [System design](#2-ai-system-design) |
| 3 · Discovery case | a vague customer ask; your questions matter | [Discovery case](#3-discovery-case) |
| 4 · Behavioural | customer stories, ownership, communication | [Behavioural](#4-behavioural) |

---

## 1. Coding

Two flavours:

- **Classic DSA.** roadmap.sh calls it "the first gate in FDE interviews". Practise 2-3 problems a week all year: [NeetCode roadmap](https://neetcode.io/roadmap) · [LeetCode](https://leetcode.com/).
- **Practical coding.** Parse messy data, wrap an API, fix a bug in unfamiliar code, write tests, and increasingly code **with** an AI agent while explaining your choices. Amit Shekhar's roadmap notes FDE interviews test coding with AI agents ([step 14](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap)).

**Practice:** take a messy CSV or a public API, set a 45-minute timer, build a small cleaned endpoint with tests, and
talk out loud the whole time.

## 2. AI system design

"Design an assistant for X" or "design an agent that does Y". Example from the FDE Cookbook: *design an AI assistant
for 8,000 field technicians who repair commercial HVAC units.*

A structure that works:

| step | say |
| :---: | --- |
| 1 | **Clarify** users, data, scale, latency, cost and risk |
| 2 | **Define success** as a measurable metric |
| 3 | **Sketch** the flow: ingestion, retrieval / tools, model, guardrails, human approval, logging |
| 4 | **Evals** before launch and after every change |
| 5 | **Security & privacy**: permissions, prompt injection, PII |
| 6 | **Cost & latency** estimates, and what you would cut first |
| 7 | **Rollout**: pilot, measure, scale |

Also try Pier Paolo Ippolito's **C.A.S.E.** frame (Clarify, Architect, Solve, Evaluate) and its rule: *"When given a
case study, do not start coding."*

**Practice material:** the 30 design problems in the [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook)
(each with a write-up and a runnable app) · [System Design Primer](https://github.com/donnemartin/system-design-primer)
· the interview "blackbook" in [Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap).

## 3. Discovery case

The interviewer plays a customer with a vague ask ("we want AI for our claims team"). You are scored on the
questions you ask, not on naming frameworks.

**30-minute practice format** (with a friend playing the customer):

| minutes | do |
| :---: | --- |
| 10 | ask about the workflow, the pain (with numbers), the data, the access rules, who decides |
| 5 | restate the problem and one success metric; get agreement |
| 10 | propose the smallest pilot that proves value, with its risks |
| 5 | say what you need from the customer next week |

Good questions to steal: *What is the system of record? What does doing nothing cost? What does "Day 2" look like?*
More in [Phase 5: discovery](phases/5-discovery-portfolio.md#1--discovery-practise-every-week).

## 4. Behavioural

Prepare five stories from your portfolio and past work (situation, what you did, measured result):

- [ ] a time you found the real problem behind the request
- [ ] a time something broke in front of a customer or user
- [ ] a time you said no or changed scope, and why
- [ ] a time you explained something technical to a non-technical person
- [ ] a time you learned a new technology fast to deliver

## Questions to ask them

- What does a new FDE's first 90 days look like?
- How much time is on-site or travelling? (postings range from about 25% to 50%)
- How does field feedback reach the product team?
- How are FDEs measured: deployments, customer outcomes, revenue?

KDnuggets suggests one test for any FDE role: does what you learn at the customer actually reach the product
roadmap? ([article](https://kdnuggets.com/forward-deployed-engineer-ais-hottest-new-career-or-consulting-with-a-better-title))

<div align="center">

[🏠 Roadmap](README.md) · [🏗️ Portfolio](portfolio/README.md) · **[🏢 Tailor to the employer →](employers.md)**

</div>
