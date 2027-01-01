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

# Tool use

This page opens the **Tool use** box of the [Agents](../) map: what a tool is, what tools can do, how the model picks one and writes the call, and who allows it. It follows the agent of [Context & prompt](../context-and-prompt.md), asked "Can I go to my meeting by bike today?", at the moment it needs the weather.

{% hint style="info" %}
**A tool has two halves: a name and a description, which the model reads, and code, which the harness runs.** The model never sees the code and never runs anything. It writes a **tool call**, a text that names a tool and gives its arguments, and the harness acts on it. Other names for the same thing: function calling, function call.
{% endhint %}

### The map

A model only writes text. Asked to warn your team, it can write a message; with a tool that sends emails, the message leaves.

<figure><img src="../../../.gitbook/assets/0.tool-use_ai-tools-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **The tool** is written once, by the maker of the harness, by a company that opens its service, or by you: a **name** and a **description** with its arguments (**1a**), and the code (**1b**). The harness copies the name and the description into the context; the code stays in its file.
2. **The choice:** The model reads the whole context, the agenda included, and decides that it needs the weather.
3. **The call:** It writes the name of the tool and the city.
4. **The check:** The harness looks for a tool with this name and applies your rules.
5. **The action:** The harness runs the code. The code can also be in an [MCP server](mcp.md), a separate program, on your computer or on the servers of whoever wrote it; the model sees no difference.
6. **The result** becomes text in the context, and the model runs again to answer.

The two halves can disagree. If the description says "in degrees Celsius" and the code returns Fahrenheit, the model reads 57 as 57 °C.

### What tools can do

A tool is any function that someone has written, so the list has no end. What matters most is what a call leaves behind: some tools only bring text back, others change something.

<figure><img src="../../../.gitbook/assets/1.tool-use_ai-tools-families_v1.png" alt=""><figcaption></figcaption></figure>

