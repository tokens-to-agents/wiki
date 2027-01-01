---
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

# Harness

This page opens the violet box of the [Agents](./) map: why a model needs a harness, what it sends and receives, its code, what you can change in it, and what counts as an agent. It follows one small agent: a Python script on your computer, with Llama 3.1 8B Instruct at a provider, asked "What is the weather in Paris today?".

{% hint style="info" %}
**Agent = model + harness.** The harness is the ordinary program around the model: it sends text to the model, reads what comes back, runs the tools and starts again. The word is a horse's harness, which puts a strength to work and steers it, not a climber's safety harness.
{% endhint %}

### Why a harness

The diagram sends the same question to the same model, without a harness and with one.

<figure><img src="../../.gitbook/assets/0.harness_ai-harness-why_v1.png" alt=""><figcaption></figcaption></figure>

* **Without a harness:** The model writes one answer from its weights. Llama 3.1's weights stop at December 2023 and nothing in what it reads says today's weather, so it can only say so, or make a forecast up (see **Limits**).
* **With a harness:** The model writes what it needs, a tool call. The harness runs `get_current_weather("Paris")`, adds the result to the context and calls the model again, which now reads the weather and writes the answer.
* **The word:** A horse pulls, but does not choose the road. Its harness ties it to the cart and to the driver. In an agent, the horse is the model, the cart is the tools and the driver is you. The word came to software through the test harness, code that runs a program under test.

### The map

The Agents map shows the parts; this one shows a real case, on the three places it uses: your computer, the provider's servers and a weather service. Steps that belong together share a number. Each coloured dashed border is a part that a later section opens.

<figure><img src="../../.gitbook/assets/1.harness_ai-harness-map_v2.png" alt=""><figcaption></figcaption></figure>

1. **Your question:** You start the script in a terminal with `python agent.py` and type your question (**1a**). The script adds it to the context (**1b**).
2. **The first inference**, at the provider, the same as on the [Inference](../inference/) pages:
   * **2a, request:** The script sends the whole context to the model's **API**, as JSON. The provider keeps nothing between requests, as in [one conversation, message by message](../inference/text-generation/kv-cache.md#one-conversation-message-by-message).
   * **2b, chat template:** Writes the context as tokens, with markers for who is speaking.
   * **2c, model:** Reads these tokens and writes its text (see [Text generation](../inference/text-generation/)).
   * **2d, parser:** Checks what the model has just written. If it is a **tool call**, a request to run one tool with its arguments, the parser labels it `tool_calls` in the reply, so that the script can tell it from an answer.
   * **2e, reply:** Goes back to the script.
