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

# Context & prompt

This page opens the **Context & prompt** box of the [Agents](./) map, steps 1, 2 and 6: what the model reads, who writes it, and what to leave out. It follows the small agent of [Harness](harness.md), now with instructions, a memory, a skill and a few more tools, asked "Can I go to my meeting by bike today?".

{% hint style="info" %}
**The context is all the model reads for one generation, and nothing else exists for it.** The word "prompt" is used for three things, which this page names apart: the **user prompt**, the message you type; the **system prompt**, the first message, where the harness puts what the model must know before the conversation; and the **context**, the whole text, which engines and bills also call the prompt.
{% endhint %}

### Why the context matters

The diagram asks the same model the same question five times, with one piece of the context missing each time.

<figure><img src="../../.gitbook/assets/0.context-and-prompt_ai-context-why_v1.png" alt=""><figcaption></figcaption></figure>

* **Everything is there:** The answer uses each piece: the format asked for, your habit, the time and place of the meeting, the rain.
* **A piece is missing:** The model has the same weights and is as capable as before. It answers something else, or asks you, because the fact is nowhere in what it reads.
* **What follows:** When an answer is wrong or vague, the first check is what the model had in front of it, before changing the model.

Choosing the words of the user prompt or of the instructions is called **prompt engineering**. Choosing everything the model reads, at each generation, is called **context engineering**.

### The map

The context is one text, and several people and programs write it. The diagram shows it from top to bottom, as the model reads it, with the source of each piece on the left.

