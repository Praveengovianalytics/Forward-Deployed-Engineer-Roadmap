<sub>[🏠 Roadmap](../README.md) · [🧭 Pick your path](../README.md#-pick-your-path) · [1](1-foundations.md) · **2** · [3](3-agents-mcp.md) · [4](4-evals-security-deploy.md) · [5](5-discovery-portfolio.md) · [🏗️ Portfolio](../portfolio/README.md) · [✅ Tracker](../2027-tracker.md)</sub>

# Phase 2 · Applied AI, RAG & context engineering

> | ⏱️ pace | 🎯 outcome | 📦 you ship | ➡️ next |
> | --- | --- | --- | --- |
> | 4-5 weeks · Mar 2027 | AI that answers reliably from a customer's own knowledge | "Ask the handbook", a cited RAG app | [Phase 3](3-agents-mcp.md) |

## Why it matters

Most enterprise AI asks start as "answer questions over our documents". Doing that well means the right context,
citations, freshness and, above all, **permissions**: a correct answer the user is not allowed to see is a
security incident. Customers will also ask which model to use and what it will cost in the very first meeting.

## 🧩 What to learn, with the best free links

| # | skill | learn | best free links |
| :---: | --- | --- | --- |
| 1 | **LLM fundamentals** | tokens, context windows, temperature, model families, trade-offs | [Hugging Face LLM course](https://huggingface.co/learn/llm-course) · [Claude Academy](https://academy.claude.com/) · [Amit Shekhar's roadmap, steps 0-3](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap) |
| 2 | **Prompting** | clear instructions, examples, decomposition, versioned prompts | [Anthropic: prompt engineering](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) · [OpenAI: text generation & prompting](https://platform.openai.com/docs/guides/text) |
| 3 | **Structured outputs** | JSON schemas, validation, retry on bad output | [OpenAI: structured outputs](https://platform.openai.com/docs/guides/structured-outputs) · [Pydantic](https://docs.pydantic.dev/latest/) |
| 4 | **Tool / function calling** | defining tools, argument validation, error handling | [Anthropic: tool use](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview) · [OpenAI: function calling](https://platform.openai.com/docs/guides/function-calling) |
| 5 | **Embeddings & vector search** | chunking, embeddings, vector DBs, metadata filters | [Sentence Transformers](https://sbert.net/) · [pgvector](https://github.com/pgvector/pgvector) |
| 6 | **Production RAG** | hybrid search (keyword + semantic), reranking, citations, freshness | [Anthropic: contextual retrieval](https://www.anthropic.com/news/contextual-retrieval) · [FDE Cookbook, Part 1: knowledge systems](https://github.com/priyankavergadia/fde-cookbook) |
| 7 | **Context engineering** | assembling the right context at request time, permission filtering | [Anthropic: effective context engineering for agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) |
| 8 | **Cost & latency** | per-token pricing, caching, batching, streaming, smaller models | [Anthropic: prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching) |

**Hands-on notebooks:** [calmrocks/ai-engineer-notebooks](https://github.com/calmrocks/ai-engineer-notebooks)
(framework-free Colab notebooks that run on a free API tier).

## ✅ Checklist

- [ ] Same 20 questions to two model providers; compare quality, latency and cost in a table
- [ ] Validated JSON output with a handled parse failure
- [ ] RAG over 100+ real documents, every answer with a citation
- [ ] Hybrid search + a reranker, with a before / after measurement
- [ ] Document permissions: two users, two different answers
- [ ] Your chunking choice written down, with the reason
- [ ] Prompts kept in files under version control

## 📦 Mini-project: Ask the handbook

| | |
| --- | --- |
| **Build** | A RAG app over a real public document set with citations and two demo users who see different documents |
| **Data** | a public company handbook, a government policy site, your university's rules |
| **Show** | 20 test questions with answers and sources, cost per answer, the same question asked by both users |
| **Grows into** | the core of [portfolio project 1](../portfolio/README.md#1-permission-aware-enterprise-knowledge-assistant) |

**Done when** it answers 20 test questions with citations, refuses what it should not know, and you can say what
one answer costs.

## 🧪 Self-test

Can you explain to a non-technical manager, in two minutes, when to use RAG instead of fine-tuning, and what your
app costs per 1,000 questions? If yes, go to Phase 3.

## ⚠️ Common mistakes

- Judging retrieval by eye. Keep a list of test questions from day one; it becomes your eval set in Phase 4.
- Building permissions "later". Retrofitting access control into a vector index is painful.
- Chasing the newest framework instead of understanding the pipeline.

<div align="center">

[← Phase 1](1-foundations.md) · [🏠 Roadmap](../README.md) · **[Phase 3: Agents & MCP →](3-agents-mcp.md)**

</div>
