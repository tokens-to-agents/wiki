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

# RAG

This page opens the **RAG** box of the [Agents](../) map: how an agent answers from your own documents. It follows the agent of [Context & prompt](../context-and-prompt.md) on the same day. You go to the meeting by bike, and you ask "Where can I leave my bike during the meeting?". The documents are invented; every score comes from real models, small and open.

{% hint style="info" %}
**RAG: the agent searches your documents and pastes the passages found into the context.** The model reads them as it reads any text, and its weights do not change. RAG means retrieval-augmented generation: find, add to the context, then write. Strictly, any search counts, even for a word. In everyday use, RAG means a search by meaning, in documents prepared in advance. This page uses it that way.
{% endhint %}

### Why RAG

A model knows nothing of your company's documents. They can all be pasted when they fit easily in the [context window](../../inference/text-generation/#the-context-window). When they do not, the agent has to find the right passage first.

<figure><img src="../../../.gitbook/assets/0.rag_ai-rag-why_v1.png" alt=""><figcaption></figcaption></figure>

* **Paste everything:** No search can miss the answer. But all the text is read again at each request, and a long text is [used less reliably](../context-and-prompt.md#as-the-context-grows), even when it fits. It suits a few dozen pages; for hundreds, test both.
* **Option 1, open a file by its name:** The model writes `read_file` with a path. It works with few files, clear names, or an index that says what each one holds.
* **Option 2, search for a word:** `grep` shows every line that contains the word, like Ctrl+F in all the files at once. It needs no preparation. Here, "bike" finds the refund of a bike rental, because the right passage says "cyclists" and "rack". Strictly, this is already RAG.
* **Option 3, search by meaning,** what people call RAG: A small AI model, the embedding model, turns the question and each passage into numbers, and the closest win (see [Embeddings](embeddings.md)). The right passage comes first, without one important word in common.
* **With option 2, an agent can try again:** After "bike", the model thinks of "cyclist" and finds the passage with a second `grep`. The program is old; a model that reads the result and tries again is new. Claude Code searches [with `grep` and `find`](https://code.claude.com/docs/en/tools-reference), and Cursor [removed its search by meaning](https://forum.cursor.com/t/what-do-you-think-about-cursor-removing-the-codebase-indexing-settings/165899/5) in July 2026.
* **Is option 2 as good as option 3?** For an agent, often. A [study by CERN and MIT](https://arxiv.org/abs/2612.21129) (December 2026) compared five ways to search the same documents, 0.3 GB at most, and none was steadily better. `grep` was ahead by about 10 points for facts found in code. In [another test](https://arxiv.org/abs/2607.26497) (July 2026), an agent with files and `grep` fell from a score of 77 out of 100 to 31 when the documents went from 1,144 to 511,959.
* **Speed is not the difference:** Both searches take a few thousandths of a second here. The time goes to the runs of the language model, one more for each new try.

### The map

RAG has two moments. The documents are prepared before any question; then each question searches them. The two meet at the store.

<figure><img src="../../../.gitbook/assets/1.rag_ai-rag-map_v1.png" alt=""><figcaption></figcaption></figure>

1. **The indexing**, once, then again for each document that changes. If a table has lost its header, or a PDF in two columns comes out mixed, the documents are cleaned first.
   * **1a, cut:** An ordinary program cuts the documents into **passages**, also called chunks, and copies the title on each one. As an option, a language model adds a line of context.
   * **1b, turn into a list:** An **embedding model**, a small AI model, reads one passage and gives one list of numbers, its **embedding**.
   * **1c, store:** Each list is kept with its text and the name of its file, in a **vector database**: one row per passage. The row can also hold the date, the department and the permissions (who may read it).
2. **The search**, at each question:
   * **2a, start:** The harness starts it, by itself or because the model has asked for it with a tool call.
   * **2b, the question becomes a list,** with the same embedding model.
   * **2c, compare:** The store gives the passages whose lists are the closest, each with a score. If needed, a filter first leaves out the rows that you may not read, or those of another department or year.
   * **2d, sort again:** A **reranker**, another small AI model, sorts these passages with more care, and the first ones are kept. This step is optional.
3. **The answer:**
   * **3a, the context:** The harness adds the passages kept, each with the name of its file, usually without the score.
   * **3b, the model answers:** The model reads the question, the agenda and the passages. It can choose Montmartre because the agenda names it.

* **One store is enough for a filter.** The rows are not moved: those that do not pass are not compared. The code sets the rights, never the model. The department or the year comes from the folder or the title, at the indexing. The model can then ask for one in its call, or [write the filter from the question](https://aws.amazon.com/blogs/machine-learning/streamline-rag-applications-with-intelligent-metadata-filtering-using-amazon-bedrock).
* **The score is for the code of the harness.** It keeps the best passages; how many is a setting, called top-k. There is no random draw, unlike [Sampling](../../inference/text-generation/sampling.md). Three passages enter and not one, because the first is not always the right one: the language model reads them and decides.
* **When a passage stops too early,** the code cannot see it. Either the harness always adds the passages around it, or the model notices that something is missing, and asks for the whole file.
* **The source** of the answer is the name of the file and the sentence used, to find with Ctrl+F. The model copies them when the instructions ask for it, or the harness adds them by code, which is safer. Some APIs do it for you: Claude's [citations](https://platform.claude.com/docs/en/build-with-claude/citations) return the exact sentences used.

### Cut the documents

Each passage gets one list, so one score. The cut decides what can be found, and what the model will read.

<figure><img src="../../../.gitbook/assets/2.rag_ai-rag-cut_v1.png" alt=""><figcaption></figcaption></figure>

Each score compares one passage with the question, alone. The scores are not shares of a total.

* **Not cut:** One score for four subjects, 0.38. The bike counts for little, and a page on travel is almost as close, with 0.37. It suits a short page on one subject.
* **Blind, every 23 tokens:** The sentence is cut in two. The first half has the best score, 0.63, but not the answer. This cut is kept for texts without paragraphs, such as the transcript of a call. Each passage then starts with the last lines of the one before: this is the **overlap**.
* **By paragraph:** One subject for each passage, 0.56. But only the first passage has kept the name of the office.
* **By paragraph, with the title:** The usual choice. The titles of the page and of the section are copied at the start of each passage. When the question names Montmartre, they separate the two offices: 0.76 against 0.50.

In practice:

* **Who cuts:** A program, the **splitter**, without AI. It looks for the marks of the file: an empty line, `#` before a title, the title styles of Word. Without a title, it takes the name of the file, or a language model writes [a line of context](https://www.anthropic.com/engineering/contextual-retrieval).
* **The length:** You set it, often 200 to 500 tokens. 200 tokens are about 150 words. A longer paragraph becomes two or three passages, cut at the end of a sentence.
* **The limit of the embedding model** is another number, here [256 tokens](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2). With passages of 500 tokens, this model would read only the first half of each one, without a warning.
* **A larger limit** avoids this loss, but longer passages are not always better, because one list mixes several subjects again. In a [study of 2025](https://arxiv.org/abs/2505.21700), 64 to 128 tokens were best for short facts, and 512 to 1,024 for questions that need more context.
* **How many documents:** 1,000 files of 1,000 pages make 2 million passages and 3 GB of lists, which a computer can hold. The quality falls first. In a [test of July 2026](https://arxiv.org/abs/2607.26497), on hard questions full of traps, the simplest RAG (one search by meaning, five passages) went from 58 to 30 out of 100 between 1,144 and 511,959 documents. An agent that searched several times by words, in a store, went from 90 to 69 on part of the same questions. A filter before the search also reduces the number: one department, one year.

When the document is not a text:

* **A table, and a question about one row:** RAG works. Each row becomes a passage, with the headers copied on it, and the answer is in one of the passages kept. For "How many bike places are there in Lyon?", the row alone, "Lyon | 40 | level -1", has 0.45; "Office: Lyon. Bike places: 40. Where: level -1." has 0.77.
* **The same table, and a question about all its rows:** RAG does not work. For "How many bike places in all our 200 offices?", the search still keeps only the closest passages, 3 here, and the model adds up 3 rows instead of 200, without a warning. Keeping the 200 would be pasting the whole table, and a language model adds up long columns badly. The table stays in a database, and the model gets a tool that [writes a query](https://arxiv.org/abs/2506.10380); code does the sum.
* **A picture, a diagram, a scanned page:** Either a model that reads pictures writes what it sees, at the indexing, and this text is searched like the others. Or the embedding model has learned from texts and pictures, such as [Google's](https://ai.google.dev/gemini-api/docs/embeddings), and the question finds the picture itself (see [Multimodal models](../../inference/multimodal-models.md)).

### Find the passages

The map does one search, by meaning. Many systems add a second one, by words, in the same store. This is **hybrid search**, and it is still RAG. It is not needed to start; it helps when the documents hold codes, names or references.

<figure><img src="../../../.gitbook/assets/3.rag_ai-rag-find_v1.png" alt=""><figcaption></figcaption></figure>

**The score** compares two lists of 384 numbers: the numbers at the same place are multiplied, and the results are added (see [Compare two lists](embeddings.md#compare-two-lists)).

1. **By meaning:** The three closest passages. Three is a number fixed in advance and found by testing, often 20 to 150 in real life. Another way is to stop at [the largest gap between two scores](https://arxiv.org/abs/2506.08479), so that each question gets the number it needs. The right one is first for the bike, but this search hesitates between two codes such as E42 and E24.
2. **By words:** The three passages that share the most words with the question. It is sure for "E42", and wrong for the bike. The usual formula, **BM25**, gives more weight to rare words.
3. **Put together:** Every passage found by one search or the other, each one once: five candidates. A score of 0.36 and a count of 2 words measure two different things, so they cannot be sorted together. Both scores stop here. A passage has no score from a search that did not return it.
4. **Sorted again:** The **reranker** reads the question and the text of one candidate, and gives a new score. It reads only the five candidates, not the 2,000 passages: five readings. The first three go to the context. Each reranker has its own scale: this one goes from about −11 (the passage does not answer the question at all) to about +9 (it answers it clearly), others from 0 to 1. A negative score is normal, and only the order counts.

* **Why the reranker sorts better:** It reads the two texts together, and compares every word of one with every word of the other. A list sums up a passage read alone, before the question was known.
* **Why not give it all the passages:** 2,000 readings for each question took 23 seconds, and nothing can be prepared, because each reading needs the question. The lists alone take 0.008 second. Together: 0.07 second.
* **What each step brings:** In a [test by Anthropic](https://www.anthropic.com/engineering/contextual-retrieval) (2024), 57 searches out of 1,000 missed the right passage by meaning only. With a line of context for each passage, 37; with the words too, 29; with a reranker, 19. This judges the search, not the answer. The [published part](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) is small: 737 passages of code and 248 questions.
* **Training the embedding model on your documents** is rarely needed: its maker has trained it. Test first, with 20 to 50 real questions, each with the passage that answers it. Change one thing at a time, and count again: the cut, a search by words added, the number of passages kept, a reranker added, another embedding model. Only if the results stay bad, the embedding model can be fine-tuned on such pairs (see **Build a RAG pipeline**).

### Who starts the search

The store and the search are the same in both cases. What changes is who decides, and with which words.

<figure><img src="../../../.gitbook/assets/4.rag_ai-rag-who_v1.png" alt=""><figcaption></figcaption></figure>

* **The harness:** It searches at every message, with your words, before the first run. One run of the model is enough. It is a workflow, not an agent (see [What counts as an agent](../harness.md#what-counts-as-an-agent)).
* **The model:** The search is a tool (see [Tool use](../tool-use/)). The model has read the agenda, so it writes "bike parking at the Montmartre office", and the score rises from 0.59 to 0.76. It can search again, or use `grep` or `read_file` instead. This is **agentic RAG**. It costs at least one more run, and the model can also forget to search.
* **A question in two parts** shows the difference: one search mixes the two subjects, while the model writes one call for each. This is why the second way is preferred when the model uses tools well.
* **Searching again changes much:** In the CERN and MIT study, experts checked the facts that a good answer must hold. Two models limited to one search gave 28 and 33 of these facts out of 100, against 78 and 86 without a limit. Between two searches, an agent can choose other words, or open the whole file when a passage is too short.
* **The first way** keeps its place for short questions, small models that use tools badly, or a cost that must be known in advance.
* **A project in Claude** starts without RAG. When its files come near the limit of the window, Claude [gets a search tool](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects).

### Where it breaks

RAG reduces invented answers; it does not remove them. Each step can fail, and the answer can look right all the same. Two of the seven failures are security problems.

<figure><img src="../../../.gitbook/assets/5.rag_ai-rag-breaks_v1.png" alt=""><figcaption></figcaption></figure>

* **A document gives orders** (security): In [PoisonedRAG](https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag) (2025), five texts added to a base of millions were enough to choose the answer to a question nine times out of ten. If other people can write in the documents, do not give this agent a tool that sends emails or messages (see [Agent security](../agent-security.md)).
* **The answer is cut in two:** Cut by paragraph, with the title. If a paragraph is too long, repeat a sentence (the overlap), add the passages around, or let the model open the whole file.
* **The store is out of date:** Index a file again as soon as it changes, and delete its old rows.
* **The right passage is not found:** Asked in French, a model trained on English brings the trains first, with 0.08. With a multilingual model, Montmartre comes first, with 0.58. Files in several languages can stay together, without a translation.
* **A passage that you must not see** (security): The rights of each file are copied into its rows, and the code removes the forbidden rows before the search. Some search services [do this for you](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview). One store per group is simpler when the groups are few.
* **The model picks the wrong passage:** Montmartre and Lyon were both found, and the model used Lyon.
* **Nothing answers, the model invents:** The instructions ask it to say so. Asking for the exact sentence of the source adds a check: code can verify that the sentence is in the file.

When an answer seems wrong, a person makes two checks (see **Build a RAG pipeline**):

1. **Is it really wrong?** Open the file named in the source, and look for the sentence with Ctrl+F. Any reader can do it.
2. **What had the model received?** Read the passages found: the app shows them, or its log keeps them. If the right one is not there, the search is wrong: look at the cut, the store or the embedding model. If it is there, the reading is wrong: fewer passages, clearer instructions or a better language model.

### Other ways to give knowledge

RAG is one way among others, and they combine.

| Way                                  | What it does                                                                                                           | Suits                                          | Weak point                                                        |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| **Paste everything**                 | All the documents are in the context                                                                                   | A few dozen pages                              | Read at each request; details are missed                          |
| **CAG** (cache-augmented generation) | The same, but the [KV cache](../../inference/text-generation/kv-cache.md) of the documents is computed once and reused | The same documents for many questions          | They must still fit in the window; a change means computing again |
| **Files and words**                  | The agent opens files and uses `grep`, several times                                                                   | Code, exact words                              | More runs of the model                                            |
| **RAG**                              | Passages prepared in advance, searched by meaning and by words                                                         | Many documents, words that cannot be guessed   | A preparation to keep up to date                                  |
| **Knowledge graph** (GraphRAG)       | The documents become a network of linked things: this ticket concerns this server                                      | Questions that follow several links            | Costly to build                                                   |
| **A database or a service**          | The model calls a tool that asks for the exact value (see [MCP](../tool-use/mcp.md))                                   | Stocks, prices, orders, the state of a machine | One tool for each source                                          |
| **Fine-tuning**                      | The weights change, or a [LoRA](../../model/lora.md) is added to them                                                  | A style, a format, a kind of task              | Facts are learned badly, and no source can be named               |

* **CAG (cache-augmented generation)** is not a new kind of search: it removes the search. The [paper that named it](https://arxiv.org/abs/2412.15605) (December 2024) proposes it for a limited set of documents. A provider's [prompt caching](../../inference/serving-at-scale.md#the-shared-cache) gives the same gain.
* **How much to paste:** Anthropic's advice in 2024 was to paste everything [under about 200,000 tokens](https://www.anthropic.com/engineering/contextual-retrieval), or 500 pages. This is a maximum to test, not a guarantee.
* **Facts:** A [Microsoft study](https://arxiv.org/abs/2312.05934) of three small models (2024) found RAG better than fine-tuning in nearly all its tests.

### Resources

* The name: [Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) (May 2020)
* Finding better: [Anthropic, Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (September 2024) | [Sentence Transformers, Retrieve & Re-Rank](https://www.sbert.net/examples/applications/retrieve_rerank/README.html)
* Words or meaning, for agents: [Is Grep All You Need?](https://arxiv.org/abs/2605.15184) (May 2026, on past conversations: `grep` ahead) | [BM25 Wins at Scale](https://arxiv.org/abs/2607.26497) (July 2026, from 1,144 to 511,959 documents) | [Evaluating AI Assistants for Scientific Computing with Archi](https://arxiv.org/abs/2612.21129) (December 2026, CERN and MIT)
* The models of this page: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) (the lists) | [ms-marco-MiniLM-L6-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2) (the reranker) | [paraphrase-multilingual-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) (the test in French, in a compressed version)
