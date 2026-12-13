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

# Multimodal models

A **multimodal model** takes in more than one kind of data, such as text and pictures, each turned into lists of numbers that the language model reads. On the [Inference](./) map, this page zooms on the photo input, beside the text loop. The example is Qwen3.5-9B, which reads pictures and video, with its vision encoder file in [llama.cpp](https://github.com/ggml-org/llama.cpp)'s server on an RTX 5090, asked "What is written on this note?" about a phone photo of an index card, with thinking off.

{% hint style="info" %}
**An image token is a list of numbers computed from a piece of the picture, not a word.** The vision encoder and the projector compute it for each picture; it takes a place in the [context window](text-generation/#the-context-window) like a text token, but has no token number and is not in the vocabulary. The model reads pictures; making them is another job (see [Image & video](image-and-video.md)).
{% endhint %}

### The map

The photo goes through the vision encoder and the projector before the language model reads it; after that, prefill and the loop run as for text. Each coloured dashed border is a part that a later section opens.

<figure><img src="../../.gitbook/assets/0.multimodal-models_ai-multimodal-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **Resize:** The engine shrinks the photo, 4032 × 3024 pixels, to 1696 × 1248. Both sides are counted in squares of 32 pixels, 53 by 39, and llama.cpp allows at most 2,116 squares by default (see [How many image tokens](multimodal-models.md#how-many-image-tokens)).
2. **Patches:** It cuts the picture into squares of 16 × 16 pixels, the **patches**: 1696 ÷ 16 = 106 across, 1248 ÷ 16 = 78 down, 8,268 in all.
3. **Encode:** The **vision encoder**, a small transformer of 27 layers, turns each patch into a list of 1,152 numbers that describes it with what lies around it.
4. **Merge:** The lists of every 2 × 2 neighbouring patches (one square of 32 × 32 pixels) are put end to end: 2,067 lists of 4 × 1,152 = 4,608 numbers.
5. **Project:** The **projector**, two tables, mixes the four lists of each square into one list of 4,096 numbers that this language model has learned to read: 2,067 **image tokens** (see [From pixels to image tokens](multimodal-models.md#from-pixels-to-image-tokens)).
6. **The window:** The photo takes 2,067 places, between two markers; with the question and the template, the prompt fills 2,088 (see [Inside the window](multimodal-models.md#inside-the-window)).
7. **The answer:** The language model reads the 2,088 places at once, then writes "237 × 486 = ?" one token per turn, as for a text question (see [Text generation](text-generation/)). Working out the product would take thinking (see [Reasoning](text-generation/reasoning.md)).

The encoder and the projector sit in a second file, `mmproj`, 0.92 GB beside the 6.17 GB of the language model. Llama 3.1 8B, the example of the earlier pages, has none and reads text only (see [Other ways in](multimodal-models.md#other-ways-in)).

### From pixels to image tokens

The language model reads lists of 4,096 numbers. A word gets its list from a row of the token table; a picture has no token number, so the vision encoder and the **projector** compute its lists. The diagram zooms on steps 2 to 5 of the map.

<figure><img src="../../.gitbook/assets/1.multimodal-models_ai-multimodal-encoder_v1.png" alt=""><figcaption></figcaption></figure>

* **A, the goal:** Every place of the window holds a list of 4,096 numbers, the only kind the 32 layers read (see [how the tables connect](../model/inside-a-model/#how-the-tables-connect)). They are decimals, positive or negative, mostly close to 0, not chances. For a word, the list starts as a copy of a row of the token table, whose numbers are weights set in training; for a picture, steps 2 to 5 compute 2,067 lists from the pixels. Either way the layers then change the list, never the tables.
* **2, patches:** The encoder reads a picture as a row of patches, as a language model reads a row of tokens. Its patch table was made for video and takes a patch from two frames at once, 2 × 768 colour values; a photo is given twice, which adds nothing but fits the table. It turns the 1,536 numbers into a list of 1,152, the width of every list in the encoder, a design choice (the shape of Google's SigLIP So400m encoder); each list also learns its patch's row and column.
* **3, encode:** In each of the 27 layers, attention lets every patch take in all the others, so its list comes to describe what the patch shows in context, such as part of a digit (see [Transformer](../model/inside-a-model/transformer.md)). The encoder runs once per picture, with no loop, and does not see the question.
*   **4, merge:** The lists of 2 × 2 neighbouring patches are put one after the other, with no number changed: 4 × 1,152 = 4,608. 8,268 ÷ 4 = 2,067 lists, four times fewer places in the window and in the [KV cache](text-generation/kv-cache.md).

    <figure><img src="../../.gitbook/assets/2.multimodal-models_ai-multimodal-project_v1.png" alt=""><figcaption></figcaption></figure>
* **5, project:** The projector's two tables mix the four lists of a square into one image token, in the numbers this language model learned to read. The encoder learns pictures, often apart and before: Google trained SigLIP with a second encoder, for text, on batches of thousands of pictures, each with its own caption. Every picture's list is multiplied number by number with every caption's of the batch, the products added up, then squashed between 0 and 1 by a fixed curve (the sigmoid): the score should be 1 for its own caption and 0 for the others. Only the picture encoder is kept, and it knows nothing of the language model, so one can serve several (Gemma 3 4B, 12B and 27B share one). The projector learns with one language model, until that model, reading its lists, writes the right caption.

The tables of steps 2 to 5 hold 456 million weights, a file of 0.92 GB at 16 bits, beside the 9 billion weights of the language model. In Qwen's own release they sit in the same files as the language model; llama.cpp's converter puts them in a file of their own, loaded with `--mmproj`.

<details>

<summary>The command</summary>

```
llama-server -m Qwen_Qwen3.5-9B-Q4_K_M.gguf --mmproj mmproj-Qwen3.5-9B-f16.gguf
```

The name of the `mmproj` file varies with whoever converted it; it must come from the same model as the main file. Without it, llama.cpp refuses a picture with "image input is not supported".

</details>

### Inside the window

Image tokens take places in the window like text tokens, and the layers then treat both alike, with two differences: an image token has no number, and its position has three parts. The diagram zooms on step 6 of the map.

<figure><img src="../../.gitbook/assets/3.multimodal-models_ai-multimodal-window_v1.png" alt=""><figcaption></figcaption></figure>

* **A, the prompt:** The engine writes `<|vision_start|>` (248053), the 2,067 image tokens and `<|vision_end|>` (248054) where the photo was in the message. With the 7 tokens of the question and the template, the prompt fills 2,088 places, all read before the first word ([prefill](text-generation/#prefill-and-decode)); without the photo it would fill 21.
* **B, two ways to a list:** A text token's list is a row of the token table, copied by its number; an image token's list is computed for this picture. From there, the 32 layers treat both alike. The model writes only text: its output table scores the 248,320 tokens of the vocabulary, and image tokens have no row there.
* **C, what it is and where it sits:** A text token's number says what it is; its position, counted by the engine as it lays out the prompt, says where it sits (see [Position](../model/inside-a-model/transformer.md#position)). Attention alone reads the earlier places as a set: positions give it the order, and an image token gets three, time, row and column, so the layers can tell which squares sit side by side and which above each other. Nothing is stored: at every token it writes, the model reads all the image tokens again from the KV cache, their keys already turned by their positions.

On [Image & video](image-and-video.md), an image token is something else: a patch of the latent that the diffusion model rewrites at every step. Here it is computed once from the photo, and the language model only reads it.

### How many image tokens

The number of image tokens per picture is a design choice: it sets how much detail the model sees and how many places the picture fills. The diagram zooms on step 1 of the map, where the photo is resized.

<figure><img src="../../.gitbook/assets/4.multimodal-models_ai-multimodal-count_v1.png" alt=""><figcaption></figcaption></figure>

* **A, one photo, two models:** Qwen3.5-9B keeps the photo's shape and makes one image token per 32 × 32 pixels: 2,067. Gemma 3 4B, the example of the Inference map, squashes every picture to 896 × 896 and averages every 4 × 4 patches: 256 image tokens, always, to keep pictures cheap; pan & scan, an option, adds crops of 256 tokens each.
* **B, one per area:** llama.cpp rounds each side to a multiple of 32 and counts one image token per 32 × 32 square; from 8 to 2,116 tokens it keeps that size, above it divides both sides by one factor. A 256 × 256 icon gives 64 tokens and a 1280 × 800 screenshot 1,000, both kept; the phone photo would give 11,907, so it becomes 1696 × 1248, and a 6000 × 2000 panorama 2528 × 832. The cap of 2,116 is llama.cpp's default for Qwen's vision models (`--image-max-tokens` changes it) and applies to each picture: several pictures fill the window side by side.
* **C, video:** For Qwen3.5, llama.cpp keeps 2 frames per second, the rate of Qwen's own processor, and the encoder reads them two at a time, so a patch sees what moved: 10 seconds of phone video make 10 groups of 1,196 image tokens, with the time written as text before each group. All the frames of one video share at most 25.2 million pixels, a setting of Qwen's processor: a longer video gets smaller frames (608 × 320 for one minute, 224 × 128 for ten) and never more than 12,288 image tokens. The budget is per video, not per prompt.
* **D, on an API:** Image tokens are billed as input tokens, counted after shrinking. Claude counts one per 28 × 28 pixels and shrinks a picture above 1,568 tokens (4,784 on its high-resolution models) first, so a 4K screenshot costs no more than a smaller one. Gemini reads a video file itself, one frame per second by default, 66 or 258 tokens a frame plus 32 per second of sound.

More image tokens show finer detail, such as small text or the lines of a chart, at the cost of a longer prefill and more of the window. Lowering `--image-max-tokens` trades detail for speed.

### Other ways in

An encoder and a projector, as above, are one way into a language model among several, for pictures and for sound. The diagram zooms on the two files of the map.

<figure><img src="../../.gitbook/assets/5.multimodal-models_ai-multimodal-ways_v1.png" alt=""><figcaption></figcaption></figure>

* **A, no way in:** Llama 3.1 8B was trained on text only: no encoder was trained with it, and llama.cpp refuses a picture.
* **B, who learns what:** A frozen encoder keeps its weights but runs at every training step, while the projector and the language model learn from its lists (LLaVA, Gemma 3). Qwen3-VL joined an encoder and a text model, both trained before: first only the projector learned, then all three. Qwen3.5 learned text, pictures and video together from the start, which Alibaba calls early fusion. Freezing costs less and reuses what the encoder knows; training together lets the model learn both as one (see [How a model learns](../model/how-a-model-learns.md)).
* **C, without an encoder:** Fuyu-8B turns each patch of 30 × 30 pixels into one image token with a single table of 11 million weights, so steps 3 to 5 become one table and the language model's own layers do the encoder's work. Chameleon's image tokenizer replaces each 16 × 16 square of a 512 × 512 picture with one of 8,192 learned codes, patterns rather than colours, which are tokens of its vocabulary: the model can write them too, and the tokenizer's decoder turns them back into a picture, but small text is lost.
* **D, sound:** A voice app can pass speech to a speech-to-text model and give a text-only model the transcript, which loses the tone of voice. An audio encoder instead makes **audio tokens**, 12.5 per second in Voxtral, read like image tokens; Qwen3-Omni and Gemma 4 read sound too, and models that also answer by voice are on [Audio & speech](audio-and-speech.md). Qwen3.5-9B reads no sound.

Reading a picture is not making one: pictures are made by diffusion models (see [Image & video](image-and-video.md)). A few models write image tokens themselves: Chameleon, and Tencent's HunyuanImage 3.0, with open weights; OpenAI has not said how GPT Image 2 (April 2026), the image model of ChatGPT, works.

### Resources

* Model: [Qwen3.5-9B model card](https://huggingface.co/Qwen/Qwen3.5-9B) (early fusion) | [config.json](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/config.json) (the encoder: 27 layers, lists of 1,152, patches of 16, merge 2 × 2, lists of 4,096 out; the image token numbers) | [preprocessor\_config.json](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/preprocessor_config.json) (64 to 16,384 tokens) | [Alibaba, Qwen3.5: Towards Native Multimodal Agents](https://www.alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894) | [Qwen3-VL Technical Report](https://arxiv.org/abs/2511.21631) (2025: a SigLIP-2 encoder, the 2 × 2 merger, training in stages)
* llama.cpp: [multimodal support](https://github.com/ggml-org/llama.cpp/tree/master/tools/mtmd) (`mmproj`, the encoders, the resizing of Qwen-VL pictures, video frames and time stamps) | [command-line options](https://github.com/ggml-org/llama.cpp/blob/master/common/arg.cpp) (`--mmproj`, `--image-min-tokens`, `--image-max-tokens`, `--video-fps`)
* Gemma 3: [Gemma 3 Technical Report](https://arxiv.org/abs/2503.19786) (SigLIP, frozen; 896 × 896; 256 vectors; pan & scan) | [Google, What's new in Gemma 3](https://developers.googleblog.com/en/gemma-explained-whats-new-in-gemma-3)
* Research: [Dosovitskiy et al., An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929) (2020, the vision transformer) | [Alabdulmohsin et al., Getting ViT in Shape](https://arxiv.org/abs/2305.13035) (2023, the SoViT-400m shape of SigLIP So400m) | [Liu et al., Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) (2023, LLaVA) | [Wang et al., Qwen2-VL](https://arxiv.org/abs/2409.12191) (2024, positions in time, rows and columns) | [Adept, Fuyu-8B](https://huggingface.co/adept/fuyu-8b) (2023, no image encoder) | [Chameleon Team, Chameleon](https://arxiv.org/abs/2405.09818) (2024, image codes in the vocabulary) | [Mistral, Voxtral](https://arxiv.org/abs/2507.13264) (2025, an audio encoder) | [HunyuanImage 3.0 Technical Report](https://arxiv.org/abs/2509.23951) (2025)
* APIs: [Google, Gemini video understanding](https://ai.google.dev/gemini-api/docs/generate-content/video-understanding) (1 frame per second, 66 or 258 tokens a frame) | [Claude, vision](https://platform.claude.com/docs/en/build-with-claude/vision) (one token per 28 × 28 pixels) | [Claude, coordinates and bounding boxes](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates) (how a picture is shrunk before it is counted) | [TechCrunch on ChatGPT Images 2.0](https://techcrunch.com/2026/04/21/chatgpts-new-images-2-0-model-is-surprisingly-good-at-generating-text/) (OpenAI did not say how the model works)