<figure><img src="../../.gitbook/assets/1.context-and-prompt_ai-context-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **Before you type**, 558 tokens are already there:
   * **1a, the date:** Added by the **chat template**, on the provider's server. Without it, the model cannot know what "today" is.
   * **1b, the instructions:** Yours, written once for every task.
   * **1c, the memory:** Notes from earlier sessions, written by the model and kept in a file by the harness.
   * **1d, the skills:** The name and description of a how-to for expense reports, there in case it is needed. This question does not need it (see [What a skill is](context-and-prompt.md#what-a-skill-is)).
   * **1e, the list of tools:** The name of each tool, what it does and which arguments it takes, written by its maker. It is the longest piece, 476 tokens for four small tools, two of which will be used.
2. **The user prompt:** 11 tokens out of the 573 of the first request.
3. **The agenda:** The question speaks of a meeting and the list of tools speaks of `agenda.md`, so the model asks for that file (**3a**), and the harness adds its text (**3b**).
4. **The weather:** The meeting is in Paris, so the model asks for the weather there (**4a**), and the result is added (**4b**).
5. **The answer:** Written after reading 661 tokens. Its own 21 tokens join the context too: 682 places are filled at the end.

The **system prompt** is a container, not a kind of instructions: here, it holds 1a to 1d. In an app such as Claude Code, it starts with the instructions of the app's maker, the same for every user: how to use the tools, when to ask before acting. Yours, in `CLAUDE.md`, are added to them and say what the maker cannot know: your language, your project, how to run your tests. A simple chat app such as TextGen has a field for this text, which you can fill in yourself. If you write the harness, as here, all the instructions are yours; the model writes none.

Anthropic publishes [the instructions of its Claude apps](https://platform.claude.com/docs/en/release-notes/system-prompts), in the version used when web search is off. The provider can still add a few lines: since 21 December 2026, Anthropic's API [adds a short note](https://claude.com/changelog/better-time-estimates) telling its newest models how fast they write.

The **context window** is the most the model can read at once, 131,072 places for Llama 3.1 8B; the context is what fills it now (see [the context window](../inference/text-generation/#the-context-window)). Each tool added takes its place once, but it is read again at every run.

### Roles and the chat template

A model reads one text, from the first token to the last. The harness sends separate messages, each with a **role**, and the **chat template** joins them into that text. The diagram shows the same messages in two examples, as they are read by two models: Llama 3.1, made by Meta, and Qwen3.5, made by Alibaba.

<figure><img src="../../.gitbook/assets/2.context-and-prompt_ai-context-template_v1.png" alt=""><figcaption></figcaption></figure>

* **Where the template comes from:** The maker of a model trains it on conversations written with markers of its own choice, and ships the template with it, a text with blanks. The engine (llama.cpp, vLLM), or the app built on it (Ollama, TextGen), fills in the blanks at every request, with the template of the model it runs.
* **Four roles:** `system` for the system prompt, `user` for the user prompt, `assistant` for what the model wrote, `tool` for a result. These names come from OpenAI's API and most models took them up; OpenAI cuts `system` in two: `system` for its own rules, `developer` for those of whoever builds an app with its models.
* **The markers:** Special tokens that say who speaks and where a message ends (see [Tokens](../inference/text-generation/tokens.md)). The template writes them, except the last one: the model writes its text, then the marker that closes it.
* **What differs between the two models:** The markers, and the place of the list of tools, inside the user message for Llama 3.1 and in the system prompt for Qwen3.5. The words of the messages are the same. The template can also switch thinking on or off (see [Thinking on or off](../inference/text-generation/reasoning.md#thinking-on-or-off)).
* **Why markers:** A model only continues a text. If the text stops inside your message, it continues your message, as if it were you; if it stops after `assistant`, what it continues is an answer. With the markers of another model, it answers badly or does not stop.
* **When two texts disagree:** Models are trained to follow the system prompt first, then you, and to treat a result as information. OpenAI calls this the instruction hierarchy. It is a habit, not a lock: a web page that says "ignore your instructions" is sometimes obeyed (see [An attack, step by step](agent-security.md#an-attack-step-by-step)).

A rule that must never be broken belongs in the harness, as a permission that blocks the tool, and not in the text (see [What you can change](harness.md#what-you-can-change)).

### Always there, or read on demand

The files stay on the disk, and the harness copies text from them into the context: some at the start, some later, only if the task needs it. What is there from the start is read in every request.

What comes later takes one more run: the model asks for it with a tool call, the harness adds the text at the end of the context, and the next run reads it. The model must therefore know from the start that the file exists.

<figure><img src="../../.gitbook/assets/3.context-and-prompt_ai-context-when_v1.png" alt=""><figcaption></figcaption></figure>

* **Instructions:** All the file, always. They suit what is true for every task: the format, the language, where things are. `CLAUDE.md` and `AGENTS.md` are such files, and the instructions of a project in Claude work the same way.
* **Memory:** Its **index** at the start, a table of contents: a short fact is written in it, a long note has one line that gives its file. If the question is about the way to go, the model asks for `cycling.md`, as for any file. Claude Code works this way, with one file for each note; other apps add everything, or only the notes that fit your message, as Claude on the web does (see [How the memory comes back](memory.md#how-the-memory-comes-back)).
* **Skills:** Their names and descriptions at the start; the steps when a task needs them (next section).
* **Tools:** The name of each one and what it does, at the start; the result of a call, such as "14 °C, light rain", each time the model calls one. With many tools, a harness can keep only the names and bring a description when it is needed (see [How the model chooses](tool-use/#how-the-model-chooses)).
* **Documents:** Nothing at the start, or the whole file when it is short. Later, one of two ways: the model asks for a file by its name, or, when it cannot know where the answer is, a search finds the passages. Only the search is [RAG](rag/). The model can ask for it with a tool call, or the harness can run it before the first run.
* **A project in Claude:** Its files are put in whole while they fit in the window. When they no longer do, Claude gets a tool that searches them and brings back the passages found.
* **A second brain:** A folder of notes, often opened with Obsidian, that you and your agent read and write. It is not one more mechanism: one line in the instructions says where the folder is, and the agent opens the notes by their names, as any document. It becomes RAG only if a search by meaning finds the passages (see [The second brain](memory.md#the-second-brain)).

The bar at the bottom is the example session of Claude Code's documentation: 7,850 tokens are there before the first user prompt, which has 45. In a window of 8,192 places, almost nothing would be left: a small window is enough for a chat, not for an agent.

### What a skill is

A **skill** is a folder with a text file, `SKILL.md`, that explains how to do one kind of task. The diagram follows another request to the same agent, "Fill in my expense report for last week."

<figure><img src="../../.gitbook/assets/4.context-and-prompt_ai-context-skill_v3.png" alt=""><figcaption></figcaption></figure>

1. **The description** is in every request: "fill in an expense report".
2. **The model asks for the skill.** It reads the same words in your request and in the description, and calls `read_file`. No search and no program decides for it. You can also call a skill by its name (`/expenses` in Claude Code).
3. **All the text of `SKILL.md` is added**, every step at once. The format advises staying under about 5,000 tokens.
4. **Step 1:** The model asks for the receipts.
5. **Steps 2 and 3:** It checks them, then writes the command that starts the program of the skill.
6. **The harness runs the program**, and only what it prints, "3 receipts, total 184.20 euros", is added.
7. **Step 4:** The model writes the answer.

* **Not a LoRA:** Both specialise a model without making a new one. A [LoRA](../model/lora.md) changes its weights, after a training on many examples, and takes no place in the context. A skill changes nothing in the model: it is text you can read, correct in a minute, and use with another model.
* **Not a file among others:** The same steps in a document would work if you tell the model to open it. The skill adds the description, always in front of the model, so it opens the file by itself.
* **Many skills:** Each description takes about 100 tokens in every request, used or not: 5,000 for fifty. Skills are installed once, not loaded for each conversation; turn off those you do not use.
* **Does it help:** On the 87 tasks of [SkillsBench](https://neurips.cc/virtual/2026/loc/atlanta/poster/139353) (NeurIPS 2026), agents with skills written by experts got 50.5 % right, against 33.9 % without. In the [first version of the study](https://arxiv.org/abs/2602.12670), skills that models wrote for themselves brought nothing on average. A skill is worth writing for what the model cannot know: how your company, your files or your tools work.
* **What is new:** The format more than the idea. Anthropic launched skills in October 2025 and made the format an [open standard](https://agentskills.io/specification) in December; Codex, Gemini CLI and Cursor read the same folders.

A skill found online is text and programs written by a stranger, which the agent will follow and run (see [What you install, and the pass](agent-security.md#what-you-install-and-the-pass)).

### As the context grows

Each result and each answer stays in the context, and every generation reads it all again. The diagram follows a longer task, a bug to fix in a few files.

<figure><img src="../../.gitbook/assets/5.context-and-prompt_ai-context-grows_v2.png" alt=""><figcaption></figcaption></figure>

* **What fills it:** Mostly what the tools bring back, here 9,590 of the 11,835 tokens added by the first task. Of the 2,200 the model wrote, 400 are the answer you read; the rest is its work, calls and edits.
* **The sub-agent (1 to 4):** For the second question, the model writes a tool call. The tool is "start a **sub-agent**", a second agent with an empty context, and its argument is the research to do. The sub-agent uses 9,890 tokens to read files, only its report of 420 tokens comes back, and the model answers you (see [What to share out](multi-agent.md#what-to-share-out)).
* **Going on without a question (5):** In Claude Code, your next message can also be a command or a skill. `! python app.py` runs your program, and the error it prints joins the context; since June 2026, the model [answers it](https://code.claude.com/docs/en/whats-new/2026-w26) without waiting for a question. `/` with a name calls a skill, and its steps join the context.
* **Compaction:** When the window is nearly full, or when you ask for it, the harness has the conversation summed up and goes on from the summary. The instructions are read again from their file; something you said only in the conversation can be lost, so a lasting rule goes in the instructions.
* **The order:** The provider can use again what it has already computed, up to the first word that changes; all that follows is computed again (see [KV cache](../inference/text-generation/kv-cache.md)). What never changes goes first, the time and the user prompt last. Cached tokens also cost less (see [the shared cache](../inference/serving-at-scale.md#the-shared-cache)).
* **What if the start changes?** In Claude Code, almost nothing changes it: what is new is added at the end, and a correction in `CLAUDE.md` waits for the next conversation. Only another model, or a new tool in a harness without [tool search](tool-use/#how-the-model-chooses), makes the provider [compute everything again](https://code.claude.com/docs/en/prompt-caching).
* **Longer is not better:** Chroma tested 18 models in July 2025: the longer the text, the less reliably they used it, even on simple tasks. Fitting in the window does not mean being well used.
* **Keeping it short:** Start a new conversation for a new task, keep long guides in skills or files, give a large search to a sub-agent, and compact with a word on what to keep.

### Resources

* Context engineering: [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | [Chroma, Context Rot](https://research.trychroma.com/context-rot) (July 2025, 18 models)
* Roles and templates: [Meta, Llama 3.1 prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_1/) | [llama.cpp, chat templates](https://github.com/ggml-org/llama.cpp/tree/master/models/templates) (Qwen3.5's) | [OpenAI, instruction hierarchy](https://openai.com/index/instruction-hierarchy-challenge) (March 2026) and [the first paper](https://arxiv.org/abs/2404.13208) (April 2024)
* Claude Code: [the context window](https://code.claude.com/docs/en/context-window) (the example session and what survives compaction) | [instructions and memory](https://code.claude.com/docs/en/memory)
* Claude on the web: [system prompts](https://platform.claude.com/docs/en/release-notes/system-prompts) | [memory](https://support.claude.com/articles/11817273) | [RAG for projects](https://support.claude.com/en/articles/11473015)
* Roles in OpenAI's models: [the harmony format](https://developers.openai.com/cookbook/articles/openai-harmony) (gpt-oss)
* Skills: [the specification](https://agentskills.io/specification) | [Claude Code, skills](https://code.claude.com/docs/en/skills) | [SkillsBench](https://arxiv.org/abs/2602.12670) | [Anthropic, Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
