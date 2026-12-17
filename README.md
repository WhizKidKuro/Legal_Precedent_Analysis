

# Treatment-Aware and Temporally Informed Precedent Retrieval for Indian Case Law

A research project exploring how citation relationships, temporal constraints, and precedent-treatment information can improve legal case retrieval in the Indian judicial context.

## Overview

Legal precedent retrieval involves identifying earlier judgments relevant to a given legal case. However, textual similarity and citation relationships alone do not establish whether a precedent remains legally reliable. A later judgment may follow, distinguish, or overrule an earlier decision, sometimes only with respect to a particular legal proposition.

This project investigates whether incorporating precedent-treatment information and legal history can improve retrieval beyond conventional text-based and citation-aware approaches.

Using the **Indian Legal Prior Case and Statute Retrieval (IL-PCSR)** benchmark, we evaluate text-based retrieval, citation-aware ranking, temporal controls, and a treatment-aware re-ranking system.

## Research Objectives

- Establish reproducible text-based and citation-aware retrieval baselines.
- Investigate the contribution of citation information to legal precedent retrieval.
- Examine how temporal constraints affect citation-based retrieval performance.
- Incorporate precedent-treatment information into ranking.
- Evaluate retrieval quality alongside the legal status of retrieved precedents.

## Methodology

The experimental framework consists of three main stages.

### 1. Text-Based Retrieval

We establish text-only retrieval baselines using:

- **BM25:** Lexical retrieval using individual words and word n-grams.
- **Dense Retrieval:** Semantic retrieval using MiniLM, BGE-small, and InLegalBERT embeddings.
- **Hybrid Retrieval:** Reciprocal Rank Fusion (RRF) to combine lexical and dense rankings.

BM25 using word 5-grams achieves the strongest text-only performance.

### 2. Citation-Aware Retrieval and Temporal Controls

Citation information is incorporated through multiple approaches:

- **Popularity Prior:** Uses citation frequency to adjust retrieval scores.
- **CiteKNN:** Uses similar training cases and their citation relationships to rank precedents.
- **Doc+Anchor BM25:** Indexes precedents alongside text from training judgments that cite them.
- **Reciprocal Rank Fusion:** Combines text-based and citation-aware rankings.

We also investigate two temporal controls:

- **Date Filtering:** Moves precedents decided after the query judgment to the bottom of the ranking.
- **Time-Respecting Citation Signals:** Restricts citation information to training judgments decided before the query date.

These controls help assess how much retrieval performance depends on information that would not have been available at the time of the query.

### 3. Treatment-Aware Retrieval

The treatment-aware component incorporates information about how later judgments treat earlier precedents.

A treatment-data collection and labelling pipeline was developed using later judgments retrieved from Indian Kanoon. Relevant passages were examined to identify negative treatment, including:

- Overruled
- Distinguished
- Doubted

The treatment-aware system uses the identified treatment events and their dates to adjust the ranking of retrieved precedents.

Treatment events are considered only when they occurred before the query judgment. The system particularly focuses on demoting precedents that had already been overruled at the time of the query.

The study also introduces **Overruled-Result Rate (ORR@k)** to measure the proportion of top-ranked results that had been overruled before the query date.

## Experimental Results

The evaluation uses 626 eligible test queries from the IL-PCSR benchmark.

### Retrieval Performance

| Retrieval System | nDCG@10 |
|---|---:|
| BM25 (Words) | 0.197 |
| BM25 (5-grams) | 0.506 |
| Dense Retrieval (MiniLM) | 0.167 |
| Hybrid (5-grams + MiniLM) | 0.320 |
| BM25 + Popularity Prior | 0.505 |
| Doc+Anchor BM25 | 0.564 |
| Best Time-Respecting System | 0.537 |

### Treatment-Aware Evaluation

| System | nDCG@10 | ORR@10 |
|---|---:|---:|
| System 2 (Time-Respecting) | 0.537 | 0.011 |
| Treatment-Aware System | 0.533 | 0.000 |

The treatment-aware system reduced ORR@10 from **0.011 to 0.000**, removing overruled precedents from the top-ten results in the evaluated test set.

This reduction came with a small decrease in nDCG@10 of **0.004**.

### Key Findings

- BM25 using word 5-grams outperformed the evaluated dense and hybrid text-retrieval approaches.
- Citation-aware retrieval improved ranking performance beyond the text-only baseline.
- The popularity prior alone did not provide a meaningful improvement.
- Temporal controls revealed that some citation-based gains depended on information unavailable at query time.
- Treatment-aware re-ranking reduced the occurrence of previously overruled precedents in the top-ten results, with a small relevance trade-off.

## Evaluation Metrics

The project uses the following metrics:

- **nDCG@10:** Measures the quality of the top-ranked retrieval results.
- **Mean Reciprocal Rank (MRR):** Evaluates the rank of the first relevant result.
- **Mean Average Precision (MAP):** Measures ranking quality across relevant results.
- **Recall@K:** Measures how many relevant precedents are retrieved within the top K results.
- **Overruled-Result Rate (ORR@K):** Measures the proportion of top-K results that had been overruled before the query date.

Paired statistical tests and bootstrap confidence intervals are used to assess experimental differences.

## Dataset

The experiments use the **IL-PCSR (Indian Legal Prior Case and Statute Retrieval)** benchmark.

| Dataset Split | Queries |
|---|---:|
| Training | 5,017 |
| Development | 627 |
| Test | 627 |

The final evaluation reports results on 626 eligible test queries, as one test query had no cited precedent in the candidate pool.

The dataset is subject to its access and licensing conditions. It is not redistributed with this repository.

## Limitations

- Treatment labels cover a limited subset of retrieved precedents rather than the entire candidate pool.
- Treatment labels were collected through an external search and passage-level verification process and have not yet been independently validated by legal experts.
- Treatment is currently assigned at the precedent level, although an overruling may apply only to a specific legal proposition.
- The followed-treatment signal was not collected, and the distinguished-treatment data was limited.
- Missing or inconsistent judgment dates can affect temporal evaluation.
- The treatment-data collection process may miss relevant overruling events that were not surfaced by the search procedure.

## Future Work

Potential directions for further development include:

- Extending treatment annotations to a larger set of precedents.
- Incorporating positive treatment signals, including followed judgments.
- Developing proposition-level treatment detection.
- Improving temporal information extraction and handling missing dates.
- Obtaining expert legal validation of treatment labels.
- Evaluating the approach on broader legal retrieval benchmarks.

## Research Focus

`Legal NLP` · `Information Retrieval` · `Semantic Search` · `Citation Networks` · `Knowledge Graphs` · `Temporal Analysis` · `Indian Case Law`

---

**Academic Minor Project**  
Indira Gandhi Delhi Technical University for Women (IGDTUW)
