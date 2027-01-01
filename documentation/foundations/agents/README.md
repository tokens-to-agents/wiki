---
icon: grid-4
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Agents

An **agent** is a model plus the program that runs it, its **harness** (also called the agent app). The model writes text; the harness turns some of that text into actions, in a loop. This page is the map of the zone: it opens the Agents stage of the [Foundations overview](../overview.md#the-map), its steps 5 to 8, and each part of it has its own page.

{% hint style="info" %}
**The model only writes text; the harness does everything else.** Each run of the model, from the text it is given to its end token, is one **generation**. It gives either an answer or a **tool call**, a short message that names a tool and its arguments. The harness runs the tool, writes the result in the **context** (all the model reads) and runs the model again, until it writes an answer.
{% endhint %}

### The map

Each box with a coloured title is one page of this section, placed where it acts in the loop.

<figure><img src="../../.gitbook/assets/0.agents_ai-agents-hub-map_v1.png" alt=""><figcaption></figcaption></figure>

One question goes through the agent in seven steps:

1. **Question:** The harness writes your question in the context, after the **system prompt** (the first message, where the harness puts its instructions and yours) and the list of tools the model may call (see [Context & prompt](context-and-prompt.md)).
2. **Request:** The harness sends the whole context to the model, every time round: the model keeps nothing from one generation to the next.
3. **Generation:** The model reads the context and writes text, as in [Inference](../inference/).
4. **Tool call or answer?** The harness reads that text. An answer goes to step 7.
5. **Tool:** For a tool call, the harness checks that it is allowed, by a rule you set or by asking you, then runs the tool (see [Tool use](tool-use/)). Here a function asks a weather service.
6. **Result:** The harness writes the result in the context, and the loop goes back to step 2.
7. **Answer:** With no tool call in the text, the loop ends and the app shows you the answer.

The violet zone is the **harness**. It holds two of the pages, Context & prompt and Tool use, because building the context and running the tools are its two jobs. The [Harness](harness.md) page opens it: why it is needed, every request of this example, its code, what you can change in it, and what counts as an agent.

The other pages join the loop when a task needs them:

* **MCP:** The Model Context Protocol, an open standard published by [Anthropic in November 2024](https://www.anthropic.com/news/model-context-protocol). A server offers its tools through it, and any harness can plug into them (see [MCP](tool-use/mcp.md)).
* **Multi-agent:** A tool can also be another agent, with its own model, harness, loop and context. One agent shares out the work, and only the final text of each comes back (see [Multi-agent](multi-agent.md)).
* **Memory:** Notes kept from one session to the next, like the memory of Claude or ChatGPT. The harness reads them when a session starts and writes them when something is worth keeping (see [Memory](memory.md)). The model's weights never change.
* **RAG:** Your documents, cut into passages. The question goes out to the search, which compares lists of numbers, the **embeddings**; the passages closest in meaning come back into the context (see [RAG](rag/) and [Embeddings](rag/embeddings.md)).
* **Agent security:** A result is text that neither you nor the harness wrote. A web page or an email can hold orders that steer the next generation (see [Agent security](agent-security.md)).

The "or" boxes show where the two main parts run:

* **The harness** runs on your computer, where its tools can touch your files (Claude Code, Codex, OpenClaw, or a script you write), or on a company's servers, where it works while your computer is off (Claude or ChatGPT on the web when they use tools, Muse, dots, Grok Bot).
* **The model** runs at a provider, which receives the whole context through its **API** at every generation (see [Serving at scale](../inference/serving-at-scale.md)), or on your own computer, for example with [Ollama](https://ollama.com), an app that runs models, if it fits your hardware (see [GPU & memory](../inference/gpu-and-memory/)).

### Resources

* What an agent is: [Simon Willison, "An LLM agent runs tools in a loop to achieve a goal"](https://simonwillison.net/2025/Sep/18/agents/) | [LangChain, The anatomy of an agent harness](https://langchain.com/blog/the-anatomy-of-an-agent-harness)
* Where agents run (checked in December 2026): [Meta, Meet Muse](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/) | [OpenAI, introducing dots](https://openai.com/index/introducing-dots/) | [xAI, Grok Bot](https://docs.x.ai/grok-bot/overview) | [OpenClaw](https://docs.openclaw.ai/) | [Ollama, OpenClaw](https://docs.ollama.com/integrations/openclaw)
