<sub>[🏠 Roadmap](README.md) · [🧭 Pick your path](README.md#-pick-your-path) · [🗺️ Phases](phases/1-foundations.md) · [🏗️ Portfolio](portfolio/README.md) · [🎤 Interviews](interview.md) · [✅ Tracker](2027-tracker.md) · [📚 Resources](resources.md)</sub>

# FDE interview prep

FDE interview loops vary by company, but most combine four kinds of rounds. Prepare for all four.

## 1. Coding

Two flavours: classic DSA (roadmap.sh calls it "the first gate in FDE interviews") and practical coding: parse
messy data, call and wrap an API, fix a bug in unfamiliar code, write tests, and increasingly coding **with** an
AI agent while explaining your choices. Practise in Python with a timer, talking through your decisions out loud.

## 2. AI system design

"Design an assistant for X" or "design an agent that does Y". Example from the FDE Cookbook: *design an AI
assistant for 8,000 field technicians who repair commercial HVAC units*. A structure that works:

1. **Clarify** users, data, scale, latency, cost and risk.
2. **Define success** as a measurable metric.
3. **Sketch** the data flow: ingestion, retrieval / tools, model, guardrails, human approval, logging.
4. **Evals** before launch and after every change.
5. **Security and privacy**: permissions, prompt injection, PII.
6. **Cost and latency** estimates, and what you would cut first.
7. **Rollout**: pilot, measure, scale.

Practise on the 30 design problems in the [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook).

Also try Pier Paolo Ippolito's **C.A.S.E.** frame (Clarify, Architect, Solve, Evaluate) and its rule: "When given
a case study, do not start coding."

## 3. Discovery case

The interviewer plays a customer with a vague ask ("we want AI for our claims team"). You are scored on the
questions you ask, not on naming frameworks.

Practice format (30 minutes with a friend):

1. 10 min: ask about the workflow, the pain (with numbers), the data, the access rules, and who decides.
2. 5 min: restate the problem and a single success metric; get agreement.
3. 10 min: propose the smallest pilot that proves value, with its risks.
4. 5 min: what you need from the customer next week.

See the discovery checklist and case studies in
[Awesome-FDE-Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap) (interview "blackbook" section).

## 4. Behavioural

Prepare five stories using your portfolio and past work:

- a time you found the real problem behind the request
- a time something broke in front of a customer or user
- a time you said no, or changed scope, and why
- a time you explained something technical to a non-technical person
- a time you learned a new technology fast to deliver

## Questions to ask them

- What does a first 90 days look like for a new FDE here?
- How much time is on-site or travelling?
- How does field feedback reach the product team?
- How are FDEs measured: deployments, customer outcomes, revenue?
