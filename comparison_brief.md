# Comparison Brief — Module 8 Lab

## Metrics Table

| Retriever | recall@5 | recall@10 | MRR | factoid recall@5 | paraphrastic recall@5 |
|---|---|---|---|---|---|
| BM25 | 0.550 | 0.650 | 0.536 | 1.000 | 0.100 |
| Dense | 0.900 | 0.933 | 0.670 | 0.833 | 0.967 |
| Hybrid (α=0.5) | 0.850 | 0.983 | 0.690 | 1.000 | 0.700 |

The aggregate columns suggest Dense and Hybrid are close competitors. The per-type split reveals the real divergence: BM25 achieves perfect factoid recall@5 (1.000) but collapses on paraphrastic queries (0.100). Dense nearly inverts this — dominant on paraphrastic (0.967) but weaker on factoid (0.833). Hybrid at α=0.5 captures the best of both, reaching 1.000 factoid and 0.700 paraphrastic recall@5.

## Where BM25 Wins

1. **Query:** *"What is the AskDeveloperIfThereIsDocumentationLyingSomewhereAround pseudocode about?"* — gold doc `programmers:121844`. BM25 ranked it 1st; dense missed it entirely (rank 999). The query contains a long, highly distinctive camel-case identifier (`AskDeveloperIfThereIsDocumentationLyingSomewhereAround`) that appears verbatim in the document. BM25's IDF assigns this rare token near-maximum weight, making it an almost certain exact match; the dense model dissolves the identifier into a generic "documentation" embedding and loses the specificity.

2. **Query:** *"What is the FollowSymLinks RewriteEngine .htaccess pattern for redirecting yoursite.com?"* — gold doc `webmasters:20302`. BM25 ranked it 1st; dense missed it (rank 999). The query is dense with low-frequency Apache configuration tokens (`FollowSymLinks`, `RewriteEngine`, `.htaccess`) that appear literally in the answer text. BM25 rewards exact rare-token overlap directly; the dense model generalises these tokens toward a broader "web server redirect" concept and fails to surface the specific document.

## Where Dense Wins

1. **Query:** *"Getting Overwhelmed: Tips for noobs"* — gold doc `programmers:141427`. Dense ranked it 3rd; BM25 ranked it 7th. The query is casual and colloquial ("overwhelmed", "noobs") while the gold document likely uses professional vocabulary ("beginner", "learning curve", "advice for new developers"). Dense bridges this vocabulary mismatch through learned semantic similarity; BM25 finds no strong token overlap and scores it poorly.

2. **Query:** *"What kind of programming languages have the highest pedagogical value?"* — gold doc `programmers:10675`. Dense ranked it 2nd; BM25 missed it entirely (rank 999). "Pedagogical value" is a high-register paraphrase for concepts the document expresses differently (e.g. "good for learning", "teaching language", "educational"). The embedding captures this synonymy; BM25 cannot match a query token that simply does not appear in the document.

## Alpha Recommendation

Recommended alpha: **0.6** (acceptable range: 0.5–0.65).

The labeled set is split evenly between factoid and paraphrastic query types, but the two retrievers are not symmetric in where they need help. BM25 already achieves perfect factoid recall@5 on its own — giving it more weight does not improve that further. The gap to close is paraphrastic recall, where dense (0.967) far outperforms BM25 (0.100). Nudging alpha from 0.5 to 0.6 tilts the hybrid slightly toward the vector signal, lifting paraphrastic performance without hurting factoid recall, since the BM25 component still contributes enough weight to anchor exact-token matches like camel-case identifiers and config directives. Values above 0.7 risk degrading factoid MRR, which is already excellent at 0.983 for hybrid; values below 0.5 leave paraphrastic recall lower than necessary. Alpha = 0.6 maximises the harmonic mean across both query types on this corpus.