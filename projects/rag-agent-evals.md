---
layout: default
title: "RAG agent with evals"
---

[← Back](/)

# A RAG agent, and how I measured it

[Code on GitHub](https://github.com/byeretzian/rag-agent-evals)

Building a retrieval-augmented agent is easy. Knowing whether it's any good is the hard part. This project is a small agent that answers questions about the [MusicBrainz documentation](https://musicbrainz.org/doc/MusicBrainz_Documentation), wrapped in an evaluation harness that scores every part of it.

## The agent

The agent is a LangGraph state machine:

1. **Retrieve** the 5 closest chunks from a Chroma index of 52 doc pages. Each page is split at its section headings, so a citation can point to a specific section instead of just a page.
2. **Grade** the results with a small model that keeps only the passages that are actually relevant. Near-misses never reach the answer step.
3. **Answer** from those passages only, citing each one as `[n]`. Citations are mapped back to URLs in code, so the model can't make up a link.
4. **Rewrite** the query once if nothing relevant came back. If the second search also finds nothing, **fall back**: say the docs don't cover it and list the closest pages.

Models are set through environment variables (`provider:model`), so the same graph runs on Claude, OpenAI or a local Ollama model.

## The evals

- **30 hand-written questions**, each checked against the page text and tagged with the page(s) that answer it, plus **4 questions the agent should decline**. Two of those are deliberately close to the domain: a Grammy question, and a question about Picard, which is a MusicBrainz product these docs don't cover.
- **Retrieval metrics:** hit rate, and mean reciprocal rank (how high the right page ranks).
- **Answer metrics:** routing accuracy (answered vs. declined correctly), citation precision, and **faithfulness**. For faithfulness, an LLM judge splits each answer into individual claims and checks each one against the passages the agent was given.
- Every configuration is logged to MLflow, so chunk size, retrieval depth and model choices can be compared side by side.

## Results

| Config | Hit rate | MRR |
|---|---|---|
| 400-char chunks | 1.000 | **0.983** |
| 800-char chunks | 1.000 | 0.936 |
| 1,500-char chunks, top 3 | 0.967 | 0.917 |

In a full run with a small local model (Llama 3.2 3B) answering and Claude Haiku judging, all 34 questions were routed correctly. Faithfulness was 0.92 and citation precision 0.98.

## What I learned

- **Smaller chunks retrieved better.** A chunk focused on one fact embeds more distinctly than a long one.
- **Faithfulness is not correctness.** Asked for a release group's primary types, the model said "two" when the page lists five. Every claim it did make was supported, so a faithfulness metric barely penalizes an incomplete answer. The next metric I'd add checks completeness against reference answers.
- **The judge makes mistakes too.** In one case it marked the answer's own reference to a passage as an unsupported claim. You have to read the per-question results, not just the averages.
- **An eval that everything passes isn't measuring much.** Retrieval is near ceiling on this question set, so the next step is harder questions: paraphrased, spanning several pages, or answered from tables.

Stack: Python, LangGraph, LangChain, Chroma, MLflow, Claude, Ollama, pytest, GitHub Actions.
