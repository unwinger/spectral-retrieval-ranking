# Spectral retrieval, ranking changes and unlinked data

**Bingyue Yu** · [18 December 2026 (A–C)](20261218/) · [22 December 2026 (D–G)](20261222/)

Two searches can produce nearly identical average scores and still return different neighbors for the same query. These seven papers examine how often matches change, which predictions need checking after a model update, and what we can infer when records can no longer be paired.

## Papers

Select a title to read the abstract or a page count to open the PDF.

| Paper | Title and abstract | Manuscript | Supplement |
| :---: | :--- | ---: | ---: |
| **A** | [Local spectral resemblance beyond global variance in satellite Earth observations](#a-local-spectral-resemblance-beyond-global-variance-in-satellite-earth-observations) · [Preprint DOI](https://doi.org/10.21203/rs.3.rs-12081195/v1) | [25 pages](20261218/A_Spectral_resemblance/A_Manuscript.pdf) | [62 pages](20261218/A_Spectral_resemblance/A_Supplement.pdf) |
| **B** | [Aggregate scores can mask changes in nearest-neighbor retrieval](#b-aggregate-scores-can-mask-changes-in-nearest-neighbor-retrieval) | [17 pages](20261218/B_Retrieval/B_Manuscript.pdf) | [33 pages](20261218/B_Retrieval/B_Supplement.pdf) |
| **C** | [What score distributions and covariance reveal about changes in a ranking](#c-what-score-distributions-and-covariance-reveal-about-changes-in-a-ranking) | [21 pages](20261218/C_Ranking_theory/C_Manuscript.pdf) | [1 page](20261218/C_Ranking_theory/C_Supplement.pdf) |
| **D** | [Minimax recovery and variance estimation under partial linkage of two lists](#d-minimax-recovery-and-variance-estimation-under-partial-linkage-of-two-lists) | [41 pages](20261222/D_Partial_linkage/D_Manuscript.pdf) | [37 pages](20261222/D_Partial_linkage/D_Supplement.pdf) |
| **E** | [Group thresholds for estimating a multiway diagonal mean and its design variance](#e-group-thresholds-for-estimating-a-multiway-diagonal-mean-and-its-design-variance) | [30 pages](20261222/E_Multiway_diagonal_mean/E_Manuscript.pdf) | [47 pages](20261222/E_Multiway_diagonal_mean/E_Supplement.pdf) |
| **F** | [Prediction differences guide validation of updated spectral models](#f-prediction-differences-guide-validation-of-updated-spectral-models) | [27 pages](20261222/F_Spectral_model_validation/F_Manuscript.pdf) | [35 pages](20261222/F_Spectral_model_validation/F_Supplement.pdf) |
| **G** | [The value of a total for individual decisions from unlinked lists](#g-the-value-of-a-total-for-individual-decisions-from-unlinked-lists) | [36 pages](20261222/G_Unlinked_lists/G_Manuscript.pdf) | [83 pages](20261222/G_Unlinked_lists/G_Supplement.pdf) |

## Abstracts

### A. Local spectral resemblance beyond global variance in satellite Earth observations

Research Square preprint (v1) · [DOI 10.21203/rs.3.rs-12081195/v1](https://doi.org/10.21203/rs.3.rs-12081195/v1)

Two sites nearly 13,000 km apart had almost identical spectral shapes in six broad bands. How well do dominant patterns of spectral variation preserve these matches and predict their frequency? In four annual Landsat and Sentinel-2 samples spanning land and lakes worldwide, three principal axes explained 96% of spectral-shape variance. In paired observations, three-axis projection replaced about one-third of tight matches at equal selection rates.

A covariance model largely reproduced the slowing growth in match frequency as tolerance widened. We grouped observations by land cover and observing conditions. In held-out regions, 8.7% of pairs from groups represented in training had spectral angles of 2.8°–6.4°, compared with 8.2% predicted by a within-group mixture model.

In independent hyperspectral data, we selected the closest 0.5% of pair weight per representation. Full spectra replaced 55% of six-band match weight in 2023 and 59% in 2024. Modeling within-group clustering improved match-frequency predictions in both archives.

[Manuscript PDF](20261218/A_Spectral_resemblance/A_Manuscript.pdf) · [Supplement PDF](20261218/A_Spectral_resemblance/A_Supplement.pdf) · [Back to papers](#papers)

### B. Aggregate scores can mask changes in nearest-neighbor retrieval

Aggregate scores can remain nearly unchanged when two systems retrieve different references for the same queries. We examined how projection and approximate indexing alter retrieval and what incomplete reports reveal.

In 2020 Harmonized Landsat and Sentinel-2 data, pairs with spectral angles up to about 1.65° contributed only 7 parts per million of total weighted squared distance between sites. Three principal axes retained 95.78% of variance, yet these pairs lost 41.80% of their squared distance. Across 2020–2023, projections fitted to Landsat and Sentinel-2 differed in explained variance by 0.036 percentage points on average. Switching projections changed the nearest site for an average of 35.89% of query weight. Distinct sites shared classes and gains offset losses, leaving a mean absolute difference of 0.85 percentage points in agreement with mapped land cover.

In laboratory spectroscopy, similar mean absolute errors concealed large shifts in individual soil carbon predictions. References also changed at similar scores in smartphone activity recognition and SciFact retrieval.

For two references with signed scores uniform on (−1, 1) and zero covariance, the sharp identification interval for the change probability was 12.6–87.4% over all compatible couplings. We recommend reporting the weighted change rate alongside aggregate scores and retaining one change flag per query.

[Manuscript PDF](20261218/B_Retrieval/B_Manuscript.pdf) · [Supplement PDF](20261218/B_Retrieval/B_Supplement.pdf) · [Back to papers](#papers)

### C. What score distributions and covariance reveal about changes in a ranking

Separate score distributions can leave the pairing of two rankings unknown. We study identification of the probability of a change and minimax risk when query links are lost.

For ordered lists and unordered sets, we derive sharp bounds under marginal and covariance constraints. With two candidates and no ties, fixing the means and full covariance matrix precludes attaining both zero and one for the probability of a change of winner. With three or more candidates, the entire unit interval can be attained. For each nonconstant decision and each finite moment order, two populations can have identical within-search score laws and matching mixed moments through that order, yet change probabilities of zero and one. Both use the same library and projections in six dimensions.

For three unlinked histograms of minimum costs from the same sample of independent queries, we prove matching minimax bounds. Under the stated density conditions and a fixed linear bound on the probability of small positive excess costs, the critical resolutions for estimating a frequency, recovering all but a vanishing fraction of flags and recovering every flag or the exact count are respectively linear, quadratic and cubic in sample size. Each risk vanishes if and only if the resolution grows faster than its threshold.

[Manuscript PDF](20261218/C_Ranking_theory/C_Manuscript.pdf) · [Supplement PDF](20261218/C_Ranking_theory/C_Supplement.pdf) · [Back to papers](#papers)

### D. Minimax recovery and variance estimation under partial linkage of two lists

Two searches on the same queries supply three costs, the two separate minima and the minimum sum for a common candidate. Keeping two costs linked and reporting the third as an unordered list leaves the producer a choice of link. We show how that choice sets the reporting resolution needed to estimate the frequency of agreement.

Suppose *n* queries are independent, the laws are unknown, marginal densities are bounded and small positive gaps satisfy a fixed power bound. Report *m* bins per unit cost in one group. With the two minima linked, uniform consistency requires *m*/*n* → ∞, although one estimator is consistent at every fixed law when *m* = *n*. Leaving a separate minimum unlinked, with its density of bounded variation, requires *m*/√*n* → ∞ for both guarantees. We derive minimax risks for frequencies, individual decisions and exact recovery and characterize the attainable counts in one report.

For a fixed archive, a common random partition allows arbitrary row dependence. Two random halves suffice for unbiased estimation of a diagonal mean. With at least two units per group, estimating the design variance without bias from the same release requires three groups. For each integer *k* ≥ 2, the threshold is *k* + 1 groups for both the *k*th power of the mean and the *k*th signed error moment over all real matrices.

[Manuscript PDF](20261222/D_Partial_linkage/D_Manuscript.pdf) · [Supplement PDF](20261222/D_Partial_linkage/D_Supplement.pdf) · [Back to papers](#papers)

### E. Group thresholds for estimating a multiway diagonal mean and its design variance

When several lists describe the same units, a common group label can preserve information about matches after individual links are removed. We study the mean of a comparison over the true matches across *d* lists. Only the first list identifies the units.

A single uniform random partition into *G* equal groups of at least two units yields two thresholds. The diagonal mean admits an unbiased estimator for every array if and only if *G* ≥ *d*. For *G* ≥ *d*, the design variance of this contrast admits an unbiased estimator from the same report if and only if *G* ≥ ⌊3*d*/2⌋. Two marked entries suffice for the second lower bound. We decompose the variance by interaction order. Groups of size two eliminate all odd orders.

For binary comparisons with *n* passes among *n*<sup>*d*</sup> tuples and fixed *d*, the minimax squared error for the fraction of true matches that pass has order 1/*n* at *G* = *d*. It stays bounded away from zero with fewer groups or a fixed partition. We give minimax rates at every observable total. For additive costs, neighboring failure totals can have different risk orders. The smallest exchange compatible with the remaining entries characterizes count ambiguity.

[Manuscript PDF](20261222/E_Multiway_diagonal_mean/E_Manuscript.pdf) · [Supplement PDF](20261222/E_Multiway_diagonal_mean/E_Supplement.pdf) · [Back to papers](#papers)

### F. Prediction differences guide validation of updated spectral models

A spectral model can improve on average while individual predictions deteriorate. To test whether spectral distance identifies consequential changes, we ranked reference replacements in Harmonized Landsat and Sentinel-2 observations by spectral cost. The lower half by weight accounted for 1.07% of that cost but 49.77% of reversals in agreement with mapped land cover.

For quantitative predictions, the absolute difference between model outputs bounds the change in absolute error. We use this bound to prioritize samples and decide when to stop measuring.

In a validation replay on 21,771 European soils, three recalibrated organic carbon models lowered mean absolute error but increased individual errors for 41–45% of samples. To capture at least half the total magnitude of error changes in each country group, prioritizing prediction differences required 46–74% fewer validation assays than random ordering. For the random forest, targeting half the increases in error alone more than doubled assay demand.

[Manuscript PDF](20261222/F_Spectral_model_validation/F_Manuscript.pdf) · [Supplement PDF](20261222/F_Spectral_model_validation/F_Supplement.pdf) · [Back to papers](#papers)

### G. The value of a total for individual decisions from unlinked lists

How much does a message about a total improve decisions on the individuals who contribute to it? Independent rows follow a fixed known law. One list identifies the rows, while the others retain only group labels. Ambiguity about a binary flag has a witness on at most two rows. Ambiguity about the total can first arise in arbitrarily large groups.

We derive a conditional local limit for the total with random residue weights for arbitrary predetermined groups. A signed expansion relates changes in individual probabilities to reductions in decision error for bounded groups and under conditions allowing growing groups. For bounded groups a cut at the conditional mean preserves the first-order gain.

We then ask which totals require different decisions. With linked features, each row needs at most one decision threshold. If the probability of lying within *t* of a tie has order *t*<sup>*β*</sup>, *β* > 0, one feature-dependent bit preserves asymptotically all the gain exactly when *β* > 2. A count-only encoder needs a growing budget for every positive exponent.

With unlinked lists a decision can alternate at consecutive totals. For one fixed law with pairs and a single three-row group, four unrestricted messages match the exact-count risk, whereas intervals require *n* − 1 messages for *n* rows. We derive the risk difference at every budget. The two codes agree to order *n*<sup>−1/2</sup> and can differ at order 1/*n*.

[Manuscript PDF](20261222/G_Unlinked_lists/G_Manuscript.pdf) · [Supplement PDF](20261222/G_Unlinked_lists/G_Supplement.pdf) · [Back to papers](#papers)
