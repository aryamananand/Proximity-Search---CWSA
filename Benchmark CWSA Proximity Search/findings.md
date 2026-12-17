# CWSA proximity search: a reproducible search-core benchmark

**Bottom line.** CWSA v9's FTS5 intersection reduced the number of chapters sent to exact matching and improved query latency on two public books, without a disagreement on those sampled searches. But the current **1,000-candidate truncation can silently omit a valid result**: a controlled 1,051-section example misses the only true hit. This is a search-completeness issue, not merely a speed trade-off.

![Median search time and candidate units by corpus](benchmark_overview.png)

## What was actually evaluated

The cited Zenodo item is a **software deposit, not a research paper reporting a benchmark**. I worked from its synced abstract and the public [GitHub source](https://github.com/aryamananand/Proximity-Search---CWSA) at commit `3e46c3106eb9b086cac6307955e47ab40323c96d` (source labels itself v9.0). The [Zenodo record](https://doi.org/10.5281/zenodo.22199797) currently resolves to a v10.0 release, which **was not the version tested**. There were no other authored works or full-text paper in the synced profile.

The benchmark compiles CWSA's **unchanged** `Database.search_candidates`, `find_proximity_matches`, `split_query` and supporting definitions directly from that source via Python AST. It uses the actual SQLite schema, FTS5 index and exact matcher, but loads prepared text rather than invoking the Qt interface or PDF parser. The `README` suggests line/page boundaries; the actual matcher explicitly accepts spans across lines and pages within a structural unit. The tests follow the **code's** structural-unit semantics.

| Dataset | Searchable units | Tokens | Queries | CWSA median¹ | OR+verify median¹ | Scan+verify median¹ | CWSA unit recall |
|:--|--:|--:|--:|--:|--:|--:|--:|
| *Pride and Prejudice* (Project Gutenberg 1342) | 60 | 121,407 | 21 | 125.5 ms | 247.6 ms | 255.2 ms | 122/122 |
| *Frankenstein* (Project Gutenberg 84) | 28 | 74,919 | 21 | 37.0 ms | 156.4 ms | 157.3 ms | 59/59 |
| Synthetic controls (line/page/repeated-word probes) | 167 | 19,308 | 12 | 5.3 ms | 5.2 ms | 39.6 ms | 217/217 |
| Candidate-cap stress | 1,051 | 31,502 | 1 | 70.8 ms | 69.4 ms | 67.4 ms | **0/1** |

¹ Median of the **per-query** medians (five sequential warm-cache timings per query). Unit recall counts matching structural units, not occurrence-level or page-level hits. The two books are public **plain-text ebooks**, not PDF files; chapters were reconstructed from chapter headings and indexed as surrogate lines/pages. The line/page controls are generated text, not PDF layout tests. This deliberate substitution makes the search logic measurable, **but does not validate PDF extraction, reflow, indexing cost, GUI latency, CWSA collection relevance, or desktop end-to-end performance**. Corpus URLs and SHA-256 hashes are in `provenance.json`.

## Baselines and statistics

All methods use the **same CWSA exact verifier**, query parsing and per-unit word order. The intervention is candidate selection only: (1) original per-term FTS5 intersection, (2) an FTS5 OR probe admitting a unit if any term occurs, or (3) every unit (full scan). They are comparable search-pipeline baselines, **not different search semantics**. The reference truth is an independent exhaustive window matcher that checks ordering and distinct token positions. The CWSA candidate limit is 1,000 units (as used in its `SearchWorker`), while baselines here are uncapped; returned hit cap is 500. Thus a cap difference matters on the last stress case. Neither baseline is Lucene or an optimized native engine.

On the **same 21 queries per book**, the median of paired (other/CWSA) query-time ratios is **1.74×** (OR) and **2.03×** (scan) for *Pride and Prejudice*, and **2.78×** (OR) and **4.23×** (scan) for *Frankenstein*. One-sided paired Wilcoxon signed-rank tests of log time ratios give unadjusted p = 0.000042 and 0.00000095 for the first book, and p = 0.000065 and 0.00000095 for the second. These are exploratory query-level tests, **not independent-user performance or between-dataset generalization claims**; repeated timings were collapsed before testing and multiplicity was not corrected. Synthetic controls do not show an OR speed advantage (paired median OR/CWSA ratio 0.98); the one-query cap case has no meaningful inferential test. Candidate counts and all paired p-values appear in `leaderboard.xlsx`.

## Failure case and concrete fix

Query `signal planet`, gap = 3. In 1,050 first sections the terms are 30 words apart; the 1,051st section is literally **`signal planet`**. All 1,051 sections contain both terms, so CWSA's intersecting FTS5 query produces 1,051 candidate sections, orders them by file/unit, then applies `LIMIT 1000` **before** exact word-window verification. The true section is excluded; CWSA returns zero hits. OR+verify and full scan find it. `failure_cases.xlsx` records the missed section. This is a constructed worst case, not evidence of its frequency on the CWSA library.

**Fix to test:** page through the candidate set in stable order (or stream it), verify until 500 *actual* hits or exhaustion, rather than treating 1,000 candidates as a completeness-safe bound. Then repeat the stress test with the production index and verify that a late matching section is returned. Keep any separate user-visible result cap explicit.

## Scope and reproducibility

- Books: [Pride and Prejudice](https://www.gutenberg.org/ebooks/1342), [Frankenstein](https://www.gutenberg.org/ebooks/84); generated stress/controls in `benchmark-code/benchmark.py`. Fixed seed 1729; 55 queries total. Selection includes nearby, moderately spaced, wide-gap, unordered and negative queries; each corpus contributes its own sampled queries, so raw medians across books are not a controlled cross-corpus comparison.
- Code: `benchmark-code/benchmark.py`, next to the unmodified cloned CWSA source. From that directory run `python3 benchmark.py` with Python 3, `requests`, `pandas`, `scipy`, `matplotlib`, and `openpyxl` plus SQLite FTS5. No PySide6 or PyMuPDF is needed for this search-core run. Fresh source downloads can change: compare their SHA-256 hashes in `provenance.json` for exact replay.
- Generated outputs: `benchmark_overview.png` (overview), `leaderboard.xlsx` (aggregates, all per-query timings as medians, paired tests, provenance), `failure_cases.xlsx` (all unit-level disagreements), `summary.json` (machine-readable metrics), `provenance.json` (inputs). Full five-repeat timing arrays are computed in code but not exported. Absolute runtimes depend on hardware, cache and Python/SQLite builds; relative comparisons are local to this machine.
