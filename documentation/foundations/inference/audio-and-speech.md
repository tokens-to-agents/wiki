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

# Audio & Speech

Sound reaches a language model as numbers and leaves it as numbers. On the [Inference](./) map, this page zooms on the speech input and output, at both ends of the text loop. The example is LFM3-Audio-2B (Liquid AI, October 2026), a model that reads sound and answers in text and speech, in [llama.cpp](https://github.com/ggml-org/llama.cpp)'s server on an RTX 5090, asked aloud "What is the capital of France?".

{% hint style="info" %}
**Audio token, audio frame.** An **audio token** is what a model reads: a list of numbers computed from 80 ms of sound, with no token number, like an image token. An **audio frame** is what a model that speaks writes: 12 codes for 80 ms of its voice. Other sources call both "audio tokens". The **window** is, as everywhere on this wiki, the list of places the model reads; the 25-ms pieces of sound that audio code also calls windows are called **slices** here.
{% endhint %}

### The map

The sound goes through the audio encoder before the language model reads it; the answer comes back as text tokens and audio frames, which the codec decoder turns into sound. Each coloured dashed border is a part that a later section opens.

<figure><img src="../../.gitbook/assets/0.audio-and-speech_ai-audio-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **Record:** The app sends the microphone's sound as it comes: 16,000 samples a second (the design), 32,000 for the 2.0 s question (see [Sound as numbers](audio-and-speech.md#sound-as-numbers)).
2. **Spectrogram:** Every 10 ms, the engine measures how loud each pitch is, in 128 bands: 199 columns of 128 numbers.
3. **Encode:** The **audio encoder** and its projector turn every 8 columns, 80 ms of sound, into one list of 2,048 numbers: 25 **audio tokens** (see [Audio tokens](audio-and-speech.md#audio-tokens)).
4. **The window:** The engine builds the places the model reads in two parts: **I**, the prompt, places 1 to 35, with the 25 audio tokens (see [The window](audio-and-speech.md#the-window)); **II**, the answer, one place more at each turn. Turn 1 reads places 1 to 35 at once ([prefill](text-generation/#prefill-and-decode)) and writes 36; every later turn reads all the places so far and writes the next, so the model knows what it has already said.
5. **One turn:** The language model, 24 layers, makes the **final list** at the last place read: what should come next. llama.cpp counts the turns, 6 text then 12 audio (the design), and gives it to the output table, as on [Text generation](text-generation/), or to the depth decoder (see [Speech out](audio-and-speech.md#speech-out)).
6. **Pick the codes:** On an audio turn, the **depth decoder** scores 12 slots and the sampler draws one **code** in each: one **audio frame**, 80 ms of voice.
7. **Decode:** The **codec decoder** turns each audio frame into 80 ms of sound, which the app plays. Each text token or audio frame is also written at the next place of II.

The encoder, the projector, the depth decoder and the codec decoder sit in the `mmproj` file (285 million weights; the language model has 1.73 billion). At your next message, the engine keeps the 67 places (the KV cache) and adds the new ones after them. The voice app of the Inference map works another way, three models with only text between them (see [Speech to text](audio-and-speech.md#speech-to-text)); who waits for whom is in [Real-time voice](audio-and-speech.md#real-time-voice).

### Sound as numbers

A microphone gives samples; the engine turns them into a spectrogram: every 10 ms, how loud each pitch is, the same numbers for the same sound. The diagrams zoom on steps 1 and 2 of the map.

<figure><img src="../../.gitbook/assets/1.audio-and-speech_ai-audio-sound_v1.png" alt=""><figcaption></figcaption></figure>

* **A, pitch and loudness:** **Pitch** is how fast the air vibrates, in hertz (Hz): 200 Hz is low, 1,000 Hz higher. **Loudness** is how far it moves. A voice holds many pitches at once, from about 100 to 8,000 Hz; which ones are loud tells "a" from "o", and one voice from another.
* **B, samples:** A sample is the air pressure at the microphone at one instant, a decimal between -1 and 1. LFM3-Audio-2B and Whisper take 16,000 a second (the design; music uses 44,100): 2.0 s × 16,000 = 32,000 samples.
  * **Why 16,000, not 8,000:** a pitch is kept only with two samples per vibration, one up and one down. At 8,000 a second, an 8,000 Hz pitch gets one sample per vibration and becomes a flat line.
* **C, why not the samples:** The same sound cut 1 ms later gives other samples, but the same loudness per pitch. A model reading samples would have to learn that two lists are one sound; the spectrogram gives the same numbers for the same sound.
* **D, slices:** The engine cuts the sound into **slices** of 400 samples (25 ms), one every 160 samples (10 ms); each slice becomes one column of the spectrogram.
  * **Why 199 columns:** 1 + (32,000 − 400) ÷ 160 = 198.5, rounded up; the last slice is completed with silence. A 200th slice would start at 31,840, with only 160 samples of sound left.
  * **Why they overlap:** E1 fades each slice's edges, so every sample must also fall near the middle of another slice.

The next diagram opens column 21, orange on the spectrogram.

<figure><img src="../../.gitbook/assets/2.audio-and-speech_ai-audio-column_v1.png" alt=""><figcaption></figcaption></figure>

* **E, one column, step by step**, for slice 21 (samples 3,200 to 3,599):
  * **E1, fade the edges:** each sample is multiplied by the Hann curve, 0 at the ends and 1 in the middle; a sharp cut would read as high pitches that are not in the voice.
  * **E2, how loud each pitch is:** a **Fourier transform** measures how much the slice looks like each pitch, every 40 Hz from 0 to 8,000 (201 numbers); here the loudest is 640 Hz.
  * **E3, 128 bands:** the 201 pitches are added into 128 bands, narrow at low pitch and wide at high pitch, as the ear hears them (the **mel scale**).
  * **E4, the logarithm:** log10 turns each × 10 of energy into + 1, as the ear hears loudness; LFM3-Audio then computes (v + 4) ÷ 4. Band 6 gives 0.72, one of the column's 128 numbers.

None of this is learned: the rate, the slices, the bands and the scaling are fixed settings, run by the engine; Whisper large-v3 uses the same ones, with its own last step.

### Speech to text

A **speech-to-text** model writes down the words it hears, and a text model then reads them like typed text. This is the voice app of the Inference map, three models in a row; the diagram zooms on that pipeline.

<figure><img src="../../.gitbook/assets/3.audio-and-speech_ai-audio-stt_v1 (1).png" alt=""><figcaption></figcaption></figure>

* **A, 30 s of spectrogram:** Whisper large-v3 (OpenAI, 2023) always reads 30 s, the length it learned on: 3,000 columns, silence after the 2.0 s. Two convolutions (see [Audio tokens](audio-and-speech.md#audio-tokens)) make 1,500 lists of 1,280 numbers, one per 20 ms; then 32 layers.
* **B, the decoder writes the transcript:** The **decoder**, 32 layers, works like a text model and reads the encoder's 1,500 lists at every layer (the 2017 design, see [Transformer](../model/inside-a-model/transformer.md#other-designs)). Its output table scores Whisper's own 51,866 tokens and the sampler takes the top one (temperature 0, raised step by step when the text comes out repetitive or unlikely).
* **C, then a text model and a voice:** The transcript is cut into the text model's own tokens and answered as on [Text generation](text-generation/). A **text-to-speech** model, learned on texts with their recordings, then reads the answer aloud; many write codec codes, as in [Speech out](audio-and-speech.md#speech-out).

Only words pass between the models: the tone, the voice and the sounds around are lost, and each model waits for the one before, several seconds in a typical pipeline according to Moshi's authors.

### Audio tokens

An **audio encoder** lets the language model read the sound itself: 25 places of 2,048 numbers for 2.0 s, instead of 199 raw columns. The diagram zooms on step 3 of the map.

<figure><img src="../../.gitbook/assets/4.audio-and-speech_ai-audio-in_v1.png" alt=""><figcaption></figcaption></figure>

* **A, why an encoder:** Every place of the window holds 2,048 numbers. The 199 columns are too many and too narrow, raw 10-ms measures; the encoder's lists already tell the sounds of speech, the voice and its tone apart.
* **B, three convolutions:** A **convolution** here is a sliding weighted sum, not the everyday word. Each one halves the columns and the bands with a step of 2: 199 × 128, 100 × 64, 50 × 32, then 25 × 16 (2 × 2 × 2 = 8).
  * **Step 1:** a table of 3 × 3 weights sits on 9 numbers of the spectrogram. The weights are learned (mint, in the `mmproj` file); the diagram's are example values.
  * **Step 2:** each number times its weight, the 9 products added: one number, 0.44.
  * **Step 3:** 0.44 goes in one square of row 2; the table moves two squares on and makes the next.
  * **256 tables:** each slides over the whole spectrogram with its own weights, so each square of row 2 holds 256 numbers. Convolutions 2 and 3 work the same way on the row before.
  * **What for:** each number sums a patch of neighbours in time and pitch, so it reacts to a pattern: a rising pitch, a hiss, a pause.
* **C, one list per column:** A column of the last row, 16 bands of 256 numbers, is laid end to end into 4,096 numbers, which a table turns into 768. The encoder's 17 layers let each list take in the 2.56 s before it, never later, so the engine can encode while you speak; the projector widens each list to 2,048.
* **D, how many:** 12.5 audio tokens a second (100 columns ÷ 8), pauses included: 25 for 2.0 s, 750 for a minute. The window holds 32,768 places, so 32,768 ÷ 12.5 = 2,621 s, about 43 minutes of sound at most.

Voxtral (Mistral, 2025) also makes 12.5 audio tokens a second, from the encoder of Whisper; Qwen3-Omni and Gemma 4 read sound through an encoder as well.

### The window

The **window** is the list of places the engine gives the language model to read; the app never sees it. The app sends the sound and asks for an answer in text and sound, and llama.cpp builds the window. The diagram zooms on step 4 of the map, part I.

<figure><img src="../../.gitbook/assets/5.audio-and-speech_ai-audio-window_v1.png" alt=""><figcaption></figcaption></figure>

* **E, place by place:** Places 1 to 4 and 30 to 35 are the chat template; places 5 to 29 hold the 25 audio tokens, where the template has one `<|audio|>` marker. Place 35, `<|mixed_start|>`, is added by llama.cpp's server (the engine, not your app) because the app asked for text and sound. The 35 places are read at once at turn 1 ([prefill](text-generation/#prefill-and-decode)).
* **F, typed against spoken:** Typed, the question is 7 text tokens; spoken, 25 audio tokens. Inside the model both are lists of 2,048: a text token picks its list in the token table (see [Tokens](text-generation/tokens.md)); an audio token already is one, with no number (see [Multimodal models](multimodal-models.md#other-ways-in)). Sound costs 12.5 places a second, whatever is said; in exchange the places hold how the words were said (see [the context window](text-generation/#the-context-window)).

### Speech out

A model that speaks writes **audio frames** instead of samples: 12 codes per 80 ms, which a separate **codec** turns into sound. The diagram zooms on step 4, part II, and on steps 5 to 7 of the map.

<figure><img src="../../.gitbook/assets/6.audio-and-speech_ai-audio-out_v1.png" alt=""><figcaption></figcaption></figure>

* **A, the answer, place by place:** In the order written: 6 words as text (places 36 to 41), 12 audio frames saying them (42 to 53), "." and `<|text_end|>`, then 11 audio frames and the end frame (up to place 67); `<|im_end|>` takes no place. The voice runs behind the text: " Paris" is written at place 41 and spoken in audio frames 18 to 23. The green lines mark where each word starts.
* **B, the rhythm:** 6 text turns, then 12 audio turns, then only audio turns once the text has ended: the design, the same for every answer; that " Paris" is the 6th token is chance. In the longer answer, the text ends while the voice still has ", which is also its largest city." to say, so about 28 audio frames follow alone. Liquid chose this rhythm to keep the text ahead and the first sound early.
* **C, a codebook:** Each of the 12 slots has its own **codebook**, a vocabulary of 2,017 rows; a **code** is the number of one row, as a token number is. Row 2,016 means "the speech ends here".
  * **What a row stands for:** 4 values between −1 and 1, read from four dials of 8, 7, 6 and 6 positions counted like an odometer: row 1507 gives positions 3, 6, 2, 4, so −0.25, 1.00, −0.33, 0.33.
  * **A fixed rule:** never learned and nothing stored per row; the codec decoder computes it at every code, so 1507 always gives the same values.
  * **Why 4 values:** the codec's encoder (LiquidCodec, 74 million weights) learned to describe 80 ms of voice with 12 groups of 4 values, each rounded to a dial position, so each group is a row the model can pick like a word.
* **D, one turn:** At turn 7, the model reads places 1 to 41 and makes the **final list** at place 41: what should come next (see [Inside a model](../model/inside-a-model/#from-the-final-list-to-percentages)). It is not the row of " Paris" in the token table.
  * **Who decides text or audio:** llama.cpp, by counting the turns. The model learned the rhythm and only decides when the voice ends, by writing the end frame.
  * **Text turn:** the output table scores 128,000 tokens and the sampler picks one.
  * **Audio turn:** a table splits the final list into 12 lists, and the **depth decoder** gives each slot 2,017 scores, one per row of its codebook. The codebook lists the rows; it picks none.
  * **Three passes, inside turn 7:** the sampler draws 4 slots, weighted by their scores (temperature 1.0, among the 128 best; see [Sampling](text-generation/sampling.md)). Those codes stay fixed, the depth decoder scores the slots still empty, and two more passes fill all 12.
  * **Turn 8:** reads place 42, which holds audio frame 1, and writes audio frame 2 the same way.
* **E, two ways:**
  * **Read back:** at every later turn, place 42 is read as one list: its 12 codes pick 12 rows of a learned table \[24,204 × 2,048], added up, as a text token picks one row of the token table.
  * **Played:** the 12 codes give 48 values (C), which the codec decoder turns into 80 ms of sound, 24,000 × 0.08 = 1,920 samples. It only converts: the voice and the tone are in the codes the model picked.

A **text-to-speech** model writes audio frames without the text turns: LFM3-Audio-2B does it with another system prompt, and llama.cpp runs a dozen such models (`llama-tts`, or the server's `/v1/audio/speech`). Song models such as YuE2 and MiniMax Music 3 write codes too, then turn them into sound through a flow-matching step close to the diffusion of [Image & video](image-and-video.md).

### Real-time voice

People leave about a quarter of a second between turns in a conversation; the designs differ in who waits for whom. The diagram zooms on the lanes between the app and the engine.

<figure><img src="../../.gitbook/assets/7.audio-and-speech_ai-audio-realtime_v1.png" alt=""><figcaption></figcaption></figure>

* **Pipeline:** The app must first decide from a pause that you have finished; the three models then run one after the other, several seconds in a typical pipeline.
* **One model, by turns:** Steps 1 to 3 run while you speak: every 80 ms, llama.cpp computes one audio token and writes it into the window, where the model reads it at once. When your turn ends, only places 30 to 35 remain before the answer, whose first text token can come 50 ms later (Liquid).
* **Full duplex:** Moshi (Kyutai, 2024) listens and speaks at once: every 80 ms it reads one frame of your sound and writes one of its own, silence included, so it can say "mm-hm" or be interrupted. Its delay is 160 ms in theory and 200 ms in practice, below the 230 ms people leave on average.

Moshi writes the text of what it is about to say before its codes, its "inner monologue"; Block's Dessa (October 2026, a research preview) drops text altogether. Closed voice models follow the one-model design without publishing its parts: OpenAI's gpt-realtime (August 2025) and GPT-Realtime-2 (May 2026), Google's Gemini 2.5 Flash Native Audio and Gemini 3.8 Live (September 2026).

### Resources

* Model: [LFM3-Audio-2B model card](https://huggingface.co/LiquidAI/LFM3-Audio-2B) (16 kHz in, 24 kHz out, 12 codes per 80 ms, 32K window) | [Liquid AI, LFM3-Audio-2B](https://docs.liquid.ai/lfm/models/lfm3-audio-2b) (interleaved mode, `<|mixed_start|>`, llama.cpp) | [Liquid AI, Introducing LFM3](https://www.liquid.ai/blog/lfm3) (October 2026; time to first token) | [LFM2 Technical Report](https://arxiv.org/abs/2511.23404) (2025; the 6:12 rhythm, chosen to keep the text ahead and the first sound early)
* llama.cpp: [multimodal support](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md) (audio models, `mmproj`) | [text-to-speech](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal/tts.md) (supported models, LFM3-Audio frames, Hibiki) | [server](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) (realtime conversation, full duplex, `/v1/audio/speech`) | [LFM3 converter](https://github.com/ggml-org/llama.cpp/blob/master/conversion/lfm3.py) (the front end, 12 codebooks, levels 8, 7, 6, 6, three passes of 4)
* Whisper: [Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356) (2022) | [Whisper large-v3 model card](https://huggingface.co/openai/whisper-large-v3) (128 bands, 5 million hours) | [openai/whisper](https://github.com/openai/whisper) (30-s windows, 20 ms per encoder list, the temperature fallback, the tokenizer)
* Real time: [Défossez et al., Moshi](https://arxiv.org/abs/2410.00037) (2024: Mimi, inner monologue, 160 and 200 ms) | [Block, Dessa](https://block.xyz/dessa) (October 2026) | [TechCrunch on Dessa](https://techcrunch.com/2026/10/24/blocks-new-voice-model-sounds-eerily-human/)
* Closed models: [OpenAI, Introducing gpt-realtime](https://openai.com/index/introducing-gpt-realtime/) (August 2025: one model instead of a chain) | [OpenAI, Advancing voice intelligence](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api/) (May 2026: GPT-Realtime-2) | [Google, Gemini 3.8 Live and 3.5 Transcribe](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/) (September 2026: native speech-to-speech)
* Research: [Mistral, Voxtral](https://arxiv.org/abs/2507.13264) (2025, an audio encoder from Whisper)
