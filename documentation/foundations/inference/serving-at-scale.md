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

# Serving at scale

A provider answers thousands of people with a few GPUs because one GPU runs many conversations at once. On the [Inference](./) map, this page zooms on the "on a server" box; it starts from the two limits of [GPU & memory](gpu-and-memory/#two-limits), where decode leaves most of the cores waiting. The example is Llama 3.1 8B Instruct on one RTX 5090 (32 GB), as a provider would run it for many people.

{% hint style="info" %}
**One trip of the weights, one token for every conversation in the pass.** A server does not run one copy of the model per person: at every pass it puts in the newest token of every conversation it is answering (**batching**). Each conversation keeps its own [KV cache](text-generation/kv-cache.md), so the memory left after the weights sets how many fit. This is not several GPUs computing one token faster: that is a model cut in pieces, at the end of this page.
{% endhint %}

### The map

Requests come in, the router picks a copy of the model, its scheduler fills each pass, the GPU writes one token for each conversation in it, and the tokens go back as they are drawn. Each coloured dashed border is a part that a later section opens.

<figure><img src="../../.gitbook/assets/0.serving-at-scale_ai-serving-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **Requests:** Each person's app sends the whole conversation as text, every time, as on [one conversation, message by message](text-generation/kv-cache.md#one-conversation-message-by-message).
2. **The router:** Once per request, it picks a copy of the model: the least busy, or the one that still holds that conversation's KV cache. Each copy has its own scheduler, GPU and KV caches; the pool of a GPU is shared only by that GPU's conversations, so a conversation sent to another copy is read again from its text.
3. **The scheduler:** On the CPU, next to its GPU. Before every pass, every few milliseconds, it picks what goes in, one slot per conversation: the newest token of every conversation being answered, then pieces of new prompts while room is left (see [continuous batching](serving-at-scale.md#continuous-batching)).
4. **One pass:** The weights come to the cores piece by piece, and each piece serves every token of the pass; each conversation's attention also reads its own rows of the KV cache (see [one pass, many conversations](serving-at-scale.md#one-pass-many-conversations)).
5. **One token each:** The pass ends with scores for every conversation, and the [sampler](text-generation/sampling.md) draws one token for each, with that conversation's settings. Each token then goes two ways at once:
   * **5a, out:** to its person, as soon as it is drawn, on the connection of its own request (streaming): the engine keeps which slot belongs to which request.
   * **5b, back in:** through the scheduler, into the next pass, unless it ends the answer; the finished answers leave and free their slots.
6. **The bill:** The provider counts the tokens in (the prompt) and the tokens out (the answer) of every request (see [the cost of a token](serving-at-scale.md#the-cost-of-a-token)).

Pink marks the catch: when the KV caches fill the memory, a conversation is paused and its rows dropped (see [the shared cache](serving-at-scale.md#the-shared-cache)). The next diagram places the words the page uses.

### One conversation in the server

A server keeps two things for each conversation: a **slot** in each pass while its answer is written, and its rows in the KV cache. The words in teal on the diagram are the ones the rest of the page uses.

<figure><img src="../../.gitbook/assets/1.serving-at-scale_ai-serving-inside_v1.png" alt=""><figcaption></figcaption></figure>

* **A, what the server keeps:** One **slot** is one conversation being answered: it keeps that seat at every pass until its answer ends, then the slot goes to a waiting request. The **batch** is every conversation in the same pass, here 24: as many as people bring, within a limit set on the server (in vLLM, `--max-num-seqs`) and the memory left. One **place** is one token kept, 128 KiB, and the **pool** holds the places of every conversation on this GPU.
* **B, one pass in time:** The tables of layer 1 arrive and serve the 24 lists of the batch, one per conversation, then layer 2, up to layer 32, with that layer's rows of every KV cache: about 0.086 ms a layer for short conversations. The next pass reads every layer again: a pass is never one piece of the weights.

The speeds on this page say whose they are: **per person**, the tokens one person gets each second; **in all**, the tokens the GPU writes each second for everyone together.

### One pass, many conversations

A pass brings all the weights to the cores once, whatever the number of tokens in it. Decode puts one token per conversation in a pass, so a server fills the pass with the newest tokens of many conversations: the same trip then writes one token for each.

<figure><img src="../../.gitbook/assets/2.serving-at-scale_ai-serving-why_v1.png" alt=""><figcaption></figcaption></figure>

* **A, short conversations first:** With 24 conversations, each piece of the weights, once in the chip, serves the 24 lists before the next piece comes, as in a prefill: 2.0 ms of computing fits inside the 2.7 ms trip, so each person still gets 364 tokens per second and the GPU writes 8,740 in all.
* **B, each conversation also brings its KV cache:** Its token adds 0.083 ms of computing (job 2), and each place of its KV cache 128 KiB of reading (job 1): 0.073 ms for 1,000 tokens. With 24 conversations 1,000 tokens long, a pass takes 4.5 ms: each person gets 222 tokens per second instead of 355 alone, the GPU 5,332 in all.
* **C, the two views:** The more conversations in a pass, the more the GPU writes in all and the slower each person goes. Each line stops where its conversations fill the pool: 191 of 1,000 tokens, 23 of 8,000. A provider picks how many to batch, trading its total against each person's speed (throughput and latency).
* **Measured (the orange dots):** On one RTX 5090, Llama 3.1 8B in 16 bits under vLLM went from 87 tokens per second for one request to 5,458 in all for 128, each person at about half the speed; under Ollama, 741 in all for 128.

An engine made for one person, such as llama.cpp or Ollama on a PC, batches too (llama.cpp's server keeps 4 slots by default: 4 conversations at once), but server engines such as vLLM, SGLang and TensorRT-LLM are built for hundreds of conversations at once.

### Continuous batching

Answers have different lengths, and a pass brings all the weights whatever it holds, so a slot left empty is a token lost. **Continuous batching** lets conversations join and leave the batch between passes, instead of waiting for the whole batch to finish.

<figure><img src="../../.gitbook/assets/3.serving-at-scale_ai-serving-continuous_v1.png" alt=""><figcaption></figcaption></figure>

* **A, without (static batching):** Four people start together, and the batch runs until its longest answer ends: the slots of finished answers stay empty, and the requests of p5 to p8 wait. In 10 passes of 4 slots, 24 tokens instead of 40.
* **B, with:** A slot freed at one pass is taken at the next by a waiting request: 40 tokens. This is iteration-level scheduling, introduced by Orca (2022), and what llama.cpp's server (`-cb`, on by default) and vLLM do.
* **C, pass 4 opened:** The scheduler puts in the newest tokens of p1, p3 and p4 first (decode), then p5's prompt in the slot p2 freed (prefill), up to the size of a pass, 512 tokens in llama.cpp.
* **A long prompt:** When p5's prompt is an agent's 30,000 tokens, it is read in pieces of a pass each (chunked prefill): the other conversations slow to a token every 42.6 ms, 23 per second, for 2.5 s, instead of stopping for 2.5 s.

vLLM sets a number of tokens per pass and gives the decodes priority; Sarathi-Serve (2024) showed that reading prompts in pieces avoids these stalls without losing much of the total.

### The shared cache

Every conversation needs its rows of the KV cache in VRAM while it is being answered, one place per token so far. The memory left after the weights is the pool they share, and how it is handed out decides how many conversations fit.

<figure><img src="../../.gitbook/assets/4.serving-at-scale_ai-serving-cache_v1.png" alt=""><figcaption></figcaption></figure>

* **A, the budget:** 32 GB of VRAM minus 4.92 GB of weights and about 2 GB of the engine's own buffers leave about 25 GB, 191,000 places: 191 conversations of 1,000 tokens, 23 of 8,000 or 5 of 32,768.
* **B, reserved or handed out:** Nobody knows how long a conversation will grow. Reserving a whole window for each slot, here 32,768 places, lets the pool run only 5 conversations, even short ones, with most of the room empty; servers that worked this way used only 20 to 38 % of what they reserved. vLLM instead hands out **pages** of 16 places as each conversation grows, wherever one is free, and keeps the list of each conversation's pages, as a computer's memory does (PagedAttention, 2023; vLLM calls them blocks). The same 5 conversations then leave room for about 178 more, and under 4 % is lost.
* **C, after the answer:** The rows stay in the pool while there is room. If the next message comes back to this GPU, only its new tokens are read; if the rows are gone (another GPU, or the room was needed, the conversations idle for the longest going first), the whole text is read again. On Claude's API, cached input is kept 5 minutes after its last use, 1 hour as an option: a message sent the next day is read again in full, with a longer wait before the first word and its input at the full price, $4 per million tokens on Claude Opus 5.5 instead of $0.20.
* **The same beginning, kept once:** When 100 conversations start with the same 1,000-token system prompt, its rows are written once and read by all: 131 MB instead of 13.1 GB.
* **D, when the pool is full:** A conversation needs a new page and none is free: vLLM pauses the conversation that arrived last (first come, first served, whatever its size), drops its rows, and reads its text again when room comes back; its answer then goes on. The free end of a page belongs to its conversation: no other can use it. A window of 128,000 tokens reserves nothing, so the pool fills when many long conversations run at once. It is one reason the app sends the whole conversation with every request ([why the whole text](text-generation/kv-cache.md#one-conversation-message-by-message)).

Batching can also change the scores of a conversation in their last digits, since the same sums are computed in another order: a server may give another text at a fixed seed (see [the seed](text-generation/sampling.md#the-seed)).

### The cost of a token

An hour of a GPU costs the same whatever it writes, so the price of a token is that hour divided by the tokens written in it, in all. Batching is what makes the price low.

<figure><img src="../../.gitbook/assets/5.serving-at-scale_ai-serving-cost_v1.png" alt=""><figcaption></figcaption></figure>

* **A, one hour shared:** At an example price of $0.60 an hour for the card, one person alone at 87 tokens per second costs $1.92 per million tokens. With 128 people at once, each gets 43 tokens per second, but the GPU writes 5,458 in all: $0.031. An API sells Llama 3.1 8B Instruct at $0.05 per million tokens out, a price only many people per GPU can pay for.
* **B, in and out:** A token in rides in a prefill, 512 per pass: 0.083 ms of GPU. A token out is one per conversation per pass: 0.19 ms when 24 conversations 1,000 tokens long share a 4.5-ms pass, 2.8 ms for one person alone.
* **C, the prices:** So providers charge more for tokens out: 2.5 times for Llama 3.1 8B on OpenRouter, 5 times for Claude Opus 5.5 ($4 in, $20 out).
* **Cheaper input and later answers:** Input read from the cache skips the prefill and costs 5 % on Claude Opus 5.5. A Batch API, where answers come back later instead of live, halves both prices: the provider fills its passes when it has room.

The thinking of [reasoning](text-generation/reasoning.md) models is written one token per pass like the answer, and billed as tokens out.

### Speculative decoding

Batching fills the passes when many people share the GPU. When few do, on a PC or at a quiet hour, a pass still carries one token for one conversation, though up to about 33 would take the same 2.7 ms (see [two limits](gpu-and-memory/#two-limits)). Speculative decoding fills it with guesses.

<figure><img src="../../.gitbook/assets/6.serving-at-scale_ai-serving-speculative_v1.png" alt=""><figcaption></figcaption></figure>



* **A, the problem:** One conversation can only put one token in a pass, since each token needs the one before it; 33 and not 512, because past about 33 tokens each one adds its own computing time.
* **B, the 1B does the decode, the 8B checks:** Without guesses, the 8B writes every token itself, one 2.7 ms pass each: the slow part of an answer. Both models read the prompt once (the same prefill, each into its own KV cache, since rows depend on a model's tables). Then the small model, Llama 3.2 1B (the **draft**), writes four tokens as usual in 4 × 0.45 = 1.8 ms, and Llama 3.1 8B reads its last token and the four guesses in one pass, like a small prefill, picking at each place the token after it. A guess is kept while it equals the 8B's pick. At the third, the draft guessed "7" and the 8B picks "9", so "9" replaces it; everything after the wrong "7" is thrown away, the guess "," and the 8B's picks made after "7" and ",". Had all four matched, the pick after "," would have been a fifth token, for free. The same three tokens take 4.5 ms instead of 8.2: this person's answer comes 1.8 times faster.
* **Round after round:** A round stops at the first wrong guess and gives the guesses kept before it plus one token of the 8B, its correction or the free fifth. The next round runs inside the same request, with nothing sent again: the 1B goes on from "9" and guesses "." and the end-of-answer token, then stops, and the 8B checks both in one pass and keeps them. The number of guesses per round is a setting of the engine (4 here, 3 by default in llama.cpp); the rounds have no limit, and each gives at least one token, the 8B's own, so the answer always moves on. The person's app receives " 1889" at once after round 1, then "." after round 2.
* **The same text:** The text is always the big model's; with sampling, a rule keeps the same odds. The paper that introduced it measured 2 to 3 times faster answers on T5-XXL, with identical outputs.
* **C, when it helps:** On a PC or at a quiet hour, the passes are almost empty and the guesses fill them; on a busy server, batching already fills them, and the guesses would take places other conversations could use. It also helps less when the 1B often guesses wrong: a round whose first guess is wrong gives one token in 4.5 ms, against 2.7 ms for the 8B alone.

In llama.cpp, `--spec-draft-model` names the draft model, with 3 guesses by default. Some models carry their own guessing layers instead of a second model (multi-token prediction, MTP), such as DeepSeek-V3 and Mistral 5 Flash and Nano.

### Beyond one GPU

When one GPU is not enough, a provider adds copies of the model, cuts one model in pieces, or puts the two phases on different GPUs; with copies, a router sends each request to one of them.

<figure><img src="../../.gitbook/assets/7.serving-at-scale_ai-serving-beyond_v1.png" alt=""><figcaption></figcaption></figure>

* **Option 1, copies:** Each copy holds the whole model on its GPU, with its own scheduler and KV caches, and answers its own conversations; nothing passes between them.
* **Option 2, one model cut in pieces:** Llama 3.1 405B needs about 405 GB in 8 bits, more than any one GPU. Each table can be cut across the 8 H100s of one server (2a, tensor parallelism: every GPU reads an eighth of every table, and the pieces of each layer's result are put together over NVLink; vLLM, `--tensor-parallel-size 8`); the layers can be split between machines (2b, pipeline parallelism: each pass goes on from one machine to the next); the experts of a [mixture of experts](../model/inside-a-model/mixture-of-experts.md) can be spread over GPUs (2c); and the KV cache of one long window can be spread by places (2d, context parallelism), which is how a window of hundreds of thousands of tokens fits.
* **Option 3, prefill and decode apart (disaggregated serving):** Prompts are read on GPUs where the cores set the time, then their KV rows are sent over the network to GPUs that write the answers, where the memory sets the time. Long prompts no longer slow the answers being written. NVIDIA's Dynamo (2025) works this way, and AWS's Trainium3SR (2026) sends the decode to an SRAM chip of its own ([prefill and decode](text-generation/#prefill-and-decode)).
* **The three combine:** each copy of option 1 can itself be a model cut in pieces, or a prefill group and a decode group.
* **B, the router at work (option 1):** For each request, one after the other even in the same millisecond, it sends the request to a copy that still holds rows of that conversation (its earlier messages) or of a beginning it shares with other conversations (the same system prompt), so less is read again; otherwise to the least busy copy. A minute later, p1's next message goes back to the copy that holds her rows. The router does not group requests by length: each copy's scheduler puts the request in its next pass and batches whatever it is answering.

The chips, servers and data centers themselves are for **AI chips** and **Data centers**; using a provider's API is for **Use an API**.

### Resources

* Papers: [Orca, Yu et al. 2022](https://www.usenix.org/conference/osdi22/presentation/yu) (iteration-level scheduling) | [vLLM and PagedAttention, Kwon et al. 2023](https://arxiv.org/abs/2309.06180) (20.4 to 38.2 % used before; under 4 % lost; the latest requests preempted first) | [Sarathi-Serve, Agrawal et al. 2024](https://www.usenix.org/conference/osdi24/presentation/agrawal) (chunked prefill, stall-free batching) | [Speculative decoding, Leviathan et al. 2023](https://arxiv.org/abs/2211.17192) (2 to 3 times, identical outputs)
* Engines: [llama.cpp server options](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) (`-np`, `-cb`, `--spec-draft-model`) | [vLLM, optimization and tuning](https://docs.vllm.ai/configuration/optimization.html) (chunked prefill, preemption by recompute, parallelism) | [vLLM, automatic prefix caching](https://docs.vllm.ai/en/v0.8.4/design/v1/prefix_caching.html) (freed blocks kept, reclaimed least recently used first) | [vLLM, context parallel deployment](https://docs.vllm.ai/en/v0.32.0/serving/context_parallel_deployment/) and [decode context parallelism](https://vllm.ai/blog/2026-08-07-decode-context-parallelism) (2026) | [vLLM, Llama 3.1 support](https://vllm.ai/blog/2024-07-23-llama31) (405B in FP8 on 8 H100s; pipeline parallelism across machines) | [MarkTechPost, Mistral 5 Flash and Nano](https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/) (MTP trained from scratch, 3-token MTP speculative decoding) | [DeepSeek-V3 technical report](https://arxiv.org/abs/2412.19437) (MTP) | [vLLM, engine arguments](https://docs.vllm.ai/en/v0.4.1/models/engine_args.html) (`--max-num-seqs`; KV blocks of 16 tokens by default) | [NVIDIA, disaggregated serving](https://www.nvidia.com/en-gb/glossary/disaggregated-serving) and [Dynamo](https://developer.nvidia.com/blog/introducing-nvidia-dynamo-a-low-latency-distributed-inference-framework-for-scaling-reasoning-ai-models)
* Measures: [allenjwchen, Llama 3.1 8B on one RTX 5090, 1 to 128 concurrent requests](https://forums.developer.nvidia.com/t/why-nim-llama-3-1-8b-on-one-rtx-5090-from-1-to-128-concurrent-requests/384818) (NVIDIA developer forum, Oct 2026)
* Prices: [Anthropic, pricing](https://platform.claude.com/docs/en/about-claude/pricing) (Claude Opus 5.5; cache hits; Batch API) | [Anthropic, prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) (5 minutes, refreshed at each use; 1 hour as an option) | [OpenRouter, Llama 3.1 8B Instruct](https://openrouter.ai/meta-llama/llama-3.1-8b-instruct) (prices by provider)
