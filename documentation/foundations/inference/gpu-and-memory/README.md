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

# GPU & memory

A GPU is a processor built for thousands of identical calculations at once, with its own fast memory, the **VRAM**. To write text, the size and speed of that memory matter more than the number of cores. On the [Inference](../) map, this page zooms on step 3: loading the model into memory (3a) and running its math on the chip (3b). It follows Llama 3.1 8B Instruct in Q4\_K\_M (4.92 GB) on a PC with an RTX 5090; the software that drives the chip, from the app to the kernels, is on [Engines & kernels](engines-and-kernels.md).

{% hint style="info" %}
**Capacity decides if a model fits. Bandwidth decides how fast it writes; the cores, how fast it reads your prompt.** All three are fixed when you buy the machine. On a PC, the GPU's memory (VRAM) is not the computer's memory (system RAM); on a Mac, one **unified memory** serves both.
{% endhint %}

### The map

The CPU runs the programs and gives the orders; the GPU reads the weights from its VRAM and does the multiplications. Each red band is a link, with the most it carries per second; the black arrows are what crosses it, step by step.

<figure><img src="../../../.gitbook/assets/0.GPU-memory_ai-gpu-map_v3.png" alt=""><figcaption></figcaption></figure>

1. **Once, at load:** The file goes from the SSD to the CPU (a), through the memory bus into RAM (b), then back through the memory bus and over PCIe into VRAM (c); nothing of it is used from RAM. A path runs at the speed of its slowest link, here the drive: 4.92 GB take about 0.7 s on an M.2 SSD (PCIe 4.0), 9 s on a 2.5-inch SATA SSD, 25 s on a hard disk.
2. **Your message:** You type it in the app, here llama.cpp's chat page, which opens in your browser but runs on your own PC (TextGen and LM Studio are other apps). The app keeps the text in RAM, and the engine, the program that runs the model, cuts it into 28 [tokens](../text-generation/tokens.md), also in RAM.
3. **The orders:** At each pass, the CPU tells the GPU which kernels to run on which tables: a few KB over PCIe, so the link is never the problem. What can slow a pass is the time the CPU takes to send several hundred small orders (see [where the model lives](./#where-the-model-lives), below).
4. **The big flow:** The cores read the weights and the [KV cache](../text-generation/kv-cache.md) from VRAM at 1,792 GB/s and compute. This flow never leaves the card.
5. **The scores:** The pass ends with one score for each of the 128,256 tokens of the vocabulary, 0.5 MB, written back to RAM. The CPU's [sampler](../text-generation/sampling.md) reads them and draws " Paris": the app shows it, the engine adds it to the tokens, and the next pass starts from it.

The links are counted the same way, in wires or lanes, each one carrying a set number of transfers a second:

* **The memory bus:** About 90 GB/s between the CPU and the RAM, set by the sticks and the CPU: 2 sticks of 64 data wires, each wire carrying one bit per transfer, at 5.6 billion transfers a second (DDR5-5600), divided by 8 to get bytes. The CPU sets the number of channels (2 on a desktop PC), the sticks their speed: two DDR4-3200 sticks give 51 GB/s, two DDR5-6400 sticks 102, and more sticks on the same channels add space, not speed.
* **PCIe:** Counted in lanes, x4, x8 or x16, and each generation doubles a lane's speed: about 2 GB/s each way on PCIe 4.0, about 4 on PCIe 5.0. A link runs at the lowest of three: the device (the RTX 5090 is PCIe 5.0 x16, the M.2 SSD PCIe 4.0 x4), the motherboard slot it sits in, and the CPU's lanes (24 usable on a Ryzen 9 9950X: 16 for the card, 4 for the SSD). One card in the top slot of a recent board gets its full x16; with a second card, many boards split it into x8 and x8. For a model, PCIe speed counts at load and when layers sit in RAM, not when everything fits in VRAM.

Each coloured dashed border marks the part a later section opens; on a Mac, the CPU and the GPU sit on one chip and read the same memory (see [unified memory](./#unified-memory), below).

### Why a GPU

Generating one token means multiplying large tables of numbers, and every multiplication is independent of the others. A GPU splits that work between thousands of simple cores; a CPU has a few complex ones. The diagram zooms on the CPU and the GPU chip of the map.

<figure><img src="../../../.gitbook/assets/1.GPU-memory_ai-gpu-cpu-vs-gpu_v3.png" alt=""><figcaption></figcaption></figure>

* **CPU:** A few powerful, flexible cores (16 on a Ryzen 9 9950X): each runs any program, step by step, with decisions.
* **GPU:** Thousands of simple cores (21,760 CUDA cores on an RTX 5090). Each does one multiply-add per tick, the same small program as thousands of others, on its own share of the numbers.
* **Why graphics:** GPUs were designed to draw images, where every pixel is computed by the same small program, independently of the others. A table times a list has the same shape: each number of the result is one row times the list, independent of the other rows.
* **Tensor cores:** One per group of 32 CUDA cores, each multiplies a small block of a table by a block of lists in one step. In llama.cpp, decode (a table times one list) runs on the CUDA cores and a prefill (a table times many lists) on the tensor cores (see [Engines & kernels](engines-and-kernels.md#one-pass-in-action)).
* **AI chips:** Built only for model math, they often keep the weights on the chip: Groq's first LPU holds 230 MB per chip, read at up to 80 TB/s (NVIDIA's Groq 3 LPU, 2026, about 500 MB at 150 TB/s), and Cerebras 44 GB on one wafer-sized chip, where an NVIDIA H100 has 0.05 GB, at the cost of many chips for one model (see **AI chips**).
* **The workload:** Each weight takes part in one multiply-add for every token. One table of one layer of Llama 3.1 8B, `attn_q` \[4096 × 4096] (see [Inside a model](../../model/inside-a-model/)), is 16.8 million of them: about a million per CPU core, one after another, about 0.02 ms of computing; or about 770 per GPU core, all at the same time, about 0.0002 ms.

The more a core can run any program, the less work it does per watt. On a Mac, a "GPU core" is a block of 128 units like one SM of the RTX 5090, not a CUDA core (see [unified memory](./#unified-memory), below).

### Where the model lives

The weights normally sit in VRAM, as on the map. When a model does not fit, the engine leaves its extra layers in system RAM (offloading): a model is a stack of layers run one after another, `blk.0` to `blk.79` in a `.gguf` of Llama 3.1 70B, so it can be split by layer.

The consequence: those layers run 20 to 30 times slower, because a path runs at the speed of its slowest link. [llama.cpp](https://github.com/ggml-org/llama.cpp) computes them on the CPU, which reads them from RAM at about 90 GB/s (1,792 ÷ 90 ≈ 20; `-ngl` sets how many layers stay on the GPU); [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) copy each one into VRAM over PCIe, at 64 GB/s, just before its turn (1,792 ÷ 64 ≈ 28). Llama 3.1 70B at 4 bits (about 43 GB) keeps 52 of its 80 layers in the RTX 5090's VRAM and writes at most about 5.5 tokens per second, where it would reach about 42 if it all fit (see [unified memory](./#unified-memory), below): a model that is mostly offloaded is too slow for chat. A faster GPU does not help; the fix is to fit the model and its KV cache in VRAM.

When everything fits, the CPU does not limit the speed, except with a small model on a very large GPU, where several hundred kernels per token can outrun a slow CPU; engines record them once and replay them (see [Engines & kernels](engines-and-kernels.md)).

### Capacity and bandwidth

Memory **capacity** (GB) sets which models fit. Memory **bandwidth** (GB/s) sets how fast tokens come out, because the weights travel from memory to the cores for every token.

<figure><img src="../../../.gitbook/assets/2.GPU-memory_ai-gpu-capacity-vs-bandwidth_v2.png" alt=""><figcaption></figcaption></figure>

* **Gaming GPUs:** The highest bandwidth, but limited capacity: 24 GB of VRAM on an RTX 4090, 32 GB on an RTX 5090. Two cards double the capacity, not the speed: each reads its own half of the model.
* **One memory for CPU and GPU:** Apple's chips, AMD's Ryzen AI Max+ 395 and NVIDIA's DGX Spark hold up to 128 GB or more, at a fraction of a graphics card's bandwidth: 256 GB/s for the AMD, 273 for the Spark, 614 for an M5 Max, 1,200 for an M5 Ultra (see unified memory, below).
* **What a bandwidth is:** The number of data wires times the transfers each makes in a second, divided by 8. The chip and its board set the wires, the memory their speed: a PC's RAM has 128 wires at 5.6 billion transfers a second (90 GB/s), the M5 Max 512 at 9.6 billion (614), the RTX 5090 512 at 28 billion (1,792): 16 memory chips of 32 wires.
* **Speed ceiling:** Tokens per second ≈ bandwidth ÷ size of the version in memory. Llama 3.1 8B in Q4\_K\_M (4.92 GB) tops out around 364 tokens/s on an RTX 5090; Qwen3.5-27B at 4-bit (17 GB) around 105 tokens/s on the same card and 18 on an M5 Pro. This ceiling is for writing the answer; why, and what limits reading the prompt, is on [two limits](./#two-limits), below. It is a slightly cautious estimate: the token table gives only one row per token, so a pass moves a little less than the whole file.
* **MoE models:** [Mixture-of-experts](../../model/inside-a-model/mixture-of-experts.md) models read only their active parameters for each token. Qwen3.5-122B-A10B needs memory for 122 B parameters but reads about 10 B per token, so it runs much faster than its size suggests.

Real speeds land below the ceiling, at about half to three quarters of it in llama.cpp measures on this card. The conversation also takes memory and bandwidth, as detailed on the [KV cache](../text-generation/kv-cache.md) page.

### Inside the chip

The cores are grouped in 170 blocks, each with a little memory of its own: all the memory on the chip adds up to about 160 MB, beside the 32 GB of VRAM. The diagram zooms on the VRAM and the GPU chip of the map; the arrows follow a piece of a table from VRAM to the cores, each link faster than the one before.

<figure><img src="../../../.gitbook/assets/3.GPU-memory_ai-gpu-inside-the-chip_v3.png" alt=""><figcaption></figcaption></figure>

1. **VRAM:** Holds the weights and the KV cache, in DRAM (GDDR7) on memory chips beside the GPU chip. Every pass reads the weights from here. It is the largest and the slowest of the GPU's memories, and still 20 times faster than a PC's RAM.
2. **The link to the chip:** 1,792 GB/s, the narrow point of decode (see [two limits](./#two-limits), below).
3. **L2:** 96 MB of SRAM, a faster kind of memory built into the chip, in its middle. Every piece of a table passes here, then goes on to an SM, at about 8.7 TB/s across the chip; this cache has nothing to do with the KV cache, which sits in VRAM.
4. **SMs:** An RTX 5090's chip holds 170 streaming multiprocessors (SMs), the blocks the GPU hands work to.
5. **Inside an SM:** Four groups of 32 CUDA cores, each group with its tensor core and 64 KB of registers, and 128 KB of L1 shared by the SM: 21,760 CUDA cores and 680 tensor cores in all. L1 holds a piece of a table and the lists it multiplies, and feeds the registers at over 60 TB/s across the chip; the cores compute from the registers at every clock tick.

Each step nearer the cores is smaller and faster: L2, L1 and registers are all SRAM. Every pass, prefill or decode, brings all 4.92 GB of weights the same way, piece by piece; the L2 holds only the pieces on their way. A decode pass uses each piece for one token, then waits for the next one through the link; a prefill pass uses it for up to 512 tokens, so it waits on the cores. Other GPUs have the same shape under other names: AMD's RX 9070 XT has 64 compute units with 128 AI accelerators and a 64 MB Infinity Cache, and Apple's M5 puts a Neural Accelerator in each GPU core.

### Two limits

The time of a pass is set by one of two things: the reading of the weights from VRAM, or the work of the cores. Decode is **memory-bound**, limited by the reading; a prefill is **compute-bound**, limited by the cores (see [prefill and decode](../text-generation/#prefill-and-decode)). The first diagram shows what this changes for the person waiting; the second, the mechanism.

<figure><img src="../../../.gitbook/assets/4.GPU-memory_ai-gpu-what-sets-what_v1.png" alt=""><figcaption></figcaption></figure>

* **One message in time:** A message goes through two kinds of pass, one after the other. First the prefill passes read the prompt, up to 512 tokens each: 2 passes for 1,000 tokens, and the last one (pass 2) gives the first token. At 12,032 tokens per second, the wait before it is 83 ms, set by the cores. Then one decode pass per token of the answer: each takes in the token drawn at the pass before and gives the next, so pass 3 gives token 2 and pass 501 the 500th. At 204 tokens per second, the answer takes about 2.5 s, set by the reading. The answer done, the engine waits for the next message.
* **The KV cache:** It is not a step of its own: inside every pass, prefill or decode, the tokens that go in write their rows and read those of every token before them. The rows stay for the next message, so those tokens are not read again.
* **Who does what:** The CPU cuts the text into tokens, compares them with the cache and draws each token: small steps that run one after the other, which one CPU core runs far faster than one GPU core (up to 5.7 billion ticks a second against 2.4). The GPU runs the passes, billions of multiply-adds that do not depend on each other, so all 21,760 cores share them (see [why a GPU](./#why-a-gpu)).
* **The card, drawn:** The cores set the wait before the first token, the memory bus (1,792 GB/s) the speed of the answer, the VRAM (32 GB) what fits (see [capacity and bandwidth](./#capacity-and-bandwidth)). The memory bus is the narrowest passage of the weights (the L2 inside the chip moves about 8.7 TB/s), so it is what a faster decode must widen or remove. The first two are separate: a Mac Studio M5 Ultra writes almost as fast as the RTX 5090 (179 tokens per second) but reads a prompt 2.4 times slower (4,945 tokens per second, on a slightly smaller model).
* **Chips built for one job:** On the RTX 5090, one chip does both jobs; a server can send each job to a chip built for it. To read prompts faster, a chip needs more cores: AWS's Trainium3 (in Trainium3SR, 2026) and NVIDIA's Rubin GPUs read the prompts. To write answers faster, it needs a faster memory: some chips have no VRAM and hold the model in SRAM, like the L2 (see [inside the chip](./#inside-the-chip)), spread over many chips: NVIDIA's Groq 3 LPU, Cerebras, the second chip of Trainium3SR (see **AI chips**).

<figure><img src="../../../.gitbook/assets/5.GPU-memory_ai-gpu-two-limits_v4.png" alt=""><figcaption></figcaption></figure>

> The two jobs of a pass overlap: while the cores compute one piece of the weights, the next piece is already arriving. A pass is over when both are done, so the slower job sets its time.

1. **One pass:** A pass is the model run once through its 32 layers. The prefill takes one pass per 512 tokens of prompt, and its last pass gives the first token; then each token of the answer takes one decode pass. What goes in is either up to 512 tokens of the prompt (a prefill pass), or the newest token, here " is" (a decode pass); the tokens already done do not go in again: their rows wait in the KV cache, in VRAM, and each pass reads them. What comes out is the scores, from which the sampler draws " Paris". In between, two jobs: job 1 reads the weights (and the [KV cache](../text-generation/kv-cache.md)) from VRAM, 2.7 ms for the weights alone (4.92 GB ÷ 1,792 GB/s), a time set by the memory; job 2 computes, about 0.083 ms per token of the pass, a time set by the chip. The pass also writes the keys and values of the tokens that go in, in every layer.
2. **Prefill passes (prompt processing, in llama.cpp's words):** The prompt comes first and is known in full, so a pass takes up to 512 of its tokens, and as many passes follow as the prompt needs. Job 2, 42.6 ms (512 ÷ 12,032, the speed llama.cpp measures on this card), is the slower: the speed of the prefill is 12,032 tokens per second. The 512 is an engine setting (llama.cpp's `-ub`), not a number of cores: all 21,760 cores share the work on every token, and `-ub 2048` reads a long prompt in fewer passes.
   * How busy the cores are: each token costs 14.0 billion operations, so 12,032 tokens a second is 168 trillion a second, about a fifth of the 838 trillion NVIDIA gives for the 8-bit integers llama.cpp uses. The rest goes to work around the multiplications (unpacking the 4-bit weights, attention, small kernels); either way, the reading is not what holds the pass.
3. **Decode passes (token generation):** Once the prefill passes are done, the answer, one token per pass, since the next one is not known yet. Job 1, 2.7 ms (4.92 GB ÷ 1,792 GB/s), is the slower: the speed of the decode is at most 364 tokens per second (1 ÷ 2.7 ms), and the cores wait most of the pass.
   * In practice llama.cpp writes 204 tokens per second on this card, not 364: a pass takes about 4.9 ms, because it also reads the KV cache, starts several hundred kernels and waits for the sampler.
   * So the ceiling follows the bytes, not the number of weights: the same 8.03 billion weights top out at 111 tokens per second in 16 bits and 364 in Q4\_K\_M, the speed side of [quantization](../../model/quantization/). A [mixture of experts](../../model/inside-a-model/mixture-of-experts.md) reads only its active weights.
4. **Where they meet:** A pass holds 1 token (decode) up to 512 (a full prefill pass). Up to about 33 tokens, a pass takes the same 2.7 ms as a pass of one (2.7 ÷ 0.083); past that, each token adds its own time. 33 sits close to the decode end: a decode pass is always set by the reading, a full prefill pass by the cores. Only a prompt shorter than 33 tokens, such as the 28-token question, is read in the time of the reading.
5. **The time to first token:** The number of tokens in the prompt divided by the speed of the prefill: one pass of about 2.7 ms for the 28 tokens of the question on [Text generation](../text-generation/), 83 ms for a 1,000-token message (drawn above), at least 2.5 s for the 30,000 tokens an agent can send at every step.
   * **As the window fills, both speeds fall.** In a prefill, each new token's attention works with every token before it, so the time per token grows in a straight line with the window, and the time of a whole prompt with its length squared: on this card, Qwen3 8B in 4 bits reads 10,406 tokens per second with 4,096 tokens already in the window, 2,212 with 65,536. In decode, each pass reads the whole KV cache as well as the weights: the same model writes 186 tokens per second with 4,096 tokens, 112 with 32,768.
   * The KV cache also saves the wait: tokens read at an earlier message keep their rows, so the next prefill reads only the new tokens (see [one conversation, message by message](../text-generation/kv-cache.md#one-conversation-message-by-message)). Voice apps read the audio while you speak, so little is left to read when you stop (see [real-time voice](../audio-and-speech.md#real-time-voice)).

Decode leaves most of the cores waiting (the violet squares of 3). A server fills each pass with the newest token of every conversation it serves, so that one reading of the weights serves all of them, up to the point where the cores take over, or the memory fills with their KV caches (see [Serving at scale](../serving-at-scale.md)).

### Unified memory

On a Mac, the CPU, the GPU and the Neural Engine sit on one chip and read one **unified memory**: there is no VRAM apart from the system's memory. The first diagram zooms on the Mac box of the map and follows its five steps on a Mac with an M5 Max.

<figure><img src="../../../.gitbook/assets/5.GPU-memory_ai-gpu-unified-memory_v3.png" alt=""><figcaption></figcaption></figure>

* **One memory:** The file is loaded once into it; the text, the tokens and the scores sit beside the weights, and the GPU reads them where they are, with no copy and no offloading. macOS lets the GPU use about 75 % of it by default, and it cannot be upgraded after purchase.
* **One bus:** The CPU, the GPU and the Neural Engine share 614 GB/s on an M5 Max: 8 lanes of 8 bytes at 9.6 billion transfers a second, four times the lanes of a PC's RAM (90 GB/s), at a third of the speed per lane of the RTX 5090's VRAM (1,792).
* **Its cores:** A GPU core on a Mac is a block of 128 units, like one SM: an M5 Max has 40, so 5,120 units against the RTX 5090's 21,760. Writing an answer does not suffer much, since the memory sets that speed; reading a long prompt does.
* **The Neural Engine:** 16 blocks built for the multiplications of neural networks, used by Apple's own features through its frameworks. llama.cpp leaves it idle and runs the model on the GPU.

The second diagram sets nine machines side by side, each at its largest memory: what each can hold, how fast it reads, how many units it computes with, and the writing speed that follows for three models, Llama 3.1 8B, Llama 3.1 70B and a 122-billion-weight [mixture of experts](../../model/inside-a-model/mixture-of-experts.md).

<figure><img src="../../../.gitbook/assets/7.GPU-memory_ai-gpu-machines_v4.png" alt=""><figcaption></figcaption></figure>

* **Capacity against speed:** The RTX 5090 writes fastest but holds 32 GB; two cards hold the 70B at the speed of one card reading it. An M5 Max holds the 70B and the mixture of experts, at about a third of the card's speed; an M5 Ultra holds the most.
* **Part in RAM:** When a model overflows the VRAM, the two parts run one after the other, each at its own speed. The 70B on one RTX 5090 reads 52 layers from VRAM in 16 ms and 28 from RAM in 167 ms: 5.5 tokens per second, where it would reach 42 if it all fit.
* **One memory on a PC:** AMD's Ryzen AI Max+ 395 and NVIDIA's DGX Spark are built like a Mac, with 128 GB shared by the CPU and the GPU on a 256-bit bus: they hold the mixture of experts at about 40 tokens per second, but a dense 70B at about 6.
* **Just more RAM:** A PC can hold a large model in cheap RAM and run it on the CPU, but at RAM speed: about 2 tokens per second for the dense 70B, about 14 for the mixture of experts. A Mac mini M6, at 170 GB/s, reads only about twice as fast as that RAM.
* **For scale:** A person types about 1 token a second, speaks about 3 and reads about 5 (52, 150 and 238 words a minute, 100 tokens being about 75 words). A model writing 5 to 10 tokens a second keeps up with your reading; about 30 feels fluid in a chat; long answers, code and agents, which nobody reads as they come, want 100 and more: a 500-token answer takes 100 s at 5 tokens a second, 17 s at 30, 5 s at 100. The hidden thinking of [reasoning](../text-generation/reasoning.md) models counts too.
* **Prompts:** Reading a long prompt follows the computing power, not the memory (violet bars, beside the writing speed of the 8B): 12,032 tokens per second on the RTX 5090, 4,945 on an M5 Ultra, 3,220 on an M5 Max and 1,621 on an M5 Pro (on a slightly smaller model), 122 on a Ryzen 9 9950X alone. The other machines have no comparable measure. This is where a CPU, and to a lesser degree the machines with one memory, fall behind.

The machines with one memory trade speed for capacity: they run models a graphics card cannot hold, more slowly than the card runs the ones it can. Which machine suits which model is for **Choose hardware**.

### Resources

* Specs: [NVIDIA RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/) | [NVIDIA RTX Blackwell architecture whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/blackwell/nvidia-rtx-blackwell-gpu-architecture.pdf) (838 trillion INT8 operations a second) | [NVIDIA DGX Spark](https://www.nvidia.com/en-us/products/workstations/dgx-spark/) | [AMD Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) (256-bit LPDDR5X-8000, 128 GB) | [AMD, the Ryzen AI Max+ 395 for generative AI](https://www.amd.com/de/developer/resources/technical-articles/2025/amd-ryzen-ai-max-395--a-leap-forward-in-generative-ai-performanc.html) (up to 112 GB for the GPU) | [MacBook Pro M5 Pro and M5 Max](https://support.apple.com/126319) | [Mac Studio M5 Max and M5 Ultra](https://support.apple.com/128107) | [Apple M6 and M5 Ultra](https://www.apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute/)
* Storage: [Newegg, PCIe 5.0 SSDs](https://www.newegg.com/insider/?p=92335) (PCIe 3.0, 4.0, 5.0 and SATA speeds) | [Seagate BarraCuda datasheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/barracuda-3-5-hdd/barracuda-3-5-hdd-DS17-2-2603US-en_US.pdf) (a hard disk: 220 MB/s at most)
* Measures: [DevQuasar, GPU GGUF inference comparison](https://devquasar.com/gpu-gguf-inference-comparison/) (Llama 3.1 8B Instruct on an RTX 5090, llama-bench) | [Hardware Corner, RTX 5090 LLM benchmarks](https://www.hardware-corner.net/en/rtx-5090-llm-benchmarks/) (prompt and answer speeds by context length) | [Popular AI, CPUs for local models](https://www.popularai.org/p/best-cpu-for-running-local-llms-top) (Ryzen 9 9950X alone, from LocalScore)
* Inside the RTX 5090's chip: [TechPowerUp, the architecture](https://www.techpowerup.com/review/msi-geforce-rtx-5090-suprim/2.html) (128 CUDA cores, 4 tensor cores and 128 KB of L1 per SM; 96 MB of L2) | [HotHardware](https://hothardware.com/reviews/nvidia-geforce-rtx-5090-review?page=1) (170 of 192 SMs; 256 KB of registers per SM) | [Chips and Cheese, Blackwell](https://old.chipsandcheese.com/?p=36790) (L1 and L2 speeds, measured on the RTX PRO 6000)
* The Mac's GPU: [CPU-Monkey, M5 Max 40-core GPU](https://www.cpu-monkey.com/en/igpu-apple_m5_max_40_core) (5,120 units, about 20.5 trillion FP32 operations a second) | [The GPU's share of unified memory](https://dev.classmethod.jp/en/articles/trying-deepmind-gemma4-31b-in-local-machine/) (about 75 % by default, `iogpu.wired_limit_mb`)
* Other chips: [AMD Radeon RX 9070 XT](https://www.amd.com/en/products/graphics/desktops/radeon/9000-series/amd-radeon-rx-9070xt.html) | [Apple M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/) (a Neural Accelerator in each GPU core) | [Groq, GroqChip product brief](https://groq.com/wp-content/uploads/2024/08/GroqChip%E2%84%A2-Processor-Product-Brief-v1.7.pdf) (230 MB, 80 TB/s) | [Cerebras, the wafer-scale engine](https://cerebras.net/chip/) (44 GB on the chip, 21 PB/s; H100: 0.05 GB)
* Prompt and answer speeds on Macs: [llama.cpp discussion 4167, performance on Apple Silicon](https://github.com/ggml-org/llama.cpp/discussions/4167) (Llama 2 7B in Q4\_0: M5 Pro, M5 Max, M5 Ultra)
* Chips for one job: [Amazon, re:Invent 2026](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) (Trainium3SR: Trainium3 for the prefill, an SRAM chip for the decode) | [NVIDIA, Rubin CPX](https://nvidianews.nvidia.com/news/nvidia-unveils-rubin-cpx-a-new-class-of-gpu-designed-for-massive-context-inference) (2025, 128 GB of GDDR7) | [Tom's Hardware, Rubin CPX off the roadmap](https://www.tomshardware.com/pc-components/gpus/nvidia-removes-rubin-cpx-accelerators-from-its-roadmap-groq-3-lpus-take-center-stage-as-cpx-is-removed) (2026) | [Tom's Hardware, the Groq 3 LPU](https://www.tomshardware.com/tech-industry/semiconductors/nvidias-20-billion-groq-deal-produces-its-first-chip) (512 MB of SRAM, 150 TB/s)
* llama.cpp: [its options](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md) (`-ub`, at most 512 tokens per pass by default)
* Model memory needs: [Unsloth, Qwen3.5 guide](https://unsloth.ai/docs/models/qwen3.5)
* Human speeds: [Aalto and Cambridge, typing study](https://www.aalto.fi/en/news/the-traits-of-fast-typists-discovered-by-analysing-136-million-keystrokes) (52 words a minute) | [Brysbaert, How many words do we read per minute?](https://doi.org/10.1016/j.jml.2019.104047) (238 words a minute, silent reading) | [Yuan, Liberman and Cieri, speaking rate in conversation](https://www.ldc.upenn.edu/sites/default/files/interspeech2006-towards-integrated-understanding.pdf) (about 150 to 170 words a minute) | [OpenAI, what are tokens](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them) (100 tokens ≈ 75 words) | [Baseten, LLM inference benchmarks](https://www.baseten.co/blog/understanding-performance-benchmarks-for-llm-inference/) (30 tokens/s for chat)
