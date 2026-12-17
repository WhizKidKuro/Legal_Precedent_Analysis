
# Treatment-Aware and Temporally Informed Precedent Retrieval for Indian Case Law

## Overview

Legal precedent retrieval plays an important role in legal research, particularly in India, where courts follow the doctrine of precedent. However, conventional retrieval systems primarily rely on textual similarity and citation information, often overlooking how subsequent judicial decisions have treated earlier judgments.

This project investigates how textual relevance, semantic similarity, citation relationships, and the temporal evolution of legal precedents can contribute to more reliable legal information retrieval.

**Research Question:** Can incorporating precedent-treatment information and legal history improve the retrieval of relevant Indian legal judgments beyond conventional text-based and citation-aware approaches?

## Objectives

- Develop and evaluate text-based legal retrieval baselines.
- Explore semantic and citation-based signals for improving precedent retrieval.
- Investigate judicial treatment, including followed, distinguished, and overruled decisions.
- Explore how temporal and legal-history information can improve retrieval reliability.
- Evaluate retrieval performance using standard information retrieval metrics.

## Methodology

The research compares multiple retrieval approaches using the **IL-PCSR (Indian Legal Prior Case and Statute Retrieval)** benchmark.

### 1. Text-Based Retrieval

- **BM25:** Lexical retrieval based on keyword relevance.
- **Dense Retrieval (MiniLM):** Semantic retrieval using text embeddings.
- **Hybrid Retrieval:** Combines BM25 and dense retrieval using Reciprocal Rank Fusion (RRF).

### 2. Citation-Aware Retrieval

- **Popularity Prior:** Uses citation frequency as a ranking signal.
- **CiteKNN:** Exploits citation relationships among similar cases.
- **Doc+Anchor BM25:** Combines document text with contextual information from citing cases.
- **Rank Fusion:** Combines complementary retrieval rankings.

### 3. Proposed Treatment-Aware Extension

The proposed extension investigates incorporating judicial treatment labels and verified legal history into retrieval ranking. It aims to distinguish precedents that have been followed, distinguished, or overruled, while accounting for the specific legal propositions affected.

## Experimental Results

The implemented retrieval baselines were evaluated on **300 test queries**.

| Retrieval Method | nDCG@10 |
|---|---:|
| BM25 | 0.236 |
| Dense (MiniLM) | 0.179 |
| Hybrid (RRF) | 0.274 |
| BM25 + Popularity Prior | 0.241 |
| CiteKNN (K=5) | 0.355 |
| Doc+Anchor BM25 | 0.361 |
| Combined RRF | 0.361 |

### Key Findings

- Hybrid retrieval improved nDCG@10 by approximately 16% over BM25.
- Citation-aware methods achieved stronger ranking performance than text-only baselines.
- The combined retrieval approach achieved an nDCG@10 of approximately 0.361.
- Citation popularity alone provided only marginal improvement, indicating that richer citation relationships contribute more than simple citation frequency.

## Evaluation Metrics

| Metric | Purpose |
|---|---|
| nDCG@10 | Measures ranking quality and relevance at top positions. |
| MRR | Measures how early the first relevant result appears. |
| Recall@K | Measures the proportion of relevant precedents retrieved in the top K results. |
| MAP | Evaluates ranking quality across relevant documents. |

## Dataset

**IL-PCSR: Indian Legal Prior Case and Statute Retrieval Benchmark**

The benchmark provides queries, candidate precedents, and citation-based relevance information for evaluating legal retrieval systems.

The experiments use separate training, development, and test splits to reduce data leakage. Dataset access and licensing conditions should be respected.

## Future Scope

- Implement treatment-aware precedent classification.
- Incorporate verified subsequent legal history.
- Develop proposition-level treatment analysis.
- Evaluate legal-status awareness alongside conventional retrieval relevance.
- Explore explainable ranking and retrieval of legally reliable precedents.

## Limitations

The current experimental results establish text-based and citation-aware retrieval baselines. Treatment labels and verified legal-history signals have not yet been incorporated into the evaluated retrieval system. Further experiments, larger evaluation sets, and statistical significance testing are needed.

## Research Focus

`Legal NLP` · `Information Retrieval` · `Semantic Search` · `Citation Networks` · `Knowledge Graphs` · `Temporal Analysis` · `Indian Case Law`

---

**Academic Minor Project**  
Indira Gandhi Delhi Technical University for Women (IGDTUW)
