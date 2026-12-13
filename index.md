---
layout: default
title: "Rafid - MTS @ Cohere"
description: "Member of Technical Staff @ Cohere. I build search and retrieval systems that ground AI agents and RAG in enterprise data."
---

# Career Highlights

## Current Role: Member of Technical Staff @ Cohere

I work on **[Compass](https://cohere.com/compass)**, Cohere's enterprise search and retrieval platform, which grounds [North](https://cohere.com/north) and customer agents in their own data. My focus has shifted from classic RAG pipelines to **agentic search**: giving agents the tools to find, read and reason over enterprise documents, and measuring whether those tools actually help.

- **Agentic search over MCP.** Built the core of the Compass MCP server: semantic, lexical and cross-index search, reranking, index discovery that ranks indexes against the agent's question with Rerank, and SQL and sandboxed Python over tabular files.
- **Context compression for agents.** Shipped relevant-span excerpts end to end (search API, SDK, MCP tools and UI), so agents read only the passages a reranker scores as relevant to the query instead of whole chunks. Designed and ran the agentic evals that decide whether a change like this ships: repeated paired runs across datasets, token and latency metrics, and a non-inferiority rule on answer correctness. Excerpts cut search-result tokens by up to **29%**, and the evals set the threshold and default for turning them on.
- **Scalable vision parsing.** Redesigned Compass's document parser for GPU-bound VLM workloads (page-level scheduling with backpressure on the VLM, async I/O, flat workers instead of a forking process pool), rolled out the next-generation parsing model across environments, and cut memory use in image-to-markdown parsing by **50%**.
- **Evaluation infrastructure.** Built the **end-to-end IR evaluation framework** (checkpointing, retries, LLM-as-a-judge) and Compass's agentic eval task in Cohere's eval harness, with token metrics and paired run comparisons. Ran agent A/B tests on external benchmarks.
- **Beyond documents.** Built a website crawler that indexes sites into Compass, and a service that keeps Cohere's GitHub repositories continuously indexed (tree-sitter entity extraction, LLM-written summaries, incremental git sync) so agents can search code semantically.
- **Developer tooling.** Led **Compass SDK v2** (async clients, retries, resumable directory and GCS uploads) and Compass's command-line tool for developers and operators.
- **Data lifecycle.** Added bulk document deletion and fixed document-retention guarantees for North.
- Open source: added **Cohere support to Pydantic-AI**.

## Key Amazon/AWS Achievements

- **Founding engineer** on **Amazon Managed Apache Airflow (MWAA)**, leading design and launch at re:Invent 2020; scaled to **15+ global regions**
- Led modernization of the **Distributed Job Scheduler** backend using Elasticsearch, powering **large-scale scheduling across Amazon**
- Built platform services for **Amazon Mobile Shopping App** serving **millions of retail customers**
- Championed open source with **amazon-mwaa-docker-images** repository serving **thousands of MWAA environments**

## Systems & Low-Level Programming Background

- **C++ expertise**: Lead developer on **Alusus Programming Language** compiler using **LLVM**, imaging modules with **AutoCAD DWG/DXF** reverse engineering
- **High-performance systems**: Financial workflow orchestration platforms, real-time alerting systems with **Elasticsearch**
- **Infrastructure at scale**: **Google App Engine** migrations, **NetworkedBlogs** optimization for hundreds of thousands of users

# Selected Projects

- **[Compass @ Cohere](https://cohere.com/compass)** - Enterprise search and retrieval platform
- **[microtorch](https://github.com/rafidka/microtorch)** - Lightweight deep learning framework
- **[neuroscout](https://github.com/rafidka/neuroscout)** - LLM-powered NeurIPS paper analysis tool
- **[image-search](https://github.com/rafidka/image-search-with-human-language)** - Natural language image search using CLIP
- **[pat-cli](https://github.com/rafidka/pat-cli)** - ML-powered log clustering tool
- **[amazon-mwaa-docker-images](https://github.com/aws/amazon-mwaa-docker-images)** - Docker infrastructure for Apache Airflow
- **[Alusus Programming Language](https://github.com/Alusus/Alusus)** - LLVM-based programming language compiler
- **[Alkitab](https://github.com/rafidka/alkitab)** - Modern Quranic text processing toolkit

# Skills & Technologies

**Machine Learning**: PyTorch, CLIP, BERT, LLM evaluation, agentic evals, LLM-as-a-judge, synthetic data generation, information retrieval, vision-language models, multi-modal models, autograd systems

**Search & Agents**: Embeddings, rerankers, hybrid (semantic and lexical) search, OpenSearch, Elasticsearch, Model Context Protocol (MCP), vLLM

**Cloud & Infrastructure**: GCP, Kubernetes, Helm, ArgoCD, GitHub Actions, AWS (ECS, Lambda, Step Functions, DynamoDB, RDS, CloudWatch), Docker, PostgreSQL

**Programming Languages**: Python, Rust, C++, JavaScript/TypeScript

# Publications

## Academic Publications

- [Alexa Visual Item Selection (AVIS) Dataset](https://www.amazon.science/publications/visual-item-selection-with-voice-assistants) (Amazon Computer Vision Conference 2023)
- [Visual Item Selection with Voice Assistants](https://www.amazon.science/publications/visual-item-selection-with-voice-assistants) (ACM Web Conference 2023)
- [Advanced Composition in Virtual Camera Control](https://link.springer.com/chapter/10.1007/978-3-642-22571-0_2) (International Symposium on Smart Graphics 2011)
- [Advanced Composition in Virtual Camera Control](https://books.google.ca/books/about/Advanced_Composition_in_Virtual_Camera_C.html?id=Aa5atwAACAAJ&redir_esc=y) (MPhil Thesis, Newcastle University, 2011)

## Technical Articles

- [Installing Jupyter on a Cloud Machine](https://medium.com/@rafidka/installing-jupyter-on-a-cloud-machine-1671e75d2e01) (Dec 2019)
- [Useful Shell Tools/Tips for Increasing Productivity](https://medium.com/@rafidka/useful-shell-tools-for-increasing-productivity-16d96d53b466) (Dec 2019)
- [Full Text Search – Part 3: Building Inverted Index](https://rafidka.wordpress.com/2016/06/05/full-text-search-part-3-building-inverted-index/) (June 2016)
- [Full Text Search – Part 2: Token Processing](https://rafidka.wordpress.com/2016/05/15/full-text-search-part-2-token-processing/) (May 2016)
- [Full Text Search – Part 1: Tokenization](https://rafidka.wordpress.com/2016/05/14/full-text-search-part-1-tokenization/) (May 2016)
- [Easy Caching with C# and PostSharp](https://www.codeproject.com/Articles/696774/Easy-Caching-with-Csharp-and-PostSharp) (Dec 2013)
- [Creating Strongly Typed Custom Collections in C#](https://www.c-sharpcorner.com/article/creating-strongly-typed-custom-collections-in-C-Sharp/) (Sep 2002)
- [Why is Psychology not Taught in Schools?](https://medium.com/@rafidka/why-is-psychology-not-taught-in-schools-d219d2f681f1) (Nov 2019)
- [Focus: Reduction of Distractions](https://rafidka.wordpress.com/2018/01/29/focus-reduction-of-distractions/) (Jan 2018)

# Reading List

## 2026

- **An Illustrated Guide to AI Agents: Concepts and Code for Building Agents with LLMs, Tools, and Memory** by Maarten Grootendorst and Jay Alammar
- **Hands-On Large Language Models: Language Understanding and Generation** by Jay Alammar and Maarten Grootendorst
- **Build a Large Language Model (From Scratch)** by Sebastian Raschka

## 2025

- **Good Energy: The Surprising Connection Between Metabolism and Limitless Health** by Casey Means and Calley Means
- **The Whole-Brain Child: Revolutionary Strategies to Nurture Your Child's Developing Mind** by Daniel J. Siegel and Tina Payne Bryson
- **The Expectant Father: The Ultimate Guide for Dads-to-Be** by Armin A. Brott
- **The Anxious Generation: How the Great Rewiring of Childhood Caused an Epidemic of Mental Illness** by Jonathan Haidt
- **The Coddling of the American Mind: How Good Intentions and Bad Ideas Are Setting up a Generation for Failure** by Jonathan Haidt and Greg Lukianoff

## All-Time Keepers

### Programming Books

- **A Tour of C++** by Bjarne Stroustrup
- **Python Essential Reference** by David Beazley

### Computer Systems

- **Designing Data-Intensive Applications** by Martin Kleppmann
- **Operating Systems: Three Easy Pieces** by Remzi Arpaci-Dusseau and Andrea Arpaci-Dusseau

### Biographies

- **The Prince of Mathematics: Carl Friedrich Gauss** by M.B.W. Tent
- **The Strangest Man: The Hidden Life of Paul Dirac, Quantum Genius** by Graham Farmelo

### Psychology

- **Without Conscience** by Robert Hare

### Miscellaneous

- **David and Goliath** by Malcolm Gladwell
- **Flow: The Psychology of Optimal Experience** by Mihaly Csikszentmihalyi
- **Why We Sleep** by Matthew Walker

# Contact

<div id="email-contact"></div>

<script>
document.addEventListener('DOMContentLoaded', function() {
    const emailDiv = document.getElementById('email-contact');
    const email = 'me@rafid.ai';
    emailDiv.innerHTML = `Feel free to reach out: <a href="mailto:${email}">${email}</a>`;
});
</script>
