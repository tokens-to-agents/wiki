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

# Image & video

Image and video models do not write a picture piece by piece, as a language model writes tokens: a **diffusion model** starts from random numbers, the noise, and removes it in a few steps, guided by the prompt. On the [Inference](./) map, this page zooms on the image branch of step 4, with FLUX.2 \[klein] 4B (Black Forest Labs, January 2026, open weights) in [ComfyUI](https://github.com/Comfy-Org/ComfyUI) as its example, for a 1024 × 1024 picture of "a red fox in the snow, morning light"; video uses Wan 2.2.

{% hint style="info" %}
**A diffusion model does not draw: it removes noise.** It learned to find the noise added to real photos; generating runs that skill on pure noise, step after step, and the picture is what is left. Unlike a language model, it rewrites the whole picture at every step instead of adding one piece at a time.
{% endhint %}

### The pipeline

Generating a picture chains three separate models, each a file in its own folder and a few nodes in a ComfyUI workflow. The diffusion model runs once per step; the other two run once.

<figure><img src="../../.gitbook/assets/0.image-and-video_ai-image-pipeline_v2.png" alt=""><figcaption></figcaption></figure>

1. **Text encoder:** A language model used only to read. Qwen3-4B turns the prompt into one list of 7,680 numbers per token, which the diffusion model reads at every step; it writes no text (see [The text encoder](image-and-video.md#the-text-encoder)). File in `models/text_encoders/`.
2. **Noise:** The starting point, a grid of random numbers in the [latent space](image-and-video.md#the-latent-space), made from the seed: 64 × 64 patches of 128 numbers for a 1024 × 1024 picture.
3. **Diffusion model:** Runs once per [step](image-and-video.md#steps), 4 times for FLUX.2 \[klein] 4B. At each step it guesses the finished picture, and every number of the latent moves a little toward that guess; [CFG](image-and-video.md#cfg) sets how strongly the prompt steers. In ComfyUI's template, `Flux2Scheduler` sets the steps, `CFGGuider` the CFG, `KSamplerSelect` the sampler, and `SamplerCustomAdvanced` runs the loop. File in `models/diffusion_models/`.
4. **VAE:** Turns the final latent into pixels, once, after the last step. File in `models/vae/`.

The three files (about 8.0, 7.8 and 0.3 GB in BF16) are separate downloads; a missing one stops the workflow, and ComfyUI marks its node red until the file is in place. Video runs the same pipeline on a block of frames (see [Video](image-and-video.md#video)).

### Trained to spot noise

A diffusion model learns one skill: in a photo mixed with noise, tell which part is noise. Generation runs that skill backwards, from pure noise.

<figure><img src="../../.gitbook/assets/1.image-and-video_ai-image-train-vs-generate_v2.png" alt=""><figcaption></figcaption></figure>

* **Training:** There are no steps: each example is one photo mixed with its own random noise, at its own level drawn anywhere from 0 to 1 (at 0.63, each number is 37 % photo and 63 % noise), then one guess and one correction, then the next example. The model gets the mix, its level and the photo's caption (the text that came with it in the training data, read by the text encoder like a prompt), but neither the photo nor the noise, and guesses the noise: the level says how much noise, not which. Its error corrects its weights, the same loop as for text (see [How a model learns](../model/how-a-model-learns.md)); in FLUX.2 it guesses the noise minus the photo, which gives both.
* **Which model learns:** Of the three models, only the diffusion model learns here. The VAE was trained before, by Black Forest Labs, and stays fixed; the text encoder is Qwen3-4B, Alibaba's chat model, which Black Forest Labs' code loads from Alibaba's repository and uses as it is.
* **Generation:** From pure noise (level 1), each step removes part of the noise, until the picture is all that is left (see [Steps](image-and-video.md#steps)).
* **Content:** The model stores no photos. Its weights hold what makes a picture match its description, and it rebuilds from that, which is why new noise gives a new picture for the same prompt.

### Steps

A **step** is one move of the latent, the compressed form of the picture that every step works on (see [The latent space](image-and-video.md#the-latent-space)): the diffusion model runs once (twice with [CFG](image-and-video.md#cfg) above 1), then every number of the latent moves a little toward the model's guess of the finished picture. Nothing is chosen at random.

<figure><img src="../../.gitbook/assets/2.image-and-video_ai-image-steps_v1.png" alt=""><figcaption></figcaption></figure>

* **Not like text (A):** A language model's pass ends in odds for every token of its vocabulary, and a draw picks one, which is added at the end (see [Text generation](text-generation/)). The diffusion model's pass ends in a correction for each of the 524,288 numbers of the latent: no odds, no draw, and the same input gives the same result.
* **One number (B):** The model's only output is its prediction, the direction from the picture to the noise. A little arithmetic turns it into its guess of the finished value and the noise as it finds it, close to the starting noise. The update mixes every number: a share of the guess, 1 minus the next level (3, 9, 23, then 100 %), and the rest noise. Nothing is random: the shares come from the schedule, the same for every number and every run, and the seed only made the starting noise. In FLUX.2's code it is one line: latent + (next level − level) × prediction.
* **The whole picture (C):** ComfyUI's preview shows the model's guess at each step. With 4 steps the latent stays mostly noise until the last one, while the guesses already show the picture.
* **Why not keep the guess:** At step 1 the model sees almost nothing but noise, so its guess is a blur. The step keeps 3 % of it, a share set by the schedule and not random, and 97 % of the noise (at step 1, exactly the starting noise), so the latent is at level 0.97; the next pass sees more and guesses sharper. Only the latent goes from one step to the next, and the guess is made again from it and the prompt, so the starting noise counts too (see [The seed](image-and-video.md#the-seed)).
* **The sampler:** In ComfyUI, the method that makes this update (`euler` here, chosen in `KSamplerSelect`). It is not the token picker of [Sampling](text-generation/sampling.md): no token is drawn here.

<figure><img src="../../.gitbook/assets/3.image-and-video_ai-image-schedule_v1.png" alt=""><figcaption></figcaption></figure>

* **Why several steps (A):** At level 1, nothing says yet where the fox stands, so the best guess is an average of every picture the prompt allows: a blur. A base model stopped after one step gives that blur; after 50 steps, a sharp picture.
* **The schedule (B):** The levels come from the scheduler, the node that lists them before the first step (`Flux2Scheduler`). FLUX.2's falls from 1.00 to 0.97, 0.91, 0.77 and 0 in 4 steps, and stays above 0.5 for 45 of its 50 steps: the early steps settle the layout, the late ones the details. Bigger pictures shift it further toward high noise.
* **Distilled models:** FLUX.2 \[klein] 4B is distilled: trained to reach in 4 steps, without CFG, what its base model reaches in 50 steps with CFG. That is 4 passes instead of 100; the base model gives more varied pictures, per its model card.

More steps than the model card's value change the picture without improving it. Some tools, mostly for video, also skip passes: TeaCache and MagCache reuse the model's output from an earlier step when its input has barely changed, at some cost in detail; they keep no keys or values, unlike a KV cache.

### CFG

**CFG** (classifier-free guidance) sets how strongly the prompt steers each step; it does not change the number of steps. Without it, a base model follows the prompt loosely and can miss details it asks for. The model makes two predictions, one with the prompt and one without; their difference is the direction the prompt asks for, and CFG multiplies it.

<figure><img src="../../.gitbook/assets/4.image-and-video_ai-image-cfg_v2.png" alt=""><figcaption></figcaption></figure>

* **Formula:** result = without + CFG × (with − without). "Without" uses an empty prompt, or a negative prompt, which then pushes the picture away from what it describes.
* **A step and a pass:** A step moves the latent from one level to the next; a pass runs the diffusion model once, through its 25 blocks, and gives one prediction. CFG decides how many passes a step takes.
* **One number:** At each step, the same model runs twice on the same latent, once with the prompt and once with an empty one. If one number is 1.73 with the prompt (pass 1, "with" in the formula) and 1.33 with an empty prompt (pass 2, "without"), the prompt's push is 0.40, and CFG 4 gives 1.33 + 4 × 0.40 = 2.93 (illustrative values). The step then uses that number as its prediction (see [Steps](image-and-video.md#steps)).
* **Who sets it, and when:** You do, before the run, in the workflow (`cfg` in `CFGGuider`); the model card gives the value, and it stays the same for every step.
* **Where it comes from:** In training, the caption is left out some of the time, so one model learns both predictions.
* **CFG 1:** 1.33 + 1 × 0.40 = 1.73, the prediction with the prompt, used as is in Steps: the pass without it would change nothing, so it is skipped, and a step is one pass.
* **CFG above 1:** Two passes per step, so twice the work, and the prompt is followed more strictly. Too high, and the result is pushed past anything the model saw in training: oversaturated colours, harsh contrast.
* **Distilled guidance:** FLUX.2 \[klein] 4B learned the push during distillation and runs at CFG 1. FLUX.2 \[dev] takes a separate guidance value (4) instead, in a single pass. The 4s are unrelated: klein 4B (4 billion weights) runs 4 steps at CFG 1, and its base 50 steps at CFG 4.

Values from each model's card or reference code:

| Model                                 | Steps   | CFG                             |
| ------------------------------------- | ------- | ------------------------------- |
| FLUX.2 \[klein] 4B                    | 4       | 1                               |
| FLUX.2 \[klein] base 4B               | 50      | 4                               |
| FLUX 3 Image Klein (distilled)        | 4 to 16 | 1                               |
| FLUX 3 Image Klein base               | 50      | 3.5                             |
| Wan 2.2 TI2V-5B (video)               | 50      | 5                               |
| Wan 2.2 T2V-A14B (video, two experts) | 40      | 4 at high noise, 3 at low noise |

The model card is the starting point, as for text (see [the model card is the reference](text-generation/sampling.md#the-model-card-is-the-reference)). When the prompt is ignored, raising CFG helps; when the picture looks burnt, lowering it does.

### The seed

The **seed** is the whole number that starts the noise generator. It decides the starting noise, and so the picture: with the same seed, model, prompt and settings, ComfyUI gives the same picture on the same setup.

<figure><img src="../../.gitbook/assets/5.image-and-video_ai-image-seed_v1.png" alt=""><figcaption></figcaption></figure>

* **Once, at the start:** The generator fills the 524,288 numbers of the starting latent before step 1. A language model's seed works differently: it feeds the draw of one token at every turn (see [Sampling › The seed](text-generation/sampling.md#the-seed)).
* **Layout:** The early steps settle the layout from that noise, so another seed moves the subject, the light and the framing while the prompt stays the same.
* **Samplers that add noise:** Samplers with "ancestral" or "sde" in their name add fresh noise at every step too, drawn from the same seed, so a run still repeats.
* **Same seed, other software:** Only the starting noise comes from the seed; the models then run on the graphics card. A seed gives the same noise only with the same number generator. ComfyUI uses PyTorch's on the processor (CPU), so a seed gives the same noise on any graphics card; Black Forest Labs' reference code uses the graphics card's, and the diagrams here NumPy's. The same seed in two programs gives two noises, so two pictures.

A comparison between two settings keeps the seed: with a new seed, the picture changes for that reason alone. How to test settings is a guide, **Generate images & video**.

### The text encoder

The **text encoder** turns the prompt into the lists of numbers that the diffusion model reads. It is not the tokenizer, which only cuts the text into tokens: it is a whole language model, Qwen3-4B for FLUX.2 \[klein] 4B, that reads those tokens.

<figure><img src="../../.gitbook/assets/6.image-and-video_ai-image-text-encoder_v1.png" alt=""><figcaption></figcaption></figure>

* **Tokens (a):** ComfyUI wraps the prompt in Qwen3's chat template, then the tokenizer cuts it: the prompt's 9 tokens, 12 more from the template, then a padding token repeated until every prompt fills 512 places (see [Tokens](text-generation/tokens.md)). 512 is the length the model was trained on, unrelated to the picture size. Black Forest Labs' reference code drops the tokens past 512; ComfyUI keeps them all: the diffusion model reads every list, so they count, though how much past 512 is not documented. They change none of the lists before them, since Qwen3 reads left to right.
* **One pass (b):** Qwen3-4B (36 layers, 4.0 billion weights) reads the 512 tokens at once, like the prefill of a chat, and each token's list of 2,560 numbers is updated layer after layer (see [Transformer](../model/inside-a-model/transformer.md)).
* **Three layers kept (c):** For each token, the lists of layers 9, 18 and 27 are placed end to end: 7,680 numbers per token, 512 lists in all. Nothing is written: the output table, which a chat would use to score the next token, plays no part.
* **Why those layers:** A quarter, half and three quarters of the 36 layers, fixed in Black Forest Labs' code for this model; FLUX.2 \[dev] keeps layers 10, 20 and 30 of its 40-layer Mistral encoder. The code gives no reason. A common one: the last layers specialise in predicting the next token, while earlier ones hold more of the meaning.
* **What a list holds:** What a token means in this prompt, from the tokens before it: Qwen3 reads left to right, so the list of " fox" carries "a red", and the list of " light" the whole prompt. It is not looked up in a table: in another prompt, " fox" gets another list.

The encoder runs once per picture; the diffusion model reads its 512 lists again at every step.

### The latent space

Diffusion runs on a compressed form of the picture, the **latent**, not on its pixels. The **VAE** (variational autoencoder, a small model of its own) translates between the two.

<figure><img src="../../.gitbook/assets/7.image-and-video_ai-image-latent_v2.png" alt=""><figcaption></figcaption></figure>

* **A pixel (A):** Three numbers from 0 to 255, for the red, green and blue lights of a screen: orange fur is a lot of red, some green, little blue. A 1024 × 1024 picture is 3,145,728 numbers.
* **The latent (B):** FLUX.2's VAE turns each square of 8 × 8 pixels into 32 numbers: 128 × 128 × 32 = 524,288, 6 times fewer, and every step runs on those. Each model family has its own VAE: Flux.1 and SD3 keep 16 numbers per position, Stable Diffusion 1.5 only 4, with less detail kept for the decoder to rebuild.
* **One position (C):** One of the 128 × 128 positions of B: 32 numbers for a square of 8 × 8 pixels, which take 192. Those 32 numbers are neither colours nor pixels but the VAE's own code: the encoder computes them from each picture, and training fixed only the VAE's weights. The decoder turns them back into pixels, close to the original but not exact.
* **Why a latent:** 6 times fewer numbers, so every step is cheaper. Some detail is lost on the way; the VAE learned to keep what the eye sees, and the decoder redraws the fine texture. The 32 numbers per position are the VAE's design (16 in Flux.1).
* **How the VAE learns:** At the lab, before the diffusion model, the encoder turns photos into latents and the decoder rebuilds them; the gap between photo and rebuilt photo corrects both. Its weights are then fixed, and the diffusion model is trained on its latents, changing only its own weights.
* **One VAE per family:** A model reads only latents from the VAE it was trained with. FLUX.2 \[dev], FLUX.2 \[klein] and FLUX 3 Image Klein (October 2026) share one file, `flux2-vae.safetensors`; another family's VAE gives garbled colours or fails to load.

Text-to-image runs only the decoder, once. The encoder turns photos into latents: in training, and when a photo is edited or used as a reference.

### The diffusion model

In recent image models, the diffusion model is a transformer, the same kind of model as a language model, working on patches of the latent: a **diffusion transformer** (DiT), which replaced the older U-Net (see [Transformer › Other designs](../model/inside-a-model/transformer.md#other-designs)). It reads the whole latent and the prompt at once and returns a prediction for every number of the latent.

<figure><img src="../../.gitbook/assets/8.image-and-video_ai-image-dit_v1.png" alt=""><figcaption></figcaption></figure>

* **Patches:** The latent is cut into patches of 2 × 2 positions; each patch, 2 × 2 × 32 = 128 numbers, is one **image token**, and covers 16 × 16 pixels of the picture: 64 × 64 = 4,096 of them. The small squares of the latent are not pixels, and an image token is a list computed from the latent, not an entry of a vocabulary like a text [token](text-generation/tokens.md). In a multimodal language model, an image token is computed once from a patch of a photo, and the model only reads it (see [Multimodal models](multimodal-models.md)).
* **The prompt and the level:** The text encoder's 512 lists enter as prompt tokens, and the noise level of the step (1.00, 0.97…) goes to every block, so the model knows how much of the latent is noise.
* **Blocks:** Each token becomes a list of 3,072 numbers, through one input table for image tokens (128 → 3,072) and another for prompt tokens (7,680 → 3,072). The 5 double blocks come first, one after the other, each with its own weights; in each, image tokens and prompt tokens have their own tables (q, k and v, then o and the feed-forward part) but one shared attention, where every token reads every other, both ways; then come the 20 single blocks, each with its own weights, which put both kinds in one row, 4,608 tokens, with one set of tables each. Of the 3.88 billion weights, 1.23 billion are in the double blocks and 2.45 billion in the single ones.
* **Out:** The image tokens go back to 128 numbers each and are put back in place, 128 × 128 × 32: the prediction that the step uses.
* **What repeats:** All 4,608 tokens go through each block together, not one patch at a time, so a pass reads each block's weights once. Per picture, the weights are read once per pass: 4 times for klein 4B, 100 times for its base.

The table in the diagram sets it against a language model. There is no KV cache, because every image token changes at every step; and each pass computes 4,608 tokens for one read of the weights, like a prefill, so the cores set the speed rather than the memory (see [prefill and decode](text-generation/#prefill-and-decode)).

### Video

Video models run the same pipeline on a block of frames: the latent holds every frame, and all of them are denoised together, so they stay consistent over time.

<figure><img src="../../.gitbook/assets/9.image-and-video_ai-video-block_v2.png" alt=""><figcaption></figcaption></figure>

* **Example:** Wan 2.2 TI2V-5B (Alibaba, July 2025) makes 121 frames of 1280 × 704 at 24 fps: 5 seconds.
* **Compression:** Its VAE compresses time and space at once: every 4 frames become 1 latent frame (a grouping in time, unrelated to the 4 steps of FLUX.2 \[klein]), and each side is divided by 16. The first frame is kept alone, so a video can start from one picture: 1 + 120 ÷ 4 = 31 latent frames of 80 × 44 positions, 48 numbers each. Patches of 2 × 2 make 31 × 40 × 22 = 27,280 video tokens.
* **Why a block:** Denoised one by one, each frame would drift on its own: flicker, objects and faces changing between frames. In the block, attention links every token of every frame.
* **Cost:** Attention compares every token with every other: 27,280 × 27,280, about 744 million pairs per head and block, 44 times the 16.8 million of a 1024 × 1024 FLUX.2 picture. Wan's README gives under 9 minutes for 5 seconds of 720p on an RTX 4090, and the model fits 8 GB of VRAM with ComfyUI's offloading (see [GPU & memory](gpu-and-memory/)).
* **Two experts:** Wan 2.2's larger models (A14B) use two diffusion models of 14B each, one for the high-noise steps (the layout), one for the low-noise steps (the details), swapped once during the run. They are not the experts of [Mixture of experts](../model/inside-a-model/mixture-of-experts.md), which a router picks for each token.
* **Longer videos:** A block holds a few seconds. Research models go on chunk by chunk: each chunk, 3 latent frames (about 12 frames) in Self Forcing, built on Wan 2.1, is denoised as a block and reads the earlier ones through a KV cache, as a language model reads its text. The hard part is drift, since small errors add up from chunk to chunk; methods such as Self Forcing train the model on its own earlier chunks, and Self-Forcing++ reports videos of up to four minutes.

Video LoRAs such as "lightning" variants cut the number of steps to about 4 (see [LoRA](../model/lora.md)). Wan 2.2 is the last open-weight Wan: Wan 3.0 (August 2026) is served only through Alibaba's API.

### The numbers of the pipeline

Every real number of this page, followed from the latent and the prompt to the picture, each box coloured by who sets it: you in the workflow, Black Forest Labs in the model's design, training in the weights, or the computation for each picture.

<figure><img src="../../.gitbook/assets/10.image-and-video_ai-image-numbers_v1.png" alt=""><figcaption></figcaption></figure>

### Resources

* ComfyUI: [documentation](https://docs.comfy.org) | [FLUX.2 \[klein\] tutorial](https://docs.comfy.org/tutorials/flux/flux-2-klein) | [Wan 2.2 tutorial](https://docs.comfy.org/tutorials/video/wan/wan2_2)
* Models: [FLUX.2 \[klein\] 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | [FLUX.2 \[klein\] base 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-4B) | [FLUX.2 reference code](https://github.com/black-forest-labs/flux2) | [Wan 2.2](https://github.com/Wan-Video/Wan2.2)
* Papers: [DDPM, Ho et al. 2020](https://arxiv.org/abs/2006.11239) | [Latent diffusion, Rombach et al. 2022](https://arxiv.org/abs/2112.10752) | [Classifier-free guidance, Ho & Salimans 2022](https://arxiv.org/abs/2207.12598) | [DiT, Peebles & Xie 2023](https://arxiv.org/abs/2212.09748) | [Rectified flow transformers (SD3), Esser et al. 2024](https://arxiv.org/abs/2403.03206) | [Wan, 2025](https://arxiv.org/abs/2503.20314) | [TeaCache, Liu et al. 2024](https://arxiv.org/abs/2411.19108) | [Self Forcing, Huang et al. 2025](https://arxiv.org/abs/2506.08009) | [Self-Forcing++, 2025](https://arxiv.org/abs/2510.02283)
* Photo in the diagrams: Chelsea the cat, [scikit-image sample data](https://scikit-image.org/docs/stable/api/skimage.data.html), CC0.
