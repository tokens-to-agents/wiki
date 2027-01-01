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

# Reasoning

A **reasoning model** writes **thinking tokens**, its working, before its answer, in the same loop as every other token. On the [Text generation](./#the-map) map, this page zooms on the loop, steps 4 to 8 (4c on the [Inference](../) map), for such a model. The example is Qwen3.5-9B, an open-weight model from Alibaba (March 2026) that thinks by default, run by [llama.cpp](https://github.com/ggml-org/llama.cpp)'s server on an RTX 5090 and asked "What is 237 × 486? Write the number only."

{% hint style="info" %}
**Thinking is text the model writes for itself, before the answer.** The same loop, weights and sampler write it, one token per turn; it fills [the context window](./#the-context-window) and is billed like the answer. Nothing outside the model runs while it thinks: without tools, a reasoning model is not an [agent](../../overview.md#the-map).
{% endhint %}

### The map

The same question, sent twice to the same model, with thinking off and with thinking on, its default. Each coloured dashed border is a part that a later section opens.

<figure><img src="../../../.gitbook/assets/0.reasoning_ai-reasoning-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **The template:** The engine wraps your message in the markers of the chat template, the conversation format the model was trained with. Its last tokens open a **thinking block**, the text between `<think>` and `</think>`, or write it empty and already closed. Your 17 tokens are the same in both (see [Tokens](tokens.md)).
2. **The loop:** Both answers come out of the loop of [Text generation](./): one pass of the model per turn, then the [sampler](sampling.md) picks a token, written at the next place of the window. Thinking on, the first tokens are the model's working.
3. **The window:** Thinking on, 164 thinking tokens come first (shortened here), then `</think>`, which closes the block, then the answer, whose 7 tokens copy the digits of a line of the thinking: attention finds them in the window. Thinking off, the model answers at once and gets a digit wrong, an example of what measured tests show (see [What the thinking holds](reasoning.md#what-the-thinking-holds)).
4. **The counts:** Thinking on writes 174 tokens where thinking off writes 8: 174 turns of the loop instead of 8, and 200 places of the window instead of 36.
5. **The next message:** The app sends the whole conversation again. Qwen3.5's template keeps the earlier answer and leaves its thinking out: the 164 tokens were in the window for that answer only.

A model learns to write this block in post-training, where its long attempts are rewarded when their final answer is right (see [reinforcement learning on checkable answers](../../model/how-a-model-learns.md#reinforcement-learning-on-checkable-answers)). OpenAI's o1 was the first such model, in September 2024 (see [History › Reasoning & agents](../../../history/overview/reasoning-and-agents-2024-today.md#thinking-before-answering)).

### Thinking on or off

Qwen3.5 has one set of weights for both modes: the switch is in the chat template, which writes the last tokens of the prompt. The diagram zooms on the end of the prompt and on your next message, steps 1 and 5 of the map.

<figure><img src="../../../.gitbook/assets/1.reasoning_ai-reasoning-switch_v1.png" alt=""><figcaption></figcaption></figure>

* **A, the switch:** Thinking on, the template ends the prompt with `<think>` (248068), so the block is open and the model's first tokens are thinking, until it writes `</think>` (248069) itself. Thinking off, the template writes `<think>`, a blank line and `</think>`: the block is empty and closed, and the first token the model writes is the answer. In llama.cpp the switch is `--reasoning off` for the whole server, or `"chat_template_kwargs": {"enable_thinking": false}` in one request; the file and its weights do not change.
* **A, why the model follows it:** In post-training, the examples with thinking had the shape `<think>`, steps, `</think>`, answer, and those without kept an empty block before the answer. Qwen's report on Qwen3 describes this training of both modes in one model; after an empty block, the model has learned that the answer starts.
* **B, where the thinking goes:** llama.cpp's server cuts the text at `</think>` and returns the thinking in its own field, `reasoning_content`, so the app can show it folded and keep the answer alone as the reply. At your next message, Qwen3.5's template keeps the answers of earlier messages, not their thinking: answer 1 moves from places 194–200 to 26–32, so the window differs from place 26 on, and the engine computes everything after it again, answer 1 included (see [one conversation, message by message](kv-cache.md#one-conversation-message-by-message)). Thinking off does the same, since earlier answers are written without any block.

Closed APIs return a summary or nothing: OpenAI shows an optional summary of the reasoning, and Anthropic a summary of Claude's thinking, billed in full. Other models keep the thinking in the conversation: current Claude models use the thinking blocks that the app sends back, billed as input tokens. Models trained to think only, such as DeepSeek-R1, have no switch; gpt-oss writes its thinking in a part of its answer named the analysis channel.

### What the thinking holds

One pass through the model is a fixed number of steps: the 32 layers, once. Thinking gives a problem more passes, and writes each intermediate result where every later pass can read it. The diagram zooms on the thinking tokens of the map.

<figure><img src="../../../.gitbook/assets/2.reasoning_ai-reasoning-holds_v1.png" alt=""><figcaption></figcaption></figure>

* **A, thinking off:** The model writes the answer left to right, one pass per digit, while a written sum runs right to left, carry by carry. Its 4th digit, the hundreds, needs the three products and the carry of 8 + 9 + 4 = 21, all inside one pass with nothing written to read; here the model wrote 2, the carry, instead of 1. One pass holds what training stored, digit facts and the rough size of a product, not a chain of dependent steps. Measured on GPT-4 in 2023, which has no thinking mode, answers written at once were right for 59 % of 3-digit products, and 92 % when solved examples in the prompt led it to write the partial products first: writing the steps helps even without a thinking mode.
* **B, thinking on:** Each line is a small step. A digit of 113,760 is written at a turn that reads 94,800 and 18,960 two lines above, through attention, the same way it reads the prompt (see [Transformer](../../model/inside-a-model/transformer.md#one-attention-step)). Each answer token is still one pass, but attention matches the same digit in the line that ends with 115,182, and the pass copies it: nothing is multiplied again. A fixed number of layers limits how many dependent steps fit in one pass; each token written adds a pass (Li et al., 2024).
* **C, the check:** The model computes the same product again by another method: 237 rounded up to 240, minus the 3 × 486 counted too many. When the two results differ (115,282 against 115,182), the model writes "Wait" and redoes the step; the wrong line stays (see [no going back](./#no-going-back)). Such words grow more frequent during reinforcement learning (DeepSeek-R1's report). On other questions the check takes other means, such as running code by hand on an example; a fact recalled twice from the same weights is no real check.
* **D, not a record:** The thinking is text the model writes, not a trace of how it found the answer. In a test, a hint to the answer was slipped into the question; among the answers that changed because of the hint, the thinking mentioned it in 25 % of cases for Claude 3.7 Sonnet and 39 % for DeepSeek R1. The rest of the time, the thinking left out what drove the answer.

### Budget and effort

Two kinds of settings change how long a model thinks: a **budget**, counted by the engine, and an **effort level**, words in the prompt that the model was trained to follow. The diagram zooms on `</think>` on the map, where the thinking ends.

<figure><img src="../../../.gitbook/assets/3.reasoning_ai-reasoning-budget_v1.png" alt=""><figcaption></figcaption></figure>

* **A, a budget:** llama.cpp's `--reasoning-budget N` adds a step to the [sampler chain](sampling.md#the-sampler-chain) that counts the tokens after `<think>`. At N, it removes every candidate but `</think>`, so the block closes and the answer starts from what is written: at 64 tokens, the three products are there, not their sum. The default, −1, sets no limit; `--reasoning-budget-message` can add a sentence before `</think>`, as Qwen's report did.
* **B, an effort level:** gpt-oss reads "Reasoning: low", "medium" or "high" in its system message. DeepSeek V4 has three modes: non-think closes the block in the template, like Qwen3.5 thinking off; high opens it; max opens it and adds a paragraph that asks for exhaustive thinking. The engine counts nothing: the model learned in training how long to think after each level. One published method, L1, rewards a right answer minus 0.0003 per token away from the length the prompt asks for.
* **C, not a length limit:** A budget only ends the thinking. A maximum number of output tokens (`n_predict` in llama.cpp, `max_tokens` on an API, see [how an answer ends](./#how-an-answer-ends)) stops the whole output: a long thinking can use it up before the answer starts, and every token written is still billed.

On APIs, effort is one setting of the request; providers do not publish how it acts inside the model. As of December 2026:

| Provider  | Setting                             | Values                                                  |
| --------- | ----------------------------------- | ------------------------------------------------------- |
| OpenAI    | `reasoning.effort`                  | none, minimal, low, medium, high, xhigh, max (by model) |
| Anthropic | `effort`, with adaptive thinking    | low, medium, high, xhigh, max                           |
| Google    | `thinking_level` (Gemini 3)         | minimal, low, medium, high                              |
| DeepSeek  | `thinking`, `reasoning_effort` (V4) | off; high, max (and low on V4-Flash)                    |

With adaptive thinking, Claude decides for each request whether to think, and skips it on simple questions at the lower levels. Each mode also has its own sampling settings: Qwen3.5's card recommends temperature 1.0, top-p 0.95 and top-k 20 when thinking, 0.7, 0.8 and 20 without (see [the model card is the reference](sampling.md#the-model-card-is-the-reference)).

### When it helps

Thinking pays when the answer needs many steps that depend on each other, and costs tokens for nothing when it does not. The diagram zooms on the counts of the map, step 4.

<figure><img src="../../../.gitbook/assets/4.reasoning_ai-reasoning-helps_v1.png" alt=""><figcaption></figcaption></figure>

* **A, what it costs:** The 174 tokens of the answer with thinking take at least 0.6 s on this card, against 0.03 s without: a card that reads its VRAM at 1,792 GB/s writes at most 290 tokens per second with a 6.17 GB version (see [GPU & memory](../gpu-and-memory/#capacity-and-bandwidth)). On an API, thinking tokens are billed as output: 174 ÷ 8 = 21.75 times the bill, from about $0.20 per million output tokens for Qwen3.5-9B at hosting providers to $20 for Claude Opus 5.5.
* **B, when it pays:** With thinking, DeepSeek-V4-Flash gains 51.1 points on math competition problems (HMMT) and 33.2 on programming problems (LiveCodeBench), but 3.4 on knowledge questions (MMLU-Pro) and 5.8 on recalling short facts (SimpleQA-Verified). Thinking adds steps, not facts that the weights lack; max adds little over high.
* **C, when it does not:** Asked "What is the answer of 2 + 3?", QwQ-32B-Preview had the answer at token 39, then reached it 12 more times by other methods, 901 tokens in all. Nothing counts these checks: the thinking ends when the model writes `</think>`. In training, checking again was rewarded on hard problems, where it catches errors; the model keeps doing it on easy ones, where it catches nothing. On that question, o1-like models wrote about 20.5 times as many tokens as models without thinking (1,953 % more).
* **D, the same answers at a different price:** On five problems of the AIME 2024, a US math competition, that three models all solved, the model without thinking wrote 770 tokens on average, the two reasoning models 4,774 and 6,067.

For a hard problem, Qwen's card advises room for 32,768 output tokens, and a window of at least 128K tokens so that long thinking fits: at least 113 s on this card. A chain of thinking can also end in a wrong answer written with confidence: it does not check facts (see **Limits**). For a quick fact or a chat, thinking off or a low effort gives an answer nearly as good, sooner.

### Not an agent

A reasoning model writes its thinking and its answer in one generation, reading only its window. An **agent** is a loop of generations, with tools that the app runs between them. The diagram zooms on the engine of the map.

<figure><img src="../../../.gitbook/assets/5.reasoning_ai-reasoning-agent_v1.png" alt=""><figcaption></figcaption></figure>

* **A, one generation:** From your message to the end token, nothing enters the window and nothing runs but the model: "237 × 400" is written, not sent to a calculator. While it thinks, the model cannot check a fact, open a file or run code.
* **B, an agent:** A generation is one run of the loop, from the prompt to the end token. The model writes a tool call, from `<tool_call>` (248058) to `</tool_call>` (248059), then its end token, and the generation is over. The app, the agent's **harness** (also called the agent app), runs the tool, adds the result to the window and calls the model again. Reasoning models think between tool calls: Qwen3.5's template keeps the thinking written since your last message across them and drops it at your next one. The result is text that neither you nor the app wrote (see [Agent security](../../agents/agent-security.md)).
* **C, not delegating:** Delegating hands a task to a separate worker that reports back. In an agent, that worker is a sub-agent: another run of the loop with its own window, whose final text alone comes back (see [Multi-agent](../../agents/multi-agent.md)). Thinking has no second worker and no second window: it is a draft that the model writes and reads in one window, in one generation.

Agents came first: AutoGPT looped a model over sub-tasks in March 2023, eighteen months before o1, and today's agents run on reasoning models that think between their tool calls. The loop is drawn on [Agents](../../agents/), and [Harness](../../agents/harness.md) follows it request by request (see also [Tool use](../../agents/tool-use/)).

### Resources

* Model: [Qwen3.5-9B model card](https://huggingface.co/Qwen/Qwen3.5-9B) (thinking by default, settings per mode, output lengths) | [bartowski, Qwen3.5-9B GGUF](https://huggingface.co/bartowski/Qwen_Qwen3.5-9B-GGUF) (Q4\_K\_M, 6.17 GB) | Token numbers: the Qwen3.5 tokenizer files, as copied in [ComfyUI's repository](https://github.com/Comfy-Org/ComfyUI/tree/master/comfy/text_encoders/qwen35_tokenizer) | [Qwen3 technical report](https://arxiv.org/abs/2505.09388) (2025: both modes in one model, the thinking budget)
* llama.cpp: [command-line options](https://github.com/ggml-org/llama.cpp/blob/master/common/arg.cpp) (`--reasoning`, `--reasoning-budget`, `--reasoning-budget-message`, `--reasoning-effort`) | [the budget sampler](https://github.com/ggml-org/llama.cpp/blob/master/common/reasoning-budget.cpp) | [chat templates](https://github.com/ggml-org/llama.cpp/tree/master/models/templates) (Qwen3.5, gpt-oss, DeepSeek V4)
* APIs: [OpenAI, reasoning models](https://developers.openai.com/api/docs/guides/reasoning) | [Anthropic, effort](https://platform.claude.com/docs/en/build-with-claude/effort), [extended thinking](https://docs.claude.com/en/docs/build-with-claude/extended-thinking) and [preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking) | [Google, Gemini 3](https://ai.google.dev/gemini-api/docs/gemini-3) | [DeepSeek, thinking mode](https://api-docs.deepseek.com/guides/thinking_mode/) | [gpt-oss model card](https://arxiv.org/abs/2508.10925) (three reasoning levels)
* Research: [Dziri et al., Faith and Fate](https://arxiv.org/abs/2305.18654) (2023) | [Li et al., Chain of Thought Empowers Transformers to Solve Inherently Serial Problems](https://arxiv.org/abs/2402.12875) (2024) | [Chen et al., Do NOT Think That Much for 2+3=?](https://arxiv.org/abs/2412.21187) (2024) | [Fan et al., CoThink](https://arxiv.org/html/2505.22017v2) (2025) | [Aggarwal and Welleck, L1](https://arxiv.org/abs/2503.04697) (2025) | [Anthropic, Reasoning models don't always say what they think](https://www.anthropic.com/research/reasoning-models-dont-say-think) (2025) | [DeepSeek-R1 report](https://arxiv.org/abs/2501.12948) (2025: reflective words such as "wait" during training)
* Scores and prices: [DeepSeek-V4-Flash model card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) (comparison across modes) | [Artificial Analysis, Qwen3.5 9B](https://artificialanalysis.ai/models/qwen3-5-9b) | [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5) (prices) | the [Explorer's models table](https://explorer-one-phi.vercel.app/models)
