<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 3: Agents, tools & MCP

**Suggested pace:** 4-6 weeks (April - mid May 2027) · **Goal:** automate multi-step business workflows, not just
answer questions. This is where most FDE work in AI companies is heading.

## Skills

| area | learn | why an FDE needs it |
| --- | --- | --- |
| Agent loop | plan, act (call a tool), observe, repeat; stopping conditions | the basic shape of every agent |
| State & memory | conversation state, task state, durable workflows that survive a crash | real workflows take minutes or days |
| Routing | sending a request to the right tool, model or sub-agent | keeps cost and errors down |
| Human-in-the-loop | approval steps, undo, audit logs for risky actions (payments, emails, deletes) | enterprises will not let an agent act unsupervised at first |
| **Model Context Protocol (MCP)** | MCP servers and clients, tools / resources / prompts, auth for MCP servers | open-sourced by Anthropic in November 2024, "like a USB-C port for AI applications"; Anthropic's FDE posting asks for MCP servers by name |
| Coding agents | using AI coding agents to build faster, and reviewing what they write | FDEs ship prototypes in days |

## Checklist

- [ ] Build a single agent with 3 tools and a clear stopping rule, without a framework first
- [ ] Rebuild it with one agent framework and compare
- [ ] Write your own MCP server that exposes a real system (your phase 1 database, a ticket tracker, a CRM sandbox)
- [ ] Connect it to an MCP client (e.g. Claude Desktop / Claude Code or another MCP-capable app)
- [ ] Add an approval step before any write action, with an audit log
- [ ] Make one workflow durable: kill the process mid-task and resume it

## Free resources

- [Model Context Protocol: introduction and spec](https://modelcontextprotocol.io/) (official)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Claude Academy](https://academy.claude.com/) developer courses (Claude Code, the API, agents)
- [Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap), steps 6-7 (agents and tool integration; building fast with coding agents)
- [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook), Part 2 "Agents" (tool gateways, durable workflows, approvals and undo)

## Mini-project: "Ticket triage agent"

An agent that reads new support tickets through your MCP server, looks up the customer in your phase 1 database,
drafts a reply and a priority, and **asks a human to approve** before it writes anything back. This grows into
[portfolio project 2](../portfolio/README.md#2-workflow-agent-over-mcp).

**Done when** it handles 10 sample tickets end to end, every write is approved and logged, and a crash mid-task
does not lose work.

Previous: [Phase 2](2-applied-ai-rag.md) · Next: [Phase 4: Evals, security & cloud deployment](4-evals-security-deploy.md)
