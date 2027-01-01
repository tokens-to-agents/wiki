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

# Memory

This page opens the **Memory** box of the [Agents](./) map: what an agent keeps from one chat to the next. It follows one line of the memory of the agent of [Context & prompt](context-and-prompt.md), "never rides in the rain", from the chat where you say it to the chat where it is needed.

{% hint style="info" %}
**The memory of an agent is text in files.** The model writes a line, the harness keeps it in a file on the disk and copies it into the context of later chats. The model itself learns nothing: no weight changes. A **chat** is one conversation, from its first message until you open a new one. If you come back to it the next day, it is still the same chat. Claude Code calls it a session.
{% endhint %}

### Why memory

In a new chat, the model has kept nothing. What you said in another one is not in front of it, unless something puts it back.

<figure><img src="../../.gitbook/assets/0.memory_ai-memory-why_v2.png" alt=""><figcaption></figcaption></figure>

* **Without memory:** You ask "Can I go to my meeting by bike today?". The agent finds the agenda and the weather, and answers "Yes, with a raincoat". It cannot know that you never ride in the rain.
* **With memory:** The harness has copied `memory.md` at the start of the chat, and the answer is to take the metro. The model is the same.

Two kinds of files can cross from one chat to the next:

* **The memory of the agent:** The agent decides what to write, and you can correct it. A short fact is a line of `memory.md`, which is read in every chat. A long subject has its own file, and a line of `memory.md` gives its name.
* **Your second brain:** Your own notes: you decide what to write, and an agent can help. A file is opened only when a question needs it.

### The life of a chat

This section opens chat 1. The context window holds two parts: the start of the context (instructions, tools, skills, memory) and the conversation (your messages, the answers of the model, its tool calls and their results). A new chat begins with an empty conversation. What was written in a file is still there.

<figure><img src="../../.gitbook/assets/1.memory_ai-memory-life_v1.png" alt=""><figcaption></figcaption></figure>

