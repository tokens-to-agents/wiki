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

# Multi-agent

This page opens the **Multi-agent** box of the [Agents](./) map: how one agent gives parts of its work to others. It follows one question, "Where should we hold the team meeting of 18 March: Lyon, Lille or Nantes?", asked to one agent alone, then to the same agent with three helpers.

{% hint style="info" %}
**A sub-agent is an agent that another agent starts, with a tool call.** It has its own context and its own loop, and only its last text comes back. What is shared out is not only the work, it is also the context: each agent reads only its part.

**One thing, several names:** lead = orchestrator = main agent, the one that you talk to. Sub-agent = worker. Task = the prompt of the sub-agent. Report = summary = result of the tool call. Context = context window. This page uses the first name of each.
{% endhint %}

### Why several agents

An agent that searches a lot fills its context with pages that it needs only once. The diagram gives the same question to one agent, then to a lead with three sub-agents.

<figure><img src="../../.gitbook/assets/0.multi-agent_ai-multi-why_v1.png" alt=""><figcaption></figcaption></figure>

* **One agent alone:** It looks at one city after the other, for 13 minutes. All the web pages stay in its context, 93,000 tokens in this example, and are read again at each run.
* **With sub-agents:** The lead gets your question (**1**) and writes three tool calls, one for each city, with a task in each (**2**). The harness opens three new contexts and copies one task into each. The sub-agents work at the same time, each in its own loop (**3**). The harness copies their reports into the context of the lead (**4**), which answers you (**5**).
* **The gain:** Time, since only the slowest search counts, 6 minutes. And a short context for the lead, 9,110 tokens, which a model uses more reliably than a long one (see [As the context grows](context-and-prompt.md#as-the-context-grows)).
* **The price:** More tokens in all. The difference is small in this example, because the searches are the same. On real tasks, the agents also search the same things twice and explain their work to each other: Anthropic measured [3 to 10 times more tokens](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) than one agent for the same task.
* **What it does not solve:** Each sub-agent has a window with a limit too, and its report must be short. What is left out of the report is lost for the lead.

**Where it comes from:** The idea is older than this problem. Systems of several agents were studied [from the 1980s](https://arxiv.org/abs/2505.21298). In 2023, the first ones made with language models gave a role to each agent, as in a company: [MetaGPT](https://arxiv.org/abs/2308.00352) had a product manager, an architect and an engineer. Today's coding agents use them above all to keep the context of the lead short.

### What to share out

This section opens sub-agent 1, the one that looks at Lyon. All that follows comes from one fact: it sees only its own part.

<figure><img src="../../.gitbook/assets/1.multi-agent_ai-multi-share_v1.png" alt=""><figcaption></figcaption></figure>

* **What it has:** Its own instructions and tools, written by the maker of the app or by you in a file, and the task, written by the model of the lead. In [Claude Code](https://code.claude.com/docs/en/sub-agents), it also has the `CLAUDE.md` of the project (the sub-agents made for searching do without it). The lead chooses a sub-agent from its description, or starts a general one. If you ask, it can write the file of a new one.
* **What it does not have:** Your conversation with the lead, what the lead has read, and what the other sub-agents find. It reads "with a lift" in its task, never "One of us uses a wheelchair". The exception is a **fork**, a sub-agent that starts with a copy of the whole conversation.
* **The task must say everything that matters:** Usually it does, because the lead has read the whole conversation: you spoke of a wheelchair, so it asks for a lift. But it can forget, and then the sub-agent finds a room on the third floor without a lift. Anthropic [tells of a lead](https://www.anthropic.com/engineering/multi-agent-research-system) that wrote only "research the semiconductor shortage": two sub-agents did the same work.
* **When a step needs the result of another one, one after the other:** To compare three cities, no search needs the result of another one, so all three run at the same time. The day of the trains depends on the day of the room: at the same time, one sub-agent moves the room to 25 March while the other buys the tickets for 18 March. The trains must wait.
* **Who does the steps:** The simplest is one agent for both, the lead or one sub-agent. Two sub-agents in a row also work: the lead copies the result of the first into the task of the second. Agents of a team can write to each other, but the second step still waits for the first, so no time is won.
* **To write one long text or one program,** the same problem comes back: two agents that write one half each, at the same time, can contradict each other. Cognition, the maker of the coding agent Devin, [warned about it](https://cognition.ai/blog/dont-build-multi-agents) in June 2025.
* **What was measured:** [Google Research](https://arxiv.org/abs/2512.08296) compared one agent with four ways to organise several (December 2025). With a lead, the analysis of a company's accounts was 81 % better. In a task taken from the game Minecraft, where the agents make an object move after move, every way was worse, by 39 to 70 %. When one agent alone already succeeds about 45 times in 100, adding agents tended to bring nothing.
* **How many:** Anthropic tells its lead to work alone for one fact, to start 2 to 4 sub-agents for a comparison, and more than 10 for a large search.

Claude Code decides alone to start a sub-agent, or does it when you ask. The sub-agents work in the background by default, so you can go on talking to the lead. [Codex](https://developers.openai.com/codex/subagents) starts them when you ask, or when your instructions say so.

### Other ways to work together

A lead with its sub-agents is one of four ways to make agents work together.

<figure><img src="../../.gitbook/assets/2.multi-agent_ai-multi-ways_v1.png" alt=""><figcaption></figcaption></figure>

* **Option 1, a lead and its sub-agents:** The lead starts them, gets their reports and answers you.
* **Option 2, a team:** The agents also write to each other and share a list of tasks. Claude Code has [agent teams](https://code.claude.com/docs/en/agent-teams), experimental and off by default in December 2026. A task of the list can wait for another one. The border with option 1 is thin: sub-agents that have a name [can also write to each other](https://code.claude.com/docs/en/features-overview). A team costs more tokens, and two agents can change the same file.
* **Option 3, a handoff (= a transfer):** A first agent sorts the requests, then passes the whole conversation to an agent made for this subject, for example refunds. This specialist now answers you, as when a call is transferred. The [Agents SDK](https://openai.github.io/openai-agents-python/handoffs/) of OpenAI does it with a tool call.
* **Option 4, an agent that you do not control:** Your agent asks the agent of another company. You did not start it, you do not see its instructions, and it can refuse. **A2A** (Agent2Agent) is the open protocol for this: each agent publishes an **agent card**, a small public file that says who it is, what it can do and where to write to it. Google published A2A in April 2025, and it [joined the Agentic AI Foundation](https://aaif.io/blog/a2a-joins-aaif) in August 2026. [MCP](tool-use/mcp.md) plugs tools into an agent; A2A lets two agents talk (see **Protocols**).

**The checker (= verifier):** When its work is done, here an invitation to the team, the agent calls a sub-agent to check it. You ask for it in advance: in your message (for this time), or in a file of instructions such as `CLAUDE.md` (for every time). From this, the agent writes the task of the sub-agent. The sub-agent reads only the invitation and the booking of the room, not the long conversation that led to the error. You do not have to list all the errors: say what to compare the work with (a booking, your question, the sources). With only "check my work", it can look at one line and answer that all is right. To check a sum, or that a link opens, no sub-agent is needed: the agent runs a small program (a script), which is surer and cheaper than a model.

**What is not multi-agent:** The experts of a [mixture of experts](../model/inside-a-model/mixture-of-experts.md) are tables inside one model. The thinking of a model is a draft in the same context (see [Not an agent](../inference/text-generation/reasoning.md#not-an-agent)). A role ("You are a lawyer") or a [skill](context-and-prompt.md#what-a-skill-is) is more text in the same context.

A report is also text that the lead reads and can obey. If a web page has deceived a sub-agent, its report can carry the order to the lead (see [Agent security](agent-security.md)).

### Resources

* When to use several agents: [Anthropic, how we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (June 2025) and [when to use them](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) | [Cognition, Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) (June 2025)
* What was measured: [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (Google Research, December 2025) and [its summary](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) | [Plancraft](https://arxiv.org/abs/2412.21033) (the Minecraft tasks)
* In the apps (checked in December 2026): [Claude Code, sub-agents](https://code.claude.com/docs/en/sub-agents) and [agent teams](https://code.claude.com/docs/en/agent-teams) | [Codex, subagents](https://developers.openai.com/codex/subagents) | [OpenAI, handoffs](https://openai.github.io/openai-agents-python/handoffs/)
* Between companies: [A2A joins the Agentic AI Foundation](https://aaif.io/blog/a2a-joins-aaif) (August 2026)
* The history: [Large Language Models Miss the Multi-Agent Mark](https://arxiv.org/abs/2505.21298) (May 2025) | [MetaGPT](https://arxiv.org/abs/2308.00352) (August 2023)