3. **The tool**, run by the script:
   * **3a, tool call or answer?** The script checks whether the reply holds a tool call.
   * **3b, allowed?** The script asks you in the terminal (see [Who allows a call](tool-use/#who-allows-a-call)). A full app first looks at your rules, in a file (`.claude/settings.json` for Claude Code): allow, ask or deny. A rule that allows a tool without asking lets it run unchecked (see [Agent security](agent-security.md)).
   * **3c, run:** The script runs the function that has this name.
   * **3d, reach:** The function asks the weather service, over the internet. Other tools stay on your computer: they read a file or run a command.
   * **3e, result:** The script adds it to the context.
4. **The second inference:** The same road as step 2, with a longer context, out (**4a**) and back (**4b**).
5. **The answer:** This reply holds no tool call, so the terminal shows it and the loop ends.

The model never reaches your files or the weather service: only the harness does. vLLM is an [engine](../inference/gpu-and-memory/engines-and-kernels.md) made to serve many people at once; with Ollama on your computer instead of a provider, the same request goes to your own GPU. Some APIs also run tools on the provider's side, such as web search on Anthropic's API, with the same loop.

### One task, request by request

An agent uses the context as a chat does: it only grows, and each run of the model reads it all. In a chat, your next message starts the next run; in an agent, the result of a tool does. The top of the diagram puts the two side by side, then opens the two runs of the weather question.

<figure><img src="../../.gitbook/assets/2.harness_ai-harness-requests_v1.png" alt=""><figcaption></figcaption></figure>

* **Context and window:** The **context window** is the number of places the model can read at once, 131,072 tokens for Llama 3.1 8B (see [the context window](../inference/text-generation/#the-context-window)). The **context** is the text that fills it now. What is not in it does not exist for the model.
* **The first run (1a, 1b):** The harness sends 260 **tokens in**, everything the model reads in this request (also called input or prompt tokens). Your message is only 9 of them. A chat also has a system prompt, written by its app; here the harness is the app, so its own takes that place. The tool list is new. The model writes 18 **tokens out**, a tool call and its end token.
* **What a tool call is:** The words "run this tool, with these arguments", which the model writes as text, in JSON: `{"name": "get_current_weather", "parameters": {"city": "Paris"}}`. It was trained to write such calls, and the chat template, which adds the tool list, reminds it of the format. The harness only provides the list. The server recognises this text as a tool call and labels it so in its reply (**2a**), where `"parameters"` becomes `"arguments"` (see [What the model writes](tool-use/#what-the-model-writes)).
* **The tool (2b to 2d):** The harness asks you, runs the function and adds its result to the context. The model does not run in the meantime.
* **The second run (3a, 3b):** The harness sends the same 260 tokens again, then the tool call, the result and a new header: 299 tokens in. The provider's [KV cache](../inference/text-generation/kv-cache.md) can spare it from computing the start again (see [the shared cache](../inference/serving-at-scale.md#the-shared-cache)). The model writes the answer, and the harness shows it (**4**).
* **The cost:** Each round of tools adds one run of the model on the whole context, where [thinking](../inference/text-generation/reasoning.md#not-an-agent) stays inside one run. A provider bills the 559 tokens in and the 32 out (see [the cost of a token](../inference/serving-at-scale.md#the-cost-of-a-token)).
* **The worst case:** The model does not end the loop on its own. The harness stops it after a set number of runs, and replaces the old messages by a summary when the window is nearly full.

**Generation, not turn:** A generation is one inference, from the context to the end token. Agent documentation often says "turn", for one generation or for everything between two of your messages. In this wiki, a turn is one token of the [Text generation](../inference/text-generation/#the-map) loop, so an agent's loop is counted in generations.

### What the harness does

The diagram opens the harness of the map: the code of `agent.py`, then what each group of lines does. The dashed boxes are not in this code: they are what a full agent app has on top, at the same step.

<figure><img src="../../.gitbook/assets/3.harness_ai-harness-code_v1.png" alt=""><figcaption></figcaption></figure>

* **One harness for every tool:** The loop never names the weather. It runs whichever tool the model asked for, from the list in `tools.py`; adding a tool means adding it to that list.
* **One harness for every task:** What changes from one task to the next is what you give it: instructions, files, tools and permissions.
* **Full agent apps:** Claude Code, Codex and OpenClaw run the same loop. They add instructions files read at the start (`CLAUDE.md`, `AGENTS.md`), many tools, permission rules and a sandbox, memory, sub-agents, and **compaction**, a summary that replaces the history when the window is nearly full (see [As the context grows](context-and-prompt.md#as-the-context-grows)).
* **The API key** travels with each request, outside the context, so the model never reads it.

### What you can change

You rarely write a harness. You use one that exists and set the parts it opens to you; writing your own, as `agent.py`, makes sense when no app fits the task, and its upkeep is then yours. The table shows where each part is set.

| Part             | When the model reads it                                                                                                                           | In Claude, on the web                       | In Claude Code, on your computer                      | In your own script                            |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------- | --------------------------------------------- |
| **Instructions** | In every request, whole                                                                                                                           | Project instructions                        | `CLAUDE.md`                                           | A `system` message at the start of `messages` |
| **Memory**       | Notes from earlier sessions, added by the harness or looked up with a tool (see [How the memory comes back](memory.md#how-the-memory-comes-back)) | Memory of your account, and one per project | Files that Claude Code writes and reads               | A file your code reads and writes             |
| **Documents**    | Whole while they fit in the window; otherwise only the passages found ([RAG](rag/))                                                               | Project files                               | The files of the folder, opened by a tool when needed | What your code reads                          |
| **Skills**       | Their name and description in every request, their steps when a task fits (see [What a skill is](context-and-prompt.md#what-a-skill-is))          | Settings: skills                            | A folder with a `SKILL.md` file                       | What your code reads                          |
| **Tools**        | Their list in every request, their results when they run                                                                                          | Settings: web search, code, connectors      | Built-in tools and [MCP servers](tool-use/mcp.md)     | `TOOLS`, in `tools.py`                        |
| **Permissions**  | Never: the harness applies them                                                                                                                   | Settings of each tool                       | Rules: allow, ask or deny                             | The line that asks `[y/n]`                    |
| **Model**        | It is the reader                                                                                                                                  | A menu                                      | A menu                                                | `model=` and the provider's address           |
| **Loop**         | Never                                                                                                                                             | Set by the app                              | Set by the app                                        | The `while True`                              |

In Claude Code, these parts are files that you can open. Most do not exist at first: you create the ones you need.

```
my-project/                          the folder you work in
├── CLAUDE.md                        your instructions
├── agenda.md                        a document
├── .mcp.json                        the MCP servers to plug in
└── .claude/
    ├── settings.json                your rules: allow, ask, deny
    ├── skills/expenses/SKILL.md     a skill
    └── agents/checker.md            a sub-agent

~/.claude/                           your user folder, for all your projects
├── CLAUDE.md, settings.json ...     the same files, for every project
└── projects/.../memory/
    ├── MEMORY.md                    the memory: its index
    └── cycling.md                   a long note
```

* **Instructions, memory or documents:** You write the instructions, and they are always read. The harness writes the memory, from what you did before. Documents are read when a question needs them, unless they are short enough to be added whole. All three reach the model the same way, as text in the context (see [Always there, or read on demand](context-and-prompt.md#always-there-or-read-on-demand)).
* **Claude Code and Codex:** The app you install runs on your computer, where it reads your files and runs commands; the model runs on the company's servers. Both also have a version that runs entirely in the cloud. Codex reads its instructions from `AGENTS.md`.

### What counts as an agent

No definition of an agent is official; what separates the cases is who decides the next step.

<figure><img src="../../.gitbook/assets/4.harness_ai-harness-what-counts_v2.png" alt=""><figcaption></figcaption></figure>

* **A chat app without tools:** One generation, from your message to the answer; nothing runs but the model. Claude or ChatGPT in a browser become agents when they search the web or run code: the page is only the window you type in, and the harness runs on the company's servers.
* **A reasoning model:** One generation too: the thinking is text the model writes before its answer, with no tool in between (see [Not an agent](../inference/text-generation/reasoning.md#not-an-agent)).
* **A workflow:** Code fixes the steps in advance, here a search in your documents, then one generation (see [Who starts the search](rag/#who-starts-the-search)). Anthropic calls this a workflow, and calls workflows and agents together agentic systems.
* **An agent:** The model decides each next step, and the harness loops until a generation writes no tool call.
* **Agentic:** The adjective of agent: able to choose and take its own steps toward a goal, without being told each one. It is a matter of degree, from a few steps left to the model to all of them, and it applies to one agent as well as to several. Andrew Ng made it popular in 2024, to avoid sorting every system into agent or not agent.
* **Several agents:** One agent's tool call starts another agent, with its own loop and context; only its final text comes back (see [Multi-agent](multi-agent.md)).

A voice agent runs the same loop with speech at both ends (see [Audio & speech](../inference/audio-and-speech.md)). The experts of a [mixture of experts](../model/inside-a-model/mixture-of-experts.md) are parts of one layer of one model, not agents.

### Resources

* What an agent is: [Simon Willison, "An LLM agent runs tools in a loop to achieve a goal"](https://simonwillison.net/2025/Sep/18/agents/) | [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (December 2024: workflows and agents) | [de Macedo, What makes a harness a harness](https://arxiv.org/abs/2606.10106) (preprint, June 2026: from the horse's tack to the agent harness, and its four parts) | [LangChain, The anatomy of an agent harness](https://langchain.com/blog/the-anatomy-of-an-agent-harness)
* Tool calls: [Meta, Llama 3.1 prompt format](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama3_1) (JSON tool calls with `"parameters"`; the 70B and 405B models advised for apps that mix conversation and tool calls) | [vLLM, Tool calling](https://docs.vllm.ai/en/latest/features/tool_calling/) (the `llama3_json` parser and the template used for the counts) | [OpenAI, Function calling](https://developers.openai.com/api/docs/guides/function-calling) (`tool_calls`, `arguments`, `tool_call_id`) | [Anthropic, Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools) (tools run on the provider's side)
* The word agentic: [LangChain, What is an agent?](https://blog.langchain.dev/what-is-an-agent) | First examples: [RAG](https://arxiv.org/abs/2005.11401) | [ReAct](https://arxiv.org/abs/2210.03629) | [AutoGen](https://arxiv.org/abs/2308.08155)
* Settings of a project in Claude: [create and manage projects](https://support.claude.com/en/articles/9519177) | [RAG for projects](https://support.claude.com/en/articles/11473015) | [memory](https://support.claude.com/articles/11817273)
* Agent apps: Claude Code, [how it works](https://code.claude.com/docs/en/how-claude-code-works), [permissions](https://code.claude.com/docs/en/permissions), [the context window](https://code.claude.com/docs/en/context-window) (compaction), [CLAUDE.md](https://code.claude.com/docs/en/claude-md) and [its files](https://code.claude.com/docs/en/claude-directory)| Codex, [approvals and security](https://developers.openai.com/codex/agent-approvals-security) and [sandbox](https://developers.openai.com/codex/concepts/sandboxing) | [OpenClaw](https://github.com/openclaw/openclaw) | [OpenAI Agents SDK, running agents](https://openai.github.io/openai-agents-python/running_agents/) (the loop and its `max_turns` limit)