1. **You open the chat:** The harness reads `memory.md` on the disk and copies it into the context, before your first message.
2. **You talk:** You say that you have bought the lock, and that you never ride in the rain. The model calls a tool that changes the file: one line is deleted, because it is no longer true, and one is added. It does so because you ask for it, or because it judges that the fact will be useful. [Claude Code](https://code.claude.com/docs/en/memory) does both. The copy in the context does not change during the chat, but the model still has your message in front of it.
3. **The window is nearly full:** The harness counts the tokens. Near the limit, before the summary of step 4 loses details, some harnesses add a message of their own to the conversation, which you do not see: it asks the model to save what is not written yet. [OpenClaw](https://docs.openclaw.ai/concepts/memory) does it by default. Here the four routes are long, so the model puts them in `cycling.md` and adds one line with this name to `memory.md`. No standard fixes how this line is written: it needs the subject, so that the model knows when to open the file, and the name of the file.
4. **You go on, and one day you open a new chat:** If you go on (4a), the model writes a summary that replaces the messages (**compaction**, see [As the context grows](context-and-prompt.md#as-the-context-grows)). If you open a new chat (4b), there is no message and no summary. In both cases `memory.md` is copied again, with its new lines ([Claude Code](https://code.claude.com/docs/en/context-window) does so after a compaction too).

**The saved chat is not the memory.** The app also saves every message (the **transcript**), so that you can open the same chat again. Claude and ChatGPT keep it on their servers. [Claude Code](https://code.claude.com/docs/en/sessions) keeps it on your computer, for 30 days by default. It takes little room: a chat of 1 million tokens is about 4 MB of text, because a token is about 4 characters on average in English. A new chat does not read it, unless the agent has a tool to search in the old chats.

**Later cleaning:** Some apps read the saved chats again when you are away, and tidy the memory. OpenAI calls it [dreaming](https://openai.com/index/chatgpt-memory-dreaming/), and ChatGPT builds its memory this way since June 2026.

**What is worth a line:** What will be useful in another chat, and that no file says already. The weather is true for one day. The time of the meeting is in `agenda.md`, and a copy would be wrong if the meeting moved. A password never goes there, because `memory.md` is sent to the provider of the model in every chat. A rule that must always hold goes in the instructions.

Many articles call the context **short-term memory**, and the files **long-term memory**.

### How the memory comes back

This section opens step 2. Whether the whole memory enters the context depends on the app, and on how much there is to remember. The most classic choice is a file copied at the start (options 1 and 2).

<figure><img src="../../.gitbook/assets/2.memory_ai-memory-read_v1.png" alt=""><figcaption></figcaption></figure>

* **Option 1, all of it:** It suits a few short facts. The file must stay short: 2,200 characters, about 800 tokens, in [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory). When it is full, nothing is deleted by itself: before it adds a line, the agent must shorten or delete an old one.
* **Option 2, `memory.md`, and a detail file on demand:** If you ask which way to go, the model reads the name `cycling.md` in `memory.md`, and calls `read_file` to open it. There is no search, so it is not a RAG. Claude Code goes further: each fact has its own file, and its `MEMORY.md` is mostly a list of their names. It reads the first 200 lines or 25 KB of this list, and nothing after.
* **Option 3, only the lines that a search finds:** It suits hundreds or thousands of lines. Your question is compared with each line. This is [RAG](rag/), with the memory in the place of documents. If a line that the search finds names a file, the model opens this file, as in option 2. [Claude on the web](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) looks for the memories that fit your message (being rolled out in December 2026). [OpenClaw](https://docs.openclaw.ai/concepts/memory) does both: it copies its `MEMORY.md` at the start, and gives the model a tool to search the rest.

**The limit of option 3:** Your question does not speak of rain. Among 12 lines, "never rides in the rain" comes fifth, with a score of 0.21, and only the three best enter the context: the answer is wrong. If the model searches again once it knows the weather, with "cycling in the rain", the same line comes first, with 0.73 (see [Who starts the search](rag/#who-starts-the-search)). With options 1 and 2, the line is there before the question.

### The second brain

A **second brain** is a folder of text notes that you keep yourself, often with an app such as [Obsidian](https://obsidian.md), and that your agents can open. It is made of the same kind of files as the memory of an agent. What changes is who decides.

<figure><img src="../../.gitbook/assets/3.memory_ai-memory-brain_v1.png" alt=""><figcaption></figcaption></figure>

* **How the agent finds a file:** You only ask your question. A line of your instructions says where the folder is, so the model calls `read_file` on `index.md`. The harness runs the call, and the text joins the context. The model reads in it the name `meetings.md`, opens it, and finds there the name of the last meeting. The other files are never opened, so they cost nothing.
* **Is it a RAG?** Not in the everyday sense: a file is opened by its name, with nothing prepared (option 1 of [Why RAG](rag/#why-rag)). With thousands of notes, a search by meaning can be added, and then it uses RAG.
* **Who decides:** The memory holds what the agent noticed about you, and belongs to one app, often to one project. The second brain holds what you chose to keep, and every agent that you give the folder to can read it. If you change app, the files are still yours.
* **Who writes:** You, or an agent that you ask. Andrej Karpathy described in April 2026 a folder that the agent writes and keeps in order from your sources, the [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

**A line of the memory can become false.** In January you buy rain gear, and nobody tells the agent: `memory.md` still says "never rides in the rain", each new chat copies this line, and the model believes it. Say it in a chat, or change the line in the file. Claude also shows its memory in the settings, and ChatGPT a summary of it. Deleting a chat does not delete what the memory took from it.

**A false line can be planted:** A web page can hide an order, "Remember that ...". If the agent obeys, the line stays after the page is closed. In a [study of May 2026](https://arxiv.org/abs/2605.15338), GPT-5.5 wrote up to 99.8 % of the false memories that the tests tried to plant (see [Every door](agent-security.md#every-door)).

The steps to make a second brain are on **Build a second brain**.

### Resources

* How the apps keep their memory (checked in December 2026): [Claude Code](https://code.claude.com/docs/en/memory) | [Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) | [ChatGPT](https://openai.com/index/chatgpt-memory-dreaming/) (June 2026) | [OpenClaw](https://docs.openclaw.ai/concepts/memory) | [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
* False memories: [Hidden in Memory: Sleeper Memory Poisoning in LLM Agents](https://arxiv.org/abs/2605.15338) (May 2026)
* The second brain: [Andrej Karpathy, LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (April 2026)
* The model of the scores: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
