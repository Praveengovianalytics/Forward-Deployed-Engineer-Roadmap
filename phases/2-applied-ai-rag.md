<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · [2](2-applied-ai-rag.md) · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 2: Applied AI, RAG & context engineering

**Suggested pace:** 4-5 weeks (March 2027) · **Goal:** move past "a prompt in a text box" to systems that answer
reliably from a customer's own knowledge.

## Skills

| area | learn | why an FDE needs it |
| --- | --- | --- |
| LLM fundamentals | tokens, context windows, temperature, system prompts, model families and their trade-offs | customers ask "which model?" in the first meeting |
| Structured outputs | JSON schemas, validation, retries on bad output | downstream systems need data, not prose |
| Tool / function calling | defining tools, argument validation, error handling | the bridge from chat to action (phase 3) |
| Cost & latency | per-token pricing, caching, batching, streaming, picking a smaller model | every pilot has a budget and a patience limit |
| Production RAG | chunking, embeddings, vector databases, **hybrid search** (keyword + semantic), **reranking**, citations | most enterprise asks start as "answer questions over our documents" |
| Context engineering | assembling the right context from many sources at request time, freshness, **permission filtering** | a correct answer the user is not allowed to see is a security incident |
| Prompting | clear instructions, examples, decomposition, prompt versioning | cheap to change, easy to break: treat prompts as code |

## Checklist

- [ ] Call two different model providers' APIs and compare quality, latency and cost on the same 20 questions
- [ ] Return validated JSON (a schema) and handle a failed parse
- [ ] Build a RAG pipeline over 100+ real documents with citations
- [ ] Add hybrid search and a reranker; measure whether answers improve
- [ ] Add document-level permissions: two users, two different answers
- [ ] Write down your chunking choice and why
- [ ] Keep prompts in files under version control

## Free resources

- [Claude Academy](https://academy.claude.com/): "free courses on Claude and AI, from Anthropic", including developer courses on Claude Code, the API and agents
- [Anthropic docs: prompt engineering](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) and [tool use](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
- [OpenAI docs: structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Amit Shekhar's FDE roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap), steps 1-5 (how LLMs work, choosing a model, prompt and context engineering, RAG on customer data), beginner-friendly
- [FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook), Part 1 "Knowledge systems" (e.g. search over bank documents with permissions)

## Mini-project: "Ask the handbook"

Point a RAG app at a real, public document set (a company handbook, a government policy site, your university's
rules). Answers cite their source paragraph. Two demo users see different documents. This becomes the core of
[portfolio project 1](../portfolio/README.md#1-permission-aware-enterprise-knowledge-assistant).

**Done when** it answers 20 test questions with citations, refuses what it should not know, and you can say
how much one answer costs.

Previous: [Phase 1](1-foundations.md) · Next: [Phase 3: Agents, tools & MCP](3-agents-mcp.md)
