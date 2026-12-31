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

# Embeddings

This page opens the **Embeddings** boxes of the [RAG](./) map: how a text becomes a list of numbers, and how code compares two lists. It uses the question and the documents of RAG, with a real model, **all-MiniLM-L6-v2**, small and open. Every score on this page is real.

{% hint style="info" %}
**An embedding is a list of numbers that stands for a whole text. Texts about the same thing get lists that are close.** Many articles use the same word for two other lists, those of a single token: its row in the token table of a model (see [Inside a model](../../model/inside-a-model/#how-the-tables-connect)), and its list after the layers. A list of numbers is also called a **vector**.
{% endhint %}

### Why embeddings

The aim is to find the passage that answers a question, even when it uses other words. The program that searches does not understand texts, it can only compare them: so each text is first turned into a list of numbers that stands for its meaning.

<figure><img src="../../../.gitbook/assets/0.embeddings_ai-embeddings-why_v1.png" alt=""><figcaption></figcaption></figure>

* **Compare the words:** The question shares two words with the passage on meeting rooms, "meeting" and "leave", and none with the one that says where bikes go. The wrong passage wins.
* **Compare the lists:** The passage on cyclists has the best score, 0.59, because "bike" and "cyclists" are nearly the same idea.

Four steps of the RAG map do this. What is compared changes from one to the next:

1. **Before everything, at the maker,** the **embedding model** is trained on pairs of texts from the web, and none of yours. It learns to give close lists to texts that go together (see [Where closeness comes from](embeddings.md#where-closeness-comes-from)).
2. **Steps 1b and 2b, nothing is compared.** The model reads one text, alone, and gives its list, as a house has a position on a map without anyone looking at the other houses (see [From a text to one list](embeddings.md#from-a-text-to-one-list)). The lists of the passages go to the store (1c).
3. **Step 2c, the list of the question is compared with the list of one row.** Ordinary code does it, and gives the score of this row, whatever the other rows are (see [Compare two lists](embeddings.md#compare-two-lists)). This comparison is made as many times as there are rows (option 1, the usual choice for thousands of rows, as here), or with a few rows only (option 2, the usual choice for millions; see [The store of lists](embeddings.md#the-store-of-lists)).

* **Around the question:** The target is a simplified picture. The distance to the centre is exact: it is the score. The direction is approximate: a list has 384 numbers, so 384 directions, and paper has two, left-right and up-down. A program has flattened them, as a shadow flattens an object, and passages on the same subject stay side by side.
* **An idea older than chat models:** [word2vec](https://arxiv.org/abs/1301.3781) gave one list per word in 2013, and [Sentence-BERT](https://arxiv.org/abs/1908.10084) one list per sentence in 2019.
* **Without any question,** embeddings also group messages by subject, find duplicates, choose a few [tools](../tool-use/#how-the-model-chooses) among hundreds, or find a photo with words.

### From a text to one list

This section opens steps 1b and 2b. The embedding model is a [transformer](../../model/inside-a-model/transformer.md), like a language model, but it writes nothing: it reads a text and gives one list. It is small, 22.7 million weights against 8.03 billion for Llama 3.1 8B.

<figure><img src="../../../.gitbook/assets/1.embeddings_ai-embeddings-list_v1.png" alt=""><figcaption></figcaption></figure>

1. **Tokens:** The passage is cut into 26 tokens, as in a language model (see [Tokens](../../inference/text-generation/tokens.md)), but with another vocabulary: 30,522 pieces in small letters, against 128,256 for Llama 3.1 8B. So "leave" is number 2681 here and 5387 in Llama.
2. **Layers:** Each token picks its row in the token table, a list of 384 numbers learned in the training, then the 6 layers rework it. Each token looks at all the others, before and after it.
3. **Average:** The 26 lists are added place by place, and divided by 26. At place 0: (0.02 − 0.46 − 0.44 ...) / 26 = −0.018. Other models keep only the list of the last token (see below).
4. **Length 1:** The length is that of an arrow, not the count of the numbers: each number multiplied by itself, the 384 results added, then the square root, here 4.30. Each number is divided by it: −0.018 / 4.30 = −0.004. Only the direction is left. This last list is the embedding of the passage.

* **What the layers bring:** "Leave" has one row in the token table, so the same list in every sentence. After the layers, "leave" in "leave my bike" and in "sick leave" has two lists that have parted (their score is 0.57), while "sick leave" and "annual leave" stay close (0.90; 1 is the same list).
* **Three lists, one name:** Many articles call "embedding" the row of a token in the table (what a piece means alone), the list of a token after the layers (thrown away here), and the list of the whole passage, which is kept. On this page, the word alone is the third one.
* **384 numbers, always,** at places 0 to 383, for 5 tokens or for 256: the maker chose this size in the design. A long text loses more detail, one reason to [cut the documents](./#cut-the-documents).

**Step 3, the average or the last token?** Many recent models are made from a language model, which learned to guess the next token. If a token could look at the one after it, it would only have to copy the answer, so each token looks at those before it (the [causal mask](../../model/inside-a-model/transformer.md#the-map)). Only the last one has read everything, so only its list is kept, with [up to 4,096 numbers](https://huggingface.co/Qwen/Qwen3-Embedding-8B). Nothing else changes: one list comes out, it is divided by its length (step 4), and compared in the same way. For the quality, tests disagree: the average was better in [one study](https://arxiv.org/abs/2511.14868) of language models used without more training, the last token in [another](https://arxiv.org/abs/2512.03514), with a model trained to find pages of documents. So each model is used in the way in which it was trained.

### Compare two lists

This section opens step 2c, for one row of the store at a time. The numbers at the same place in the two lists are multiplied, and the 384 products are added. The result is the score, called **cosine similarity**. The diagram does it for two rows, as examples. This calculation is always the same: options 1 and 2 of [The store of lists](embeddings.md#the-store-of-lists) only change how many rows get a score.

<figure><img src="../../../.gitbook/assets/2.embeddings_ai-embeddings-compare_v1.png" alt=""><figcaption></figcaption></figure>

* **The calculation:** Two numbers of the same sign give a positive product, which raises the sum; opposite signs lower it. For the Montmartre passage, 0.659 − 0.074 = 0.585, shown as 0.59. For the Lyon passage, 0.607 − 0.094 = 0.513.
* **Two places on paper:** A list is an arrow. With places 132 and 234 only, the arrows of the two bike passages are at 13° from that of the question, nearly the same direction, and that of the printer at 89°, nearly a right angle. The sum is 0.022 for Montmartre and 0.017 for Lyon, where the two products add up, and 0.0004 for the printer, where they cancel out. The angle is calculated from it: divide by the lengths of the two arrows, 0.0222 / (0.140 × 0.163) = 0.973, and arccos(0.973) = 13°.
* **The 384 places together** make one arrow in 384 directions. Nobody can draw it, but the angle between two arrows fits on paper: 54° for Montmartre, 59° for Lyon, 88° for the printer. It is calculated in the same way, with nothing to divide, because every arrow has length 1 since step 4: arccos(0.585) = 54°. Light the drawing from above: the score is the length of the shadow of one arrow on the other, 1 for the same direction, and 0 for a right angle. The sum of the products gives this length directly.
* **The words:** A list is also called a **vector**, and its size its number of **dimensions**.
* **The score only sorts:** 0.59 means closer than 0.51, not "59 % right". Another model gives other values, so a minimum score to keep a passage is set by testing.
* **With more rows,** each comparison stays the same, because a row is never compared with another row. But more passages have nearly the same score as the right one, which can fall out of those kept.

### Where closeness comes from

This section opens the weights of the embedding model. Nobody writes what each of the 384 numbers means: the model has learned, once, at its maker, to give close lists to texts that go together.

<figure><img src="../../../.gitbook/assets/3.embeddings_ai-embeddings-learn_v1.png" alt=""><figcaption></figcaption></figure>

* **Without the training:** With weights drawn at random, the question has 0.94 with the bikes and 0.94 with the printer, so nothing can be found. After the training, 0.59 and 0.04. The layers and the calculation are the same; only the weights have changed.
* **The same loop, another exercise:** As in [How a model learns](../../model/how-a-model-learns.md), the model tries, the error is measured, every weight is corrected a little. Llama must find the next token; this model must find which text goes with another one. It did not start from random weights, but from [MiniLM](https://huggingface.co/nreimers/MiniLM-L6-H384-uncased), a small model that had already learned English.

The training of [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2):

1. **Pairs:** 1.17 billion pairs of texts found on the web, such as 726 million messages on Reddit, each with a reply, or 64 million questions, each with a passage that answers it. People had already put these texts together, so nobody had to write the pairs.
2. **The exercise:** 1,024 pairs are mixed, and the model must find the partner of each text. If the answer about Paris has a better score with the question on the flat tyre than with its own question, this is an error.
3. **The correction:** The weights are changed a little, so that the lists of the pair come closer (pull) and those of the wrong texts move away (push). Steps 2 and 3 are repeated 100,000 times. This is **contrastive learning**.

* **Other models, other pairs:** [E5](https://arxiv.org/abs/2212.03533) (Microsoft, 2022) used 270 million pairs from web pages, papers, Reddit and Wikipedia. For [Qwen3 Embedding](https://arxiv.org/abs/2506.05176) (Alibaba, 2025), a language model wrote 150 million pairs.
* **Close means "seen together":** This includes a question and its answer, and also two opposite opinions on one subject.
* **Fine-tuning on your own pairs** (a question, the passage that answers it) is possible, and rarely the first thing to do. Every list is then made again (see [Find the passages](./#find-the-passages)).
* **The pairs decide what the model knows:** Some models are trained for code, for law or for a hundred languages. Others are trained on pictures with their captions, so that a sentence can find a picture.
* **Question or passage:** Many recent models expect a few words in front of the text to say which one it is ([Google's format](https://ai.google.dev/gemini-api/docs/embeddings), for example).

### The store of lists

This section opens step 1c, then step 2c for the whole store. A **vector database** keeps the lists, and chooses with which rows the question is compared. It is an ordinary program, not an AI model. The comparison is always that of [Compare two lists](embeddings.md#compare-two-lists), one score for one row. What changes is how many times it is made.

<figure><img src="../../../.gitbook/assets/4.embeddings_ai-embeddings-store_v1.png" alt=""><figcaption></figcaption></figure>

* **A row:** The list is used to search. The text next to it is what enters the context, because a language model cannot read the list of another model. The file and the place in it serve to name the source and to find the passages around; the date, to update; the permissions, to filter.
* **Option 1, as many times as there are rows:** Exact, and the usual choice for thousands of rows. Our 0.59 was found this way. The 2,000 scores of one question take about 0.0001 second, all together.
* **Option 2, with a few rows only:** The usual choice for millions of rows. Before any question, each new row is linked once to the closest ones, the only time when rows are compared with each other. For a question, the search starts at a row chosen in advance, always the same one, and compares the question with it. It then compares the question with the rows linked to this one, goes to the best, and starts again. On the drawing, the row at 0.59 is linked to rows at 0.49, 0.53, 0.54 and 0.56: all are lower, so it stops. The program did not know 0.59 before it got there. A link is only a way to go from one row to another, and nothing is calculated on it when a question arrives: each score is calculated from the list of the question and the list of that row, and nothing is added along the path. The other rows get no score, so it can miss the best one. The most common method is [HNSW](https://arxiv.org/abs/1603.09320).
* **Which program holds the store:** There are three kinds, and each one uses one of the two options, or both. A file read by your own script compares with every row. So does the database that you already have, such as Postgres with [pgvector](https://github.com/pgvector/pgvector), unless you ask for links. A database made for lists, such as Qdrant, [changes by itself](https://qdrant.tech/documentation/search-tuning/before-tuning-a-qdrant-collection/) from every row to links, at about 6,600 rows like those of the example (10 MB of lists), which has only 2,000. The products are on **Vector databases**, the steps on **Build a RAG pipeline**.
* **When the embedding model changes**, every list must be made again. Two models have nothing in common, even with lists of the same size, or with the same maker: Google's two models [cannot be mixed](https://ai.google.dev/gemini-api/docs/embeddings).

### Where it fails

The score of two texts can be too high, and a wrong passage enters the context, or too low, and the right one is missed. It says what they talk about, not whether they say the same thing about it.

<figure><img src="../../../.gitbook/assets/5.embeddings_ai-embeddings-limits_v1.png" alt=""><figcaption></figcaption></figure>

* **Too high, opposites:** "Open to visitors" and "closed to visitors" have 0.89, more than two sentences that say nearly the same thing in other words, 0.48.
* **Too high, numbers, names and codes:** 15 euros and 50 euros have 0.99, because one number weighs little in a text. "E42" and "E24" are not words, so the model has not learned what they mean. Amounts and dates can have their own columns in the store, where code compares them exactly. For exact words, add a search by words (see [Find the passages](./#find-the-passages)).
* **Too low, another language:** The same question in French has 0.05, because this model was trained on English. With a [multilingual model](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2), the two have 0.99, so documents and questions can mix languages without a translation.
* **Too low, a deduction:** "Can I come with my dog?" has 0.14 with "Hygiene rules: only staff and visitors may enter the building." The passage answers, but only for a reader who deduces that a dog is neither. "Summer party: you can come with your family" is no help, and passes first with 0.25. The language model could make this deduction, but it never receives the passage. An agent can search again with other words: "who may enter the building?"
* **Many details, one list for each passage:** In a [test by Google DeepMind](https://arxiv.org/abs/2508.21038), each of 50,000 short texts says what a person likes, up to 50 things. Asked who likes one of them, the best model had 19 % of the right texts among its first 100. A search by words had more than 90 %.
* **A list is not a secret code:** With the model that made the lists, researchers have [rebuilt the exact text](https://arxiv.org/abs/2310.06816) in 92 % of cases, for texts of 32 tokens. [Without knowing the model](https://arxiv.org/abs/2505.12540), others found a part: names, dates, the subject of emails. Protect the store as you protect the documents.

### Resources

* The model of this page: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) (its training data and settings) | [Sentence Transformers](https://sbert.net/docs/quickstart.html), the library that runs it
* Papers: [Sentence-BERT](https://arxiv.org/abs/1908.10084) (2019, one list per sentence) | [HNSW](https://arxiv.org/abs/1603.09320) (2016) | [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816) (2023) | [On the Theoretical Limitations of Embedding-Based Retrieval](https://arxiv.org/abs/2508.21038) (2025)