* **Files:** Reading leaves a file as it was, editing changes it. The same tool opens a document, a note of the memory or the steps of a skill.
* **Commands:** One single tool, for all that you can type in a terminal: `ls` or `rm` is its argument, not a tool. It is the most useful tool of a coding agent and the hardest to control.
* **Online services:** The code of the tool calls the service's API with your account. Most harnesses search the web by themselves; for your emails, you plug in an MCP server.
* **A screen:** Pictures in, clicks out, for programs that have no tool (see [Using a screen](./#using-a-screen)).
* **You, or another agent:** A question to you is a tool call too, and so is the work given to a sub-agent (see [Multi-agent](../multi-agent.md)).
* **Who runs it:** The harness, for most tools. A provider also runs a few on its own servers, such as web search on [Anthropic's API](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview).

The most common tools, with their names in [Claude Code](https://code.claude.com/docs/en/tools-reference) ([OpenAI's API](https://developers.openai.com/api/docs/guides/tools) has a similar list):

| Family                    | Common tools                                                                            | In Claude Code (December 2026)                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Files**                 | Read a file, change a passage, create a file, search in all the files                   | `Read`, `Edit`, `Write`; `Grep` and `Glob` on Windows                                                                           |
| **Commands**              | Run a command, watch one that takes time                                                | `Bash`, `PowerShell`, `Monitor`                                                                                                 |
| **Online services**       | Search the web, open a web page; then the services you connect: email, calendar, GitHub | `WebSearch`, `WebFetch`, and MCP servers                                                                                        |
| **A screen**              | Take a picture, click, type                                                             | None in this list; a tool of [Anthropic's API](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) |
| **You, or another agent** | Ask a question, start a sub-agent, send it a message                                    | `AskUserQuestion`, `Agent`, `SendMessage`                                                                                       |
| **The harness itself**    | Open a skill, find a tool, keep a list of tasks, do something later                     | `Skill`, `ToolSearch`, `TaskCreate`, `CronCreate`                                                                               |

A [skill](../context-and-prompt.md#what-a-skill-is) is not a tool but a text of steps, and [MCP](mcp.md) is a standard way to plug in tools made by others.

### How the model chooses

No program picks the tool: the model was trained to compare your request with the descriptions it reads. OpenAI brought this to its API in [June 2023](https://openai.com/index/function-calling-and-other-api-updates).

<figure><img src="../../../.gitbook/assets/2.tool-use_ai-tools-choose_v1.png" alt=""><figcaption></figcaption></figure>

* **The description decides:** Anthropic calls it [by far the most important factor](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools), and advises at least three or four sentences for each tool.
* **No tool:** When nothing fits, the model answers directly. It can be wrong here, and answer from its weights what it should have looked up: ask for a source.
* **One after the other, or several at once:** A call that needs the result of another one waits for it, which costs one more run. Otherwise, many models write several calls in one run.
* **An error** is a result: the model reads it and corrects its call.
* **Too many tools:** Each description is read in every request, and similar tools are easily confused. The 58 tools of five services such as GitHub and Slack, plugged in through [MCP](mcp.md), take [about 55,000 tokens](https://www.anthropic.com/engineering/advanced-tool-use), before any question. Anthropic sees Claude choose [less well beyond 30 to 50 tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool), and OpenAI advises [fewer than 20 at the start](https://developers.openai.com/docs/guides/function-calling).
* **Tool search:** The descriptions wait outside the context (these are **deferred tools**), and the model starts with one tool that searches them. The 3 to 5 closest ones are found by words or by [embeddings](../rag/embeddings.md). They are added at the end of the context: nothing before them changes, so what is already computed is used again (see [As the context grows](../context-and-prompt.md#as-the-context-grows)). In Anthropic's own tests, the accuracy of Claude Opus 4.5 went [from 79.5 % to 88.1 %](https://www.anthropic.com/engineering/advanced-tool-use).

### What the model writes

A tool call is written like any answer, one token after the other (see [Text generation](../../inference/text-generation/)).

<figure><img src="../../../.gitbook/assets/3.tool-use_ai-tools-call_v1.png" alt=""><figcaption></figcaption></figure>

* **Where each word comes from:** The names come from the list of tools, "Paris" from the agenda. No program fills in a form.
* **Its own format:** Llama 3.1 writes JSON, Qwen3.5 writes tags. Each was trained on one format, which its [chat template](../context-and-prompt.md#roles-and-the-chat-template) recalls.
* **The engine translates:** It has one **parser** per format ([vLLM's list](https://docs.vllm.ai/en/latest/features/tool_calling/)), which finds the call in the text and rewrites it in a common shape. The harness never sees the format of the model.
* **The same tool, another model:** A tool is described once, and the chat template rewrites the description for each model. A small model does better with few tools and short descriptions.
* **A wrong name (cases 1 and 2):** With **strict** mode, the engine crosses out, at each token, every choice outside your list, before the draw (see [Sampling](../../inference/text-generation/sampling.md)): the mistake cannot be written. Without it, the harness refuses the call and the model tries again.
* **A wrong value (case 3):** "Marseille" is a valid call, and the harness runs it. Only the result, or you, can show the mistake.

### Who allows a call

The model asks, the harness decides. What you write in the instructions is a request that the model nearly always follows; a rule in the harness is applied whatever the model writes.

<figure><img src="../../../.gitbook/assets/4.tool-use_ai-tools-allow_v1.png" alt=""><figcaption></figcaption></figure>

* **The list comes first (A):** A tool you do not give cannot be used, which makes this the simplest protection. With a terminal in the list, though, almost everything is possible.
* **Three kinds of rules (B to D):** Deny, ask, allow, checked in this order in [Claude Code](https://code.claude.com/docs/en/permissions). You write them in `.claude/settings.json` (see [the files of a harness](../harness.md#what-you-can-change)).
* **Which rule for what:** Allow what only reads, ask for what leaves your computer or cannot be undone, deny what must never happen.
* **No rule (E):** The mode decides. In the terminal, Claude Code now starts in [auto mode](https://code.claude.com/docs/en/permission-modes), where a second model checks the risky actions in your place. The other modes are plan (no edit before you accept the plan), manual (you are asked at each step), accept edits and bypass permissions.
* **A refusal is a result:** The model can look for another way. It is not disobeying: it was given a goal, and still tries to reach it.
* **The catch:** A rule compares words. It stops `rm agenda.md`, not a script that deletes the same file.
* **A second model** judges what an action does. It cannot open a file, [on purpose](https://www.anthropic.com/research/claude-code-auto-mode): a text hidden there could deceive it too. In Anthropic's own test, it let 17 % of 52 actions pass that went beyond what the user had asked.
* **A sandbox:** The operating system limits a command while it runs. In [Claude Code](https://code.claude.com/docs/en/sandboxing), you turn it on with `/sandbox`: commands then write only in the folder of the project and reach only the sites you accept, but can still read most of your files. To shut in the whole harness, run it in a container or a virtual machine.

Reading is not free of risk either: a web page can hold orders for the model, and a tool that reads your files next to one that sends emails is a way out for them (see [Agent security](../agent-security.md)).

### Using a screen

Many programs have no tool, only buttons made for people. With **computer use**, the harness sends pictures of the screen, and the model answers with clicks and keys.

<figure><img src="../../../.gitbook/assets/5.tool-use_ai-tools-screen_v1.png" alt=""><figcaption></figcaption></figure>

1. **The first picture:** The model asks for a screenshot, which enters the context as image tokens (see [Multimodal models](../../inference/multimodal-models.md)).
2. **The actions:** It writes where to click, as two numbers, then what to type, often several actions in one run.
3. **The check:** The second picture shows that the room is booked, and the model answers.

* **The cost:** A screen is 1,334 tokens in [Anthropic's tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool). The harness removes the old pictures, many at a time, because each removal makes all that follows be computed again (see [KV cache](../../inference/text-generation/kv-cache.md)).
* **When to use it:** Last. A tool of the site is exact and costs one call; a [browser tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) names the button to click instead of aiming at a place.
* **Live video:** With Skydive (OpenAI, December 2026), the model watches the screen as a video. OpenAI measured [about 2 minutes per test task instead of 11](https://ppc.land/openais-skydive-lets-chatgpt-drive-a-mac-but-pro-users-in-europe-wait/).
* **Where to use it:** On a separate or virtual machine, with only the accounts of the task. All that is on the screen is read, a trap included.

### Resources

* Guides: [Anthropic, Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | [OpenAI, Function calling](https://developers.openai.com/docs/guides/function-calling) | [Anthropic, Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
* Formats: [llama.cpp, Function calling](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md) (one parser per family of models) | [JSONSchemaBench](https://arxiv.org/abs/2501.10868) (how engines guarantee a format)
* Permissions: [Claude Code, Permissions](https://code.claude.com/docs/en/permissions) | [Modes](https://code.claude.com/docs/en/permission-modes) | [Sandbox](https://code.claude.com/docs/en/sandboxing) | [All its tools](https://code.claude.com/docs/en/tools-reference)
* Many tools: [Anthropic, Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use) (November 2025: the counts of the five services, and tool search)
* Tools made by others: [the MCP Registry](https://registry.modelcontextprotocol.io), the official list of MCP servers (see [Where the server runs](mcp.md#where-the-server-runs))
* First steps: [Toolformer](https://arxiv.org/abs/2302.04761) (Meta, February 2023, a model that teaches itself to call tools)
