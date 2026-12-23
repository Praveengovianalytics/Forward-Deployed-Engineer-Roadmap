<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · **3** · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 3 · Agents, tools & MCP

> | ⏱️ pace | 🎯 outcome | 📦 you ship | ➡️ next |
> | --- | --- | --- | --- |
> | 4-6 weeks · Apr-mid May 2027 | automate multi-step business workflows safely | a ticket-triage agent over your own MCP server | [Phase 4](4-evals-security-deploy.md) |

## Why it matters

FDE work is moving from "answer questions" to "do the work": read a ticket, look up the customer, draft the action,
update the system. Anthropic's FDE posting asks candidates to deliver "MCP servers, sub-agents, and agent skills".
The **Model Context Protocol (MCP)**, open-sourced by Anthropic in November 2024, is the open standard for
connecting AI apps to external systems; its site calls it "like a USB-C port for AI applications".

## 🧩 What to learn, with the best free links

| # | skill | learn | best free links |
| :---: | --- | --- | --- |
| 1 | **The agent loop** | plan, act, observe, repeat; stopping rules; when *not* to use an agent | [Anthropic: building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · [ReAct paper](https://arxiv.org/abs/2210.03629) |
| 2 | **MCP** | servers and clients; tools, resources, prompts; auth | [MCP docs & spec](https://modelcontextprotocol.io/) · [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) · [Claude Academy](https://academy.claude.com/) |
| 3 | **An agent framework** | try one after building without a framework | [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) · [LangGraph](https://langchain-ai.github.io/langgraph/) · [Google ADK](https://github.com/google/adk-python) |
| 4 | **State, memory, durability** | task state, memory, resuming after a crash | [Temporal docs](https://docs.temporal.io/) · [FDE Cookbook, Part 2: agents](https://github.com/priyankavergadia/fde-cookbook) |
| 5 | **Human-in-the-loop** | approval steps, undo, audit logs for risky actions | FDE Cookbook recipe 12, approvals and undo for a refund agent ([cookbook](https://github.com/priyankavergadia/fde-cookbook)) |
| 6 | **Coding agents** | building fast with AI coding agents, and reviewing their output | [Claude Code docs](https://docs.claude.com/en/docs/claude-code/overview) · [Amit Shekhar's roadmap, step 7](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap) |
| 7 | **A full course** | agents end to end, free | [Hugging Face agents course](https://huggingface.co/learn/agents-course) |

## ✅ Checklist

- [ ] An agent with 3 tools and a clear stopping rule, **without** a framework
- [ ] The same agent rebuilt with one framework; write down what got easier and harder
- [ ] Your own MCP server in front of a real system (your Phase 1 database, a ticket tracker, a CRM sandbox)
- [ ] Connected to an MCP client and used end to end
- [ ] An approval step before any write action, with an audit log
- [ ] A durable workflow: kill the process mid-task and resume it

## 📦 Mini-project: Ticket triage agent

| | |
| --- | --- |
| **Build** | An agent that reads new support tickets through your MCP server, looks up the customer, drafts a reply and a priority, and **asks a human to approve** before writing anything back |
| **Data** | synthetic tickets that look real, plus your Phase 1 database |
| **Show** | a recorded run from ticket to approved action, the audit log, the crash-and-resume demo |
| **Grows into** | [portfolio project 2](../portfolio/README.md#2-workflow-agent-over-mcp) |

**Done when** it handles 10 sample tickets end to end, every write is approved and logged, and a crash mid-task
loses no work.

## 🧪 Self-test

Can you draw your agent's loop on a whiteboard, name every tool it can call and what it is *not* allowed to do,
and explain what MCP gives you over custom tool code? If yes, go to Phase 4.

## ⚠️ Common mistakes

- Using an agent where a fixed workflow would do. Simpler is more reliable and cheaper.
- Giving the agent write access to everything. Least privilege, always.
- No logs: you cannot debug an agent run you cannot replay.

<div align="center">

[← Phase 2](2-applied-ai-rag.md) · [🏠 Roadmap](../README.md) · **[Phase 4: Evals, security & deployment →](4-evals-security-deploy.md)**

</div>
