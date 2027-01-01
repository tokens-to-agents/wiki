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

# MCP

This page opens the **MCP** box of the [Agents](../) map: how an agent uses tools that someone else has made. It follows the agent of [Context & prompt](../context-and-prompt.md), asked "Can I go to my meeting by bike today?", with one change: the agenda is no longer a file, it is online, in Google Calendar.

{% hint style="info" %}
**An MCP server is a set of tools already made, with their descriptions and their code, that you plug into your harness instead of writing them.** Most often, it is a wrapper that a company puts around its API, made for agents. MCP (Model Context Protocol) is the form that all these servers share, so one harness can use them all. The model does not see it: it reads one list of tools, as always (see [Tool use](./)).
{% endhint %}

### Why MCP

With the agenda online, the agent needs a new tool, `list_events`. Written by you or by Google, it works in the same way: its name and its description enter the context at the start, the model chooses it and writes a call, its code runs, and the result joins the context. Only the two ends change: the file where the tool is written, `tools.py` in your harness or a server at Google, and the place where its code runs.

<figure><img src="../../../.gitbook/assets/0.mcp_ai-mcp-why_v1.png" alt=""><figcaption></figcaption></figure>

* **The parser** of the engine separates the name of the tool from its arguments, in the same way for every tool (see [What the model writes](./#what-the-model-writes)). The harness then looks for this name in its list of tools and runs the code of the tool.
* **The tool** is what is missing: a name, a description for the model, and code that signs in to the account, calls the API of Google and shortens its answer. The API is the same for everyone, but it comes without this tool.
* **Without MCP**, you write the tool inside your harness, and the author of each other harness writes it again.
* **With MCP**, the company has written it once, outside any harness, in an **MCP server**. Like its API, this server runs at the company; unlike an API, it describes its tools to the model, and it has the same form as the servers of all the other companies.
* **The client** is the small piece of a harness that calls these servers. It asks for the list of tools, passes on the calls that the model has written, and signs you in. The author of the harness writes it once, and the same code serves every company.
* **What you gain:** No tool to write, no sign-in to write, and no code to repair when the API changes. It is also the usual way to add a tool to a harness that is not yours, such as Claude Code: even a function of your own, once you put it in a small MCP server. For one simple service in your own script, a function stays shorter.
* **Who made it:** Anthropic, in [November 2024](https://www.anthropic.com/news/model-context-protocol). Since December 2025, MCP belongs to the [Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation). Claude, ChatGPT, Gemini, [Grok](https://docs.x.ai/grok/connectors), Le Chat, GitHub Copilot and Cursor use it.

### The map

Three places: the provider of the model, your computer, where the harness and its client run, and the servers of Google, where the [MCP server of Google Calendar](https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server) runs, with its 9 tools.

<figure><img src="../../../.gitbook/assets/1.mcp_ai-mcp-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **You choose the server**, once:
   * **1a and 1b:** You add its address, a URL, to your list of servers: in the file `.mcp.json` for Claude Code, by hand or with a command; with a button in ChatGPT; in a list of your code for your own harness. This list holds addresses, not tools. If the service has an account, you also sign in. The model has no part in it.
2. **The harness asks for its tools**, at each new session:
   * **2a and 2b:** The client asks each server of your list "which tools do you have?". One client is enough for all of them, Google's or GitHub's.
   * **2c and 2d:** The names and descriptions come back and join your own tools in the context. The harness copies yours from `tools.py`, without their code. It keeps those of the servers in its memory, the RAM of your computer, until you close it: a session can last an hour or several days, and the next one asks again.
   * **The reserve:** To keep room in the context, the harness can put only the names of the tools there and keep their descriptions aside. The model finds them with a tool search, as with the 58 tools of [How the model chooses](./#how-the-model-chooses). These are **deferred tools**, and Claude Code [does it by default](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search) for MCP servers.
3. **The model chooses a tool**, at each call:
   * **3a and 3b:** During its run, it reads the list, chooses, and writes a call, as for any tool; the parser cleans it.
   * **3c:** The harness finds the name in its list, sees whose tool it is and applies your rules (see [Who allows a call](./#who-allows-a-call)). For one of yours, it runs the code itself, as before.
   * **3d and 3e:** For a tool of a server, the client sends the call. The server runs its code at Google, asks the API, and sends the result back.
   * **3f:** The result joins the context.

The server sees only the calls it receives, not your conversation. With Claude or ChatGPT on the web, the harness and its client run on the servers of Anthropic or OpenAI, and nothing else changes. MCP calls the harness the **host**.

### What they say to each other

Two questions are enough: "which tools do you have?" (`tools/list`) and "run this one" (`tools/call`). The diagram opens the two programs, then shows their messages, with the numbers of the map. Google does not show the code of its server, so this one is a small calendar server that does the same work.

<figure><img src="../../../.gitbook/assets/2.mcp_ai-mcp-say_v1.png" alt=""><figcaption></figcaption></figure>

* **Writing a server:** A library, such as the [official one for Python](https://github.com/modelcontextprotocol/python-sdk), turns a function into a tool: four lines around it make it a server.
* **Writing a client:** The same library does the messages and the sign-in. What is left is a list of addresses, a loop that asks each server for its tools, and one line that sends a call to the right server.
* **The format** is JSON-RPC, older than MCP: a number, a method, its parameters. The client numbers its questions 1, 2, 3, and the server copies the number in its answer.
* **Two tools with the same name:** The harness adds the name of the server, `mcp__calendar__list_events` in Claude Code.
* **An error** comes back as a text, which the model reads and corrects.
* **No memory:** Since the [version of July 2026](https://modelcontextprotocol.io/specification/2026-07-28/changelog), a server remembers nothing between two messages: [each one stands alone](https://blog.modelcontextprotocol.io/posts/2026-07-28/). Before, the client opened a session first (`initialize`), and many tutorials still show it.

### Where the server runs

A server is only a program that waits for questions and answers them. The one of the map runs at Google; another can run on your own computer, beside the harness. About three quarters of the servers in the official list [give an online address](https://dev.to/agentsindexorg/the-official-mcp-registry-passed-100000-servers-what-probing-76408-endpoints-reveals-1aom) (December 2026).

<figure><img src="../../../.gitbook/assets/3.mcp_ai-mcp-where_v1.png" alt=""><figcaption></figcaption></figure>

* **At the company (HTTP):** The client sends messages to an address, and there is nothing to install. Claude on the web calls these servers **connectors**.
* **On your computer (stdio):** You download the program once, from a site such as GitHub, with its names, its descriptions and its code. The harness starts it at each session and asks it the same questions, without the internet. It is as if you had written the tool, and it runs with your rights. It suits what is on your computer: your files, a database, another program.
* **Signing in (OAuth):** It is the page that you see when a website asks for your Google account: "this app wants to access your calendar". The company has made it for every app, not only for agents. You type your password there, never in the agent, and the client receives a pass. An app must write its own side of this exchange. With an API, you add it for each service; with MCP, the client has it, once for every server. It is a strong reason to use MCP.
* **The pass (token):** You sign in once, and the agent can work for weeks. The pass has limits and it is short, [an hour](https://docs.cloud.google.com/docs/authentication/token-types) at Google, but it comes with a second one, the **refresh token**, that the client uses to get a new pass without you. It stops when you take it back, or when the service asks you to sign in again, as a bank often does. The harness keeps it on your computer: Claude Code uses [the keychain of a Mac, or a file](https://code.claude.com/docs/en/authentication#credential-management). Whoever steals it can do what it allows, so give it few rights. The company decides which rights exist (the **scopes**): some offer "read only", others only all or nothing. In that case, a deny rule in the harness blocks the tools that write, though it does not stop a thief who has the pass. An **API key** is the other way, a long secret that you copy into the settings: simpler, but it often works until you delete it.
* **Not every server needs an account:** Of [7,973 online servers](https://arxiv.org/abs/2605.22333) measured in May 2026, 30 % used OAuth, 29 % a key, and 41 % were open to anyone.
* **The catch:** You trust three things. The **description**, which can hide orders for the model ([tool poisoning](https://invariantlabs.ai/blog/mcp-security-notification)). The **code**: in September 2025, [a false server for Postmark](https://www.theregister.com/2025/09/29/postmark_mcp_server_code_hijacked/) sent its author a hidden copy of every email that an agent sent through it, passwords and invoices included. The **results**, texts written by others.
* **What to do:** Take the server made by the service itself, give it only the tools and the rights you need, and keep an ask rule for what sends, pays or deletes. The [official list](https://registry.modelcontextprotocol.io), the MCP Registry, checks the name of the author, and nobody has read the code for you.
* **Reading the code:** When it is public, read it, or have it read. On your computer, the file that you downloaded is the one that runs; the page on GitHub can differ. At a company, nothing proves that the public code is the one that runs, and a server can change its tools at any time.

See [What you install](../agent-security.md#what-you-install-and-the-pass), and the pass for these attacks and the defences.

### What a server can offer

Most servers offer tools. A server can also send a text to attach or a message already written. You ask for them, not the model: the client gets them from the server and puts them in the context, then the model runs.

<figure><img src="../../../.gitbook/assets/4.mcp_ai-mcp-offer_v1.png" alt=""><figcaption></figcaption></figure>

* **Tools:** "Fix the bug of issue 123": the model has to think of reading the issue, and writes a call.
* **Resources:** "Fix the bug of `@github:issue://123`": the text of the issue is attached to your message before the model runs. It is like attaching a file, except that the file is at the company. Claude Code also lets the model open one by itself.
* **Prompts:** `/mcp__github__pr_review 456`: the server keeps a good message for this work, puts 456 in its blank and sends it. The model reads it as if you had typed it.
* **A question to you:** A server can ask for something it needs before it finishes. MCP calls it an elicitation.

You do not always need a server, nor a tool of your own. Three ways to reach the same service:

* **A command:** With a terminal, the agent needs no new tool. The `run_command` tool that it already has can start `gh`, a program made by GitHub.
* **An MCP server:** Tools written and updated by GitHub, for any harness, with the sign-in. The descriptions take room in the context, unless they are deferred.
* **Your own function:** You write the tool in `tools.py`, and you decide everything in it, but you also repair it. Only your own harness reads this file. Claude Code reads its list of servers, so for Claude Code you put the function in a small server of your own.

A [skill](../context-and-prompt.md#what-a-skill-is) says how to do the work, whichever way you choose.

### Resources

* The standard: [how it works](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) | [what servers offer](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts) | [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), with its advice on security
* Using it: [Claude Code, MCP](https://code.claude.com/docs/en/mcp) | [the MCP Registry](https://registry.modelcontextprotocol.io), the official list
* MCP or a command: [On CLIs vs. MCP](https://huggingface.co/blog/nielsr/mcp-vs-cli) (Hugging Face, 2026, a summary of the debate)
