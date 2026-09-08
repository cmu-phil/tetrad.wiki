# Updates for Version 7.6.11

*Page last updated: September 8, 2026.*

Interim up-to-date beta versions of the Tetrad launch JAR with the
updates listed below can be downloaded using this link in **py-tetrad**:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click the link above and then click the
button with the downward-pointing arrow in the upper-right corner of the
page. This will save a file called **tetrad-current.jar**, which is a
launchable Tetrad interface JAR. You may rename this file if you wish to
distinguish versions.

------------------------------------------------------------------------

This release substantially expands Tetrad's nonlinear and mixed-data
workflow, introducing random Fourier feature (RFF) modeling frameworks
with heavy-tailed likelihoods, alongside strengthened diagnostics,
pre-search data auditing, calibration tooling, improved simulation
tools, exact discrete inference improvements, and a new dark-mode--
compatible interface. In addition, all identified bugs in the Tetrad
interface have been fixed and the py-tetrad Python wrapper updated to
the latest version.

------------------------------------------------------------------------

# New features

## 1. Added dark mode and theme-aware interface rendering.

Tetrad now includes a dark mode and broader theme-aware rendering across
the interface. Session and graph workbenches, nodes, edges, plots,
tables, and related UI components have been updated to respect the
active Swing look-and-feel. This improves readability and visual
consistency in both light and dark themes.

------------------------------------------------------------------------

## 2. Renamed and unified FF tests and scores (formerly KFF).

The previously named KFF tests and scores have been renamed to **FF
(Fourier Features)** tests and scores to better reflect their underlying
methodology. Naming, defaults, and parameterization have been unified
across tests and scores, improving clarity and consistency in hybrid
workflows.

------------------------------------------------------------------------

## 3. Added FFCI conditional independence test.

A new fast, general conditional independence test, **FFCI**, has been
added. FFCI uses random Fourier feature approximations to perform
nonlinear conditional independence testing efficiently and is designed
to scale to moderate and large sample sizes.

------------------------------------------------------------------------

## 4. Added FFML score.

A new nonlinear likelihood-based score, **FFML (Fourier Features --
Maximum Likelihood)**, has been added. FFML approximates
Gaussian-process marginal likelihood using random Fourier features and
scales well to larger datasets. A slower full-Gram-matrix version
remains available as **KML (Kernel Maximum Likelihood)**. These scores
are optimizations of the Gaussian-process score introduced in Huang,
Zhang, Schölkopf, and Zhang (2018).

------------------------------------------------------------------------

## 5. Added mixed versions of FFCI and FFML.

Mixed-data variants of both the FFCI test and the FFML score have been
added to support datasets containing both continuous and discrete
variables. Discrete variables are handled natively through appropriate
feature encodings, allowing nonlinear causal discovery to be applied
directly to mixed datasets.

------------------------------------------------------------------------

## 6. Added general BIC scores for additive-noise DAG search.

The general BIC scores **KCV-BIC** (full Gram matrix, slower) and
**RFF-BIC** (Fourier feature approximation, faster) remain available for
users who wish to orient all edges in a DAG under additive noise
assumptions. These scores are intended for DAG-search methods rather
than FGES and are useful when full orientation is desired rather than a
CPDAG.

------------------------------------------------------------------------

## 7. Improved PC-Max performance and robustness.

PC-Max has been substantially improved when used with FF-CI, often
matching or exceeding the performance of score-based methods in
simulation for moderate-density nonlinear models while remaining
computationally efficient.

------------------------------------------------------------------------

## 8. Added cycle-prevention checks during collider orientation.

PC now explicitly forbids collider orientations that would introduce
directed cycles, improving correctness and stability in finite-sample
settings.

------------------------------------------------------------------------

## 9. Expanded MAX-P collider orientation options.

MAX-P collider orientation now supports global and depth-stratified
variants, improved tie handling, and optional logging for diagnostics.

------------------------------------------------------------------------

## 10. Added a diagnostic tool for detecting nonlinear and additive structure.

A new analysis tool has been added to the **Tools menu of the Data
box**, allowing users to detect nonlinear and additive relationships
directly from data. This tool helps users choose appropriate causal
discovery algorithms.

------------------------------------------------------------------------

## 11. Added Vertex Checker and Markov diagnostics.

A new **Vertex Checker** tool has been added for diagnosing local
violations of the Markov property in an estimated graph. For each
vertex, the tool evaluates whether the conditional independencies
implied by the graph (given its Markov blanket) are supported by the
data using a selected conditional independence test.

The resulting p-values are aggregated into per-vertex diagnostics,
allowing users to identify specific variables where the model appears
mis-specified.

This tool extends the global Markov checking framework by localizing
discrepancies to individual vertices. In addition to reporting
vertex-level and model-wide uniformity statistics, the tool includes a
**model repair option**, which explores nearby graphs (via single-edge
edits) and ranks candidate modifications according to improvements in
vertex-level and overall Markov fit.

This workflow transforms Markov checking from a global goodness-of-fit
statistic into a localized model-debugging framework.

------------------------------------------------------------------------

## 12. Added DAG Factorization Comparison tool.

A new visualization tool has been added for assessing how well a
**DAG-based factorized decoding** recovers the marginal structure of a
dataset.

The tool takes a dataset and a DAG as input and displays two
synchronized plot matrices:

-   the original data on the left
-   an encoded--decoded reconstruction on the right, where the decode
    step is factorized according to the supplied DAG

A shared controller keeps the same variable pair and plot type in view
across both panels, making it easy to visually compare recovered
scatterplots and marginal histograms.

Internally, the reconstruction uses mechanisms learned from the dataset
(similar to the previous **Trained DAG Simulator**). The resulting
reconstructed data can also be exported and used downstream in other
boxes in the interface.

------------------------------------------------------------------------

## 13. Added DAG Model Scores panel.

A new **model-scoring panel** has been added for evaluating proposed
DAGs against a dataset.

The panel takes a dataset and one or more DAGs as input and reports a
table of metrics such as:

-   linear-Gaussian SEM fit measures (BIC, χ², CFI, model p-value,
    RMSEA)
-   nonlinear and mixed-data scores such as **FF-ML** and **Minimax
    t-RFF BIC**

This provides a single location for comparing multiple notions of model
fit.

------------------------------------------------------------------------

## 14. Added TRFF CI Test.

A new robust conditional independence test, **TRFF**, has been
added. The test models nonlinear relationships using random Fourier
feature representations and evaluates conditional dependence via
heavy-tailed regression residuals.

A minimax aggregation principle guards against heterogeneous effects and
local violations of modeling assumptions.

------------------------------------------------------------------------


## 15. Added TRFF BIC Score.

A complementary nonlinear score, **TRFF BIC**, represents
conditional response functions using random Fourier feature expansions
combined with a heavy-tailed likelihood and minimax aggregation.

It scales well to larger datasets and often performs competitively with
FF-ML.

------------------------------------------------------------------------


## 16. Added GCM CI Test.

The **Generalized Covariance Measure (GCM)** test fits regressions for
X\|Z and Y\|Z, computes residuals, and tests independence between
residuals. The method is computationally efficient because its runtime
is dominated by the regression fits rather than kernel operations.

------------------------------------------------------------------------

## 17. Added a new text-based Bayes Updater interface.

The previous interface has been replaced with a simpler text-based
interface designed to be easier to use and more compatible with
LLM-based workflows.

------------------------------------------------------------------------

## 18. Added experimental doubly robust ATE tool.

An experimental tool for computing **doubly robust average treatment
effects (ATEs)** has been added in the Regression box.

------------------------------------------------------------------------

## 19. Unified mixed-data nonlinear causal discovery workflow.

Nonlinear tests, scores, simulation, and ATE estimation now consistently
support **mixed continuous and discrete datasets** across the interface.

------------------------------------------------------------------------

## 20. Experimental: causal-learn KCI integration via Python bridge.

Tetrad can optionally call the **Kernel-based Conditional Independence
(KCI)** test from the Python **causal-learn** library via a lightweight
subprocess bridge.

This allows users to run causal-learn's kernel-based CI implementation
directly within Tetrad search algorithms such as PC and PC-Max.

Configuration uses a user-specified Python virtual environment
containing causal-learn.

Setup instructions:\
https://github.com/cmu-phil/tetrad/wiki/Setup-for-CL-KCI-in-Tetrad

------------------------------------------------------------------------

## 21. Added Trek-MIMIC latent structure discovery algorithm.

**Trek-MIMIC** has been added to the search interface as a new latent
structure discovery algorithm targeting Multiple Indicators Multiple
Causes (MIMIC) models. Trek-MIMIC assumes linearity and uses rank-based
tests to identify clusters of indicators sharing a common latent cause,
recover measured input variables that drive those latents, and orient
and prune the latent-latent structure. Parameters controlling latent
subset size, higher-rank expansion, and orient-and-prune behavior are
configurable from the interface.

------------------------------------------------------------------------

## 22. Added Random MIMIC graph generator.

A new **Random MIMIC** graph generator has been added for simulation
and benchmarking of MIMIC-style models. Each group in the generated
graph has a single latent factor with private measured cause nodes
(parents of the latent) and measured indicator nodes (children of the
latent). A random meta-DAG is built over the latents, with optional
shared measured parents wired across pairs of latents and optional
impurities including cross-loadings, directed edges among measured
nodes, and bidirected associations.

## 23. Added DAO simulation.

A linear simulation type that avoid VAR-Sortability issues.
https://arxiv.org/pdf/2405.13100

## 24. Added efficient compositional graphoid singleton closure.

A new method has been added to GraphoidAxioms for efficiently computing singleton
conditional independencies implied by the compositional graphoid axiom. The method
runs efficiently and correctly recovers the additional CIs found by the All Subsets
option in the Markov Checker.

------------------------------------------------------------------------

## 25. Added a comprehensive missing-data handling framework.

Missing-data handling is now explicit and configurable throughout
Tetrad. A new **MissingDataPolicy** framework (LISTWISE, TESTWISE,
EM_COVARIANCE, MULTIPLE_IMPUTATION, FAIL) has been wired into the core
tests and scores, including Fisher Z, SEM-BIC, BDeu, Discrete BIC,
Conditional Gaussian, Degenerate Gaussian, and MVP. Supporting
components include:

-   **EmCovarianceEstimator** for maximum-likelihood covariance
    estimation under missingness via the EM algorithm
-   **MvnImputer** and **MiceLiteImputer** (predictive mean matching for
    mixed data) behind a common **MultipleImputer** interface, with
    **ImputationSearch** for running searches over multiply imputed
    datasets
-   **MissingDataAudit** for auditing missingness patterns (including
    Little's MCAR test)
-   **TestwiseRows**, a shared cached row-subset utility that
    substantially speeds up testwise deletion

Tests and scores now report which missing-data policies they support
via new `getMissingValueSupport` methods, and all policies are
documented in the parameter manual. Policy enforcement has since been
extended across the remaining tests and scores (see Bug Fixes), so that
every affected test and score either honors an explicit policy or fails
loudly rather than silently dropping rows.

------------------------------------------------------------------------

## 26. Added a pre-search Data Audit tool.

A new **Data Audit** tool (Tools menu of the Data box) runs a battery
of pre-search checks on a dataset and reports coded findings, including
variable typing problems, discrete cardinality and small-cell issues,
missing data, high correlation, near-determinism, non-Gaussianity,
constant columns, serial (row-order) dependence, and sample-size
adequacy. Exactly constant columns are detected first and excluded from
downstream checks so they cannot mask other findings. The serial
dependence check uses Ljung-Box tests over short lags, reports an AR(1)
effective sample size, and can optionally be computed within groups
defined by a chosen discrete grouping variable. Findings are shown in a
sortable audit table in the interface. The audit reports findings only;
interpretation and recommendations are left to the user or to
LLM-assisted workflows.

------------------------------------------------------------------------

## 27. Added Wild Bootstrap Markov checking.

A new **wild-bootstrap Markov check** provides joint calibration of the
dependencies tested by the Markov Checker using omnibus statistics with
per-observation bootstrap weights. Uniformity testing in the Markov and
Vertex checkers can now be performed in KS, AD, or WB modes, and wild
bootstrap p-values are available in the Vertex Checker and Vertex
Repair tools. A new **MarkovCheckFdrCutoffP** statistic reports the FDR
cutoff p-value, displayed in the interface.

------------------------------------------------------------------------

## 28. Added a modular parameter-sweep and stability-selection framework.

**ParameterSweep** and **StARS** have been refactored around a new
**SweepResult** abstraction for modular parameter tuning with adjacency
instability metrics, and **StabilitySelection** has been updated
accordingly. Sweeps are now seed-reproducible.

------------------------------------------------------------------------

## 29. Major FCIT overhaul.

FCIT has been substantially reworked for correctness, speed, and
configurability. Changes include memoized and shallow variants of
recursive blocking, cached separation sets reused across sweeps,
per-operation timeouts, configurable recursive depth and discriminating
path length, spurious-edge detection with legality validation, a
COMPLETE_GRAPH start mode, conflict-driven mark-flip escalation in
separator search, a saturating step for stalled removals, and detailed
thoroughness parameters exposing speed--completeness tradeoffs. The
algorithm's behavior has been validated against exhaustive
enumerations of true PAG spaces using a new family of internal
correctness harnesses.

------------------------------------------------------------------------

## 30. Added FCIT-ZM and FCIT-SL variants.

Two new FCIT variants have been added: **FCIT-ZM**, which routes
commits through MAG legality gates (with configurable PAG/MAG commit
routes) and tracks interim PAGs during search, and **FCIT-SL**, a
Step-Lemma-guided representative search with closure-cover and
class-walk candidate generation. Both are aimed at improving the
soundness of PAG output under latent confounding. FCIT-ZM now certifies
that its final output is a legal PAG, falling back to the canonical PAG
of the certified MAG when the interim graph does not conform.

------------------------------------------------------------------------

## 31. Improved *-FCI legality gating and determinism.

The Star-FCI framework now performs PAG legality gating by default
(**StarFciGuaranteePag**, with a `doLegalityGating` parameter), applies
Possible-D-SEP removal with a configurable `maxPossibleDsepPathLength`,
and includes full GFCI-style reorientation. Nondeterminism in BFCI and
GFCI traced to global RNG usage and random edge shuffling has been
removed, and a `parallelized` parameter now gives explicit control over
parallel stream processing. `BossFci` has been renamed **Bfci** for
naming consistency, and the original GFCI implementation is retained as
`GfciOld` for reproducibility.

------------------------------------------------------------------------

## 32. Preserved background-knowledge orientations in *-FCI PAGs.

A new **StarFciKeepKnowledgeOrientations** base class ensures that
orientations induced by background knowledge (e.g., tiers) are
preserved in the output PAGs of GFCI, SP-FCI, FCIT, FCIT-SL, and
FCIT-ZM, while maintaining legality checks. This addresses cases where
knowledge-induced orientations were previously lost or overridden
during final orientation.

------------------------------------------------------------------------

## 33. Added ICD algorithm.

The **ICD (Iterative Causal Discovery)** algorithm has been added to
the search interface for learning PAGs in the presence of latent
confounders.

------------------------------------------------------------------------


## 34. Added new RCIT implementation.

A new implementation of the **Randomized Conditional Independence Test
(RCIT)** has been added, with feature-based kernel approximations and
configurable hyperparameters, replacing the previously deprecated
version.

------------------------------------------------------------------------

## 35. Added per-edge prior support.

New **EdgePriors**, **EdgePriorScore**, and **EdgePriorTest** classes
allow per-edge priors on adjacency presence to be combined with
existing scores and tests. Priors can be constructed from annotations
or log-odds, restricted to variable subsets, and anchored at a chosen
significance level. A Python-friendly **EdgePriorFacade** supports use
from py-tetrad, and a worked usage example is included. A companion
**EdgePriorScoreFacade** provides the same convenience construction for
score-based searches, including scaling of priors to toll penalties and
notes on score equivalence and thread safety.

------------------------------------------------------------------------

## 36. Added experimental BOSS-Top-K and PC-AR algorithms.

**BossTopK** returns a top-k pool of Best Order Score Search results
with CPDAG de-duplication, split-threshold options, and optional
cross-branch pooling. **PcAr** is an adjacency-rescue variant of PC
with tier-1 clash detection (CPC-ambiguous and bidirected clashes) and
posterior-odds-based recovery options. Both are marked experimental.

------------------------------------------------------------------------

## 37. Added CD-NOD-BOSS wrapper.

A **CdnodBoss** wrapper has been added for the CD-NOD-BOSS algorithm,
using BOSS for backbone handling with constraint-based collider
orientation, and supporting sepset logic, collider styles, and context
exclusions.

------------------------------------------------------------------------

## 38. Improved adjustment and effect estimation.

**RecursiveAdjustment** and path amenability logic have been revised to
align strictly with Perkovic et al. (JMLR 2018), including visibility
checks for MAGs, with comprehensive unit tests over DAG, MAG, and PAG
scenarios. The doubly robust ATE estimator now skips degenerate
bootstrap resamples, handles non-finite estimates, and uses ridge
regression with configurable regularization.

------------------------------------------------------------------------

## 39. Extended KML score to mixed parents.

The Kernel Marginal Likelihood (KML) score now supports mixed
continuous and discrete parents via a product-kernel approach with a
configurable categorical kernel parameter.

------------------------------------------------------------------------

## 40. Added undo/redo and live text editing in the Graph editor.

The Graph editor now supports undo/redo with full state management, and
a text editor mode supports live graph updates.

------------------------------------------------------------------------


## 41. Added new data transforms.

New data transforms include per-variable logarithmic transformations
(with safe offset computation and round-trip consistency), a **Thin
Rows** transform for thinning rows by interval and offset (useful for
serially dependent data), and a source-column option in **Concatenate
Datasets** recording concatenation provenance.

------------------------------------------------------------------------

## 42. Added new graph comparison statistics.

**AncestorPrecision** and **AncestorRecall** have been added to the
graph comparison statistics, along with a statistic for bidirected
edges corresponding to an existing latent common cause. Two further
statistics, **NumVisibleEdges** and **NumCorrectVisibleEdges**, report
the number of visible edges in an estimated PAG and how many of those
are correct.

------------------------------------------------------------------------

## 43. Improved data-selection and table interactions.

The data subsetter now starts with all variables in the Selected list
(so subsetting is a one-step removal) and provides Sort/Restore acting
on both lists. Table copying across the interface now handles empty
selections properly, uses platform shortcut conventions (Command on
macOS, Control elsewhere), and offers "Select All Cells" menu options.
The subsetter additionally supports **condition-based row filtering**,
with discrete and continuous constraints entered in a condition field
and a live row count; condition specifications are persisted and
restored with the session.

------------------------------------------------------------------------

## 44. Added a Guided Algorithm Card.

A new **Guided Algorithm Card** replaces the previous algorithm card as
the default algorithm-selection interface (the old card is retained for
backward compatibility). The new card is structured around a common
`AlgorithmChooser` interface and guides selection by data
characteristics -- data type, latent confounding, cyclicity, linearity,
and so on -- using filter-based narrowing rather than requiring users to
recognize algorithm names in a flat list. The card also exposes methods
for programmatically toggling experimental mode, selecting an
algorithm, and listing the tests and scores compatible with it, which
makes it scriptable from tests and from LLM-assisted workflows.

------------------------------------------------------------------------

## 45. Added a local "Include experimental" toggle.

Editors now carry a local **Include experimental** checkbox in addition
to the global "Show experimental" preference. The two settings are
independent: the card's local switch governs what that editor shows,
while the global preference sets the default. The previous requirement
to restart Tetrad after changing the global preference has been removed,
and the algorithm, test, and score registries now maintain dual
instances so that experimental and non-experimental views stay
consistent. `BasisFunctionBicScore` is no longer marked experimental.

------------------------------------------------------------------------

## 46. Added pooled multi-dataset search (IMaGES-style).

Score- and test-based algorithms can now be run over several datasets
at once by pooling rather than by averaging scores. A new
`poolDataSets` parameter, together with **PooledIndependenceWrapper**
and **PooledScoreWrapper**, allows any test or score to be applied to a
collection of datasets. For pooled independence testing, a
`pooledTestMethod` parameter selects the combining rule, with
**Fisher's method** as the default and **Tippett's method** available as
an alternative. Both are supported from the interface and documented in
the parameter manual.

------------------------------------------------------------------------

## 47. Added shared adaptive basis selection across datasets.

A new **MultiDataSetScoreWrapper** interface lets a score construct a
single shared embedding across several datasets, and
`BasisFunctionBicScore` implements it so that IMaGES-style searches use
one common basis rather than a separately fitted basis per dataset. This
removes a source of incomparability between per-dataset scores. A
companion `adaptiveBasisSelection` parameter prunes uninformative basis
columns, with backward-compatible defaults, and
`basisRankTransform` adds a rank-based embedding option.

------------------------------------------------------------------------

## 48. Added text import and export of parameter settings.

Algorithm and simulation parameter settings can now be exported as
plain text and pasted back in. A **Settings as Text...** button renders
a copyable summary of the current parameterization (including the
selected simulation and graph types), and a **Paste Settings...** button
parses such a summary back into the interface, with validation and
dropdown restoration. This makes parameterizations reproducible across
sessions, easy to include in bug reports, and easy to move between the
interface and py-tetrad or LLM-assisted workflows.

------------------------------------------------------------------------

## 49. Added the BE-GCM conditional independence test.

A **Basis-Expanded Generalized Covariance Measure (BE-GCM)** test has
been added, extending the GCM test with basis-expanded regressions.
Configurable parameters include `gcmMultiplierSamples`,
`gcmZTruncationLimit`, and `gcmControlFunction`. Row filtering is
supported, calibration at small sample sizes has been improved, and
p-value handling at degenerate edge cases has been refined.

------------------------------------------------------------------------

## 50. Added median ensemble graphs for bootstrap searches.

Bootstrap searches can now report a **median** ensemble graph, which is
constructed so as to be a legal graph of the appropriate type. The
median graph is now the default display for bootstrap searches, and the
ensemble menu has been updated for consistency.

------------------------------------------------------------------------

## 51. Added block resampling and time-lag-aware bootstrapping.

**ParameterSweep** now supports group-based (block) resampling with a
configurable grouping variable, so that resampling respects clustered or
repeated-measures structure rather than treating rows as exchangeable.
Separately, bootstrap resampling for time-lagged datasets has been fixed
so that lagging occurs *before* resampling, preserving temporal
structure; a helper class and unit tests support this ordering across
the core algorithms.

------------------------------------------------------------------------

## 52. Added BOSS-CCD for cyclic causal discovery.

A new **BossCcd** class implements BOSS-CCD, combining BOSS backbone
search with CCD-style handling of cyclic structure. The algorithm is
available from the search interface, with a usage harness and manual
entry. Relatedly, CCD Step D now accepts a `parallelized` flag for
optional parallel execution, and a new **Select 2-Cycles** action in the
graph workbench highlight menu makes 2-cycles easy to inspect in
directed cyclic graphs.

------------------------------------------------------------------------

## 53. Added Gaussian copula correlation estimation.

A **Gaussian Copula Correlation** model has been added to the interface,
backed by new copula-correlation estimation in `DataTransforms`. This
provides a rank-based correlation estimate suitable for continuous data
with non-Gaussian marginals, usable as input wherever a correlation or
covariance matrix is accepted.

------------------------------------------------------------------------

## 54. Added the FLOP algorithm and ILS restarts for BOSS.

**FLOP (Fast Learning of Order and Parents)** has been added, comprising
`FlopInitialOrder` for computing an initial order, `FlopCore` for the
correlation-matrix-based core algorithm, and a `Flop` wrapper for Tetrad
compatibility. FLOP provides an efficient order-based alternative that
can also supply initial orders to order-based searches such as BOSS.

In parallel, BOSS has gained a `useIlsRestarts` parameter implementing
an **iterated local search** restart strategy for escaping local optima,
together with optional randomization of candidate visit order and tie
acceptance during grow-shrink phases, all seed-reproducible. A
`BossIlsFlopStudy` harness is included for comparing BOSS and FLOP
search variants.

------------------------------------------------------------------------

## 55. Added BGe scores, including degenerate-Gaussian and basis-function variants.

A **BGe (Bayesian Gaussian equivalent)** score has been added, with
hyperparameters `bgeAlphaMu` and `bgeAlphaWOffset`. Two extensions
follow the same pattern used for the BIC-family scores: **DG-BGe**,
which applies BGe over a degenerate-Gaussian embedding, and **BF-BGe**,
which applies it over a basis-function embedding, both governed by
`truncationLimit`. A `discreteInteractionOrder` parameter controls
interaction columns among discrete parents in the two embedded variants.

Because BGe integrates over parameters rather than penalizing them,
these scores remove the penalty-discount tuning question entirely, which
makes them a useful reference point when calibrating BIC-family
penalties on a given dataset.

------------------------------------------------------------------------

## 56. Added a Calibration Calculator tool.

A new **Calibration Calculator** (replacing the earlier standalone
penalty-discount calculator) provides a single place to reason about the
two calibration knobs that most affect search results: the significance
level **alpha** for constraint-based methods and the **penalty
discount** for BIC-family scores. Backing this are new methods on
`SemBicScore` -- `penaltyDiscountForAlpha`,
`penaltyDiscountForExpectedFalseEdges`,
`penaltyDiscountForFalseDiscoveryRate`, and
`minDetectablePartialCorrelation` -- which express the penalty discount
in terms of interpretable quantities (a target test size, an expected
number of false edges, a target FDR given an expected degree, or a
minimum detectable partial correlation) rather than as an ad hoc
multiplier. An `AlphaReport` provides the corresponding calibration
report for constraint-based methods, using the LRT-family noncentral
chi-square.

A third **Explanation** tab gives a plain-language account of what each
quantity means, what it assumes, and how the two interact. Calculated
values are deliberately *not* applied automatically: the user copies
them into the parameter fields, which keeps the choice of calibration an
explicit modeling decision rather than a hidden default.

------------------------------------------------------------------------

## 57. Added a parametric-bootstrap null reference for the Markov check.

A new **MarkovCheckNullReference** supplies a simulated null reference
for the Markov check, so that a failing uniformity result can be
attributed to model inadequacy rather than to miscalibration of the
test itself. Reference distributions can be generated from a trained-DAG
simulator or from a linear SEM simulator fit to the data. This addresses
the common situation in which a test's own finite-sample behavior on a
given dataset -- not the graph -- is what drives the rejection.

------------------------------------------------------------------------

## 58. Added per-fact effective sample size for block-structured data.

A new **PerFactEss** utility computes an effective sample size for each
tested conditional independence fact, accounting for block structure in
the rows. Block-aware ESS has been wired into `MarkovCheck` and
`IndTestFisherZ`, with ESS options exposed in the Vertex Checker
interface, and effective sample size is now also supported in
`ConditionalGaussianScore` and `IndTestConditionalGaussianLrt`.

This matters because row dependence -- from repeated measures, panel
structure, or serial correlation -- inflates apparent evidence and is a
frequent cause of Markov check failures that have nothing to do with
structural misspecification.

------------------------------------------------------------------------


## 59. Added block-based data transforms.

Two new transforms in the Data box support datasets with grouped rows:
**Add Block ID Column**, which derives a block identifier from one or
more key columns, and **Center Within Blocks**, which removes
block-level means. Together with grouped serial-dependence findings in
the Data Audit, these support the distinction between *nuisance block
structure*, which within-block centering can remove, and *genuine time
series*, which requires lag modeling instead.

------------------------------------------------------------------------

## 60. Expanded the Data Audit with new checks and a notes channel.

The pre-search Data Audit has gained several new findings:

-   **SENTINEL_VALUE** -- detects sentinel codes (e.g., 0, -1, -999)
    masquerading as legitimate values in continuous variables, with
    configurable thresholds and an optional recoding action
-   **cell determinism** -- flags deterministic relations among cells
-   **explaining subsets for near-determinism** -- for
    NEAR_DETERMINISM_CONTINUOUS findings, the audit now identifies the
    small subset of predictors that accounts for the dependence, and
    reports separately when the dependence is diffuse rather than
    localized
-   **duplicate columns**
-   **non-positive-semidefinite pairwise correlation matrix**
-   **complete-case singularity**
-   **group-constant variables**

A new `notes()` API adds a separate cross-reference channel: where a
finding is ambiguous, the audit can point to related diagnostics
without issuing a recommendation. This preserves the audit's
findings-only contract while making the connections between findings
visible. Notes are rendered as a footer in the audit interface and are
included in the JSON serialization.

------------------------------------------------------------------------

## 61. Added a covariance matrix audit.

A new **CovarianceAudit** extends pre-search auditing to datasets
supplied as covariance matrices rather than raw data, checking variances,
symmetry (with correction), eigenvalue structure, correlation findings,
and sample-size adequacy. It is surfaced through the same Data Audit
action, with its own findings and report. Relatedly, the covariance file
loader now reports parsing warnings through a new `getWarnings` method
on the `CovarianceData` interface.

------------------------------------------------------------------------

## 62. Added G-Regression for total effect estimation on MPDAGs.

A new **GRegression** class estimates total causal effects on MPDAGs
following Guo and Perković (2022), with validation checks, bootstrap
support, and an interface model and editor. The implementation has been
cross-checked against the R package **eff2** using generated adjacency
and data files and a supporting R script, and the identification and
effect-estimation results agree.

The editor supports background knowledge with Meek-rule closure,
detecting conflicts between supplied knowledge and the input graph, and
displays witness paths and structural equations. A **Joint Parents**
intervention mode estimates the effect of intervening on all parents of
a target, `do(parents(y))`.

------------------------------------------------------------------------

## 63. Added Observational Study, Designed Experiment, and Backbone SEM simulations.

Three new simulation types have been added, aimed at generating data
whose structure resembles that of real studies rather than generic
random SEMs:

-   **Observational Study** -- generates variables with distinct roles
    (system, exposure, outcome, confounder, proxy, and so on), with
    configurable serial and panel structure. Parameters cover graph and
    role structure (`osGraph`, `osType`, `osForm`, `osDegrade`),
    serial and panel structure (`osSerial`, `osPanel`,
    `osPanelNumSubjects`, `osPanelEmitSubjectColumn`,
    `osPanelEmitSubjectsAsDataSets`), and discrete system variables
    (`osTypePropSystemDiscrete`) for mixed-data evaluation.
-   **Designed Experiment** -- generates data with randomized
    assignment structure.
-   **Backbone SEM** -- generates standardized strong and weak edges
    with monotone margins.

A new **ProvidesKnowledge** interface lets a simulation publish the
background knowledge implied by its design (for example, role-based
tiers), and `KnowledgeBoxModel` initializes from it. This closes a gap
in which the knowledge a design obviously licenses had to be re-entered
by hand before search.

------------------------------------------------------------------------

## 64. Added text editing of background knowledge.

The Knowledge box now has a **Text** tab showing knowledge in monospaced
form, with **Apply** and **Revert** buttons and dynamic parsing, so
knowledge can be edited directly as text rather than only through the
graphical editor. `SimpleDataLoader` now supports loading knowledge from
character streams to make this possible. Parentless knowledge boxes
include an explanatory header and syntax guide.

------------------------------------------------------------------------

## 65. Added background-knowledge support to PAG legality checking.

A new `isLegalPagModuloKnowledge` check performs tier-aware PAG
validation, and `fciOrientbk` re-applies knowledge marks after
re-orientation, so that knowledge-refined graphs are certified as legal
rather than rejected for orientations that knowledge itself forced.
`StarFciGuaranteePag` and its dependents (`Gfci`, `Bfci`, `SpFci`,
`GraspFci`) have been refactored to preserve both invariant and
knowledge-forced marks through candidate handling. `TestKnowledge` has
been split into `testKnowledgeCpdag` and `testKnowledgePag` to separate
CPDAG and PAG semantics, which differ in what tier knowledge implies
about edge legality.

------------------------------------------------------------------------

## 66. Added calibrated p-value reporting from scores.

A new **ProvidesCalibratedPValue** interface allows a score to report a
calibrated p-value alongside its score difference, implemented first for
the SEM BIC score. A `scoreTestCalibratedPValues` parameter enables use
of these p-values in Markov check diagnostics, and
`scoreCheckPenaltyDiscount` exposes the penalty discount used for score
checking as an independent parameter. This makes score-based
independence decisions comparable to test-based ones on a common
p-value scale.

------------------------------------------------------------------------

## 67. Improved discriminating-path separator search.

The recursive discriminating-path search in `R0R4StrategyTestBased` now
supports **max-p** selection (via `setDdpMaxP`) and a **GREEDY**
optimization mode alongside the existing recursive mode, with harness
tests comparing the two. Independence tests incorporate direction-aware
strength calculations, and separating-set selection now prefers the
strongest independence rather than the first one found. `GREEDY` is now
the default blocking type in `StarFciGuaranteePag` and `GfciOld`.

------------------------------------------------------------------------

## 68. Added BOSS-based initial skeletons for FASK.

A `useBossAdjacencies` parameter has been added to FASK, allowing the
initial skeleton to be taken from a BOSS search rather than from the
default adjacency procedure.

------------------------------------------------------------------------

## 69. Added a symmetrized option for the TRFF LR Test.

A `trffSymmetrized` parameter makes the TRFF LR test invariant to the
order of the tested pair, with caching of symmetrized p-values and a
`nestedFitCache` for fit reuse. Documentation for the TRFF LR Test and
the Minimax Conditional Independence Test has been added to the manual.

------------------------------------------------------------------------

## 70. Integrated Plot Matrix with the nonlinearity checks.

The nonlinearity checks table now has a **Plot Matrix** button that
opens a plot matrix restricted to the variables in the selected row, so
that a flagged nonlinear relationship can be inspected visually without
manually reconstructing the variable selection. `PlotMatrix` supports
variable preselection and subset listing to make this possible. A **Copy
Table** action has also been added to the nonlinearity checks panel.

------------------------------------------------------------------------

## 71. Improved logging of final FCI orientations.

A new `logFinalOrientations` parameter produces rule-by-rule output from
the FCI orientation engine across the *-FCI algorithms, making it
possible to see which rule produced each mark in a final PAG. Verbose
logging in `StarFciGuaranteePag` has been expanded to show p-values for
failed removals, batch formatting for joint removals, and clearer
reporting of saturating steps.

------------------------------------------------------------------------

## 72. Removed superseded methods.

Several methods that have been superseded or that did not survive
evaluation have been removed to reduce confusion:

-   **LegendreBicScore** and **LegendreLrIndTest** (orthogonal
    polynomial mixed-data methods) have been removed, along with their
    supporting utilities and documentation entries.
-   Legacy **Minimax CI** implementations (`MinimaxTRffIndTest`,
    `MinimaxTRffTest`, `NeykovMinimaxCITest`) have been removed in
    favor of the current implementation.
-   **LvBoss** and its related latent-variable MAG-BIC search classes
    have been removed. Their design goals are carried forward by GMAS,
    which has been refined to enforce background knowledge in both
    stages (`refineWithKnowledge`), to support a `triangleEscapeOnly`
    two-move escape option, and to evaluate MAG maximality lazily for
    speed.

------------------------------------------------------------------------

## 73. Added wildcard batch moves in the Knowledge editor.

The **Tiers** and **Other Groups** tabs of the Knowledge box now include
wildcard pattern fields for batch variable management. Patterns use `*`
to match any string of characters and `?` to match a single character,
with comma-separated alternatives; matching is whole-name and case
sensitive. All variables matching a pattern can be moved to a chosen
tier, or added to a knowledge group slot, in a single action. This is
especially useful for large variable sets such as lagged data, where a
pattern selects a whole lag at once. A new **VariableGlob** utility
performs the matching, and the previous non-functional "Find" buttons
have been removed.

------------------------------------------------------------------------

## 74. Redesigned the Calculator editor and expanded the expression language.

The **Calculator** editor has been cleaned up: the number pad has been
replaced with a compact operator strip, the function list has been
widened to show full signatures, the expression area has been enlarged,
and expressions are now validated when focus leaves the field, with
visual feedback for invalid input. Several parsing bugs were fixed along
the way.

The expression language itself has gained ten new functions -- `log`,
`log2`, `log1p`, `logit`, `cbrt`, `asinh`, `acosh`, `atanh`, and `mod`
-- and two new distributions, **Bernoulli** and **Binomial**. All
expression descriptors have been migrated to declared arities, so that
functions report and enforce the number of arguments they accept.

------------------------------------------------------------------------

## 75. Session node input dialogs are now generated from the model constructors.

Double-clicking a session node whose parent boxes are not correctly
configured previously showed hand-written messages that had drifted out
of sync with the code and were often wrong or misleading. These dialogs
are now generated dynamically from the model constructors themselves.
The generated message identifies parent boxes that do not yet contain a
model, lists what the current parents provide, and lists the valid input
combinations for the box, so the user can see exactly what is missing.

------------------------------------------------------------------------

## 76. Added a parameterization editor for the Hybrid CG parametric model.

A new parameter editor for the **Hybrid CG PM** lets the user choose how
variables are typed when the parametric model is constructed from a
graph: using the types recorded in the graph's variables (the default),
all continuous, all discrete, or a fixed-proportion mixture. For
discrete variables, minimum and maximum category counts are
configurable.

------------------------------------------------------------------------

## 77. Added a nonlinear near-determinism check to the Data Audit.

A new **NEAR_DETERMINISM_NONLINEAR** finding flags continuous variables
that are nearly smooth -- generally nonlinear -- functions of small sets
of other continuous variables, which the linear multiple-R-squared check
cannot see. For each continuous target, a determining subset is grown
greedily, scoring each candidate set by the leave-one-out
cross-validated R-squared of a natural-cubic-spline regression of the
target on the set. Because the reported R-squared is out of sample, it
cannot be inflated by basis flexibility alone; on independent data it
stays near zero even after greedy selection. The motivating case is the
Algerian forest fires dataset, where the fire-weather indices ISI and
FWI are exact nonlinear functions of other columns, invisible to both
the linear check and the cell-inspection check. Near-determinism of any
functional form is a near-faithfulness hazard that destabilizes
conditional independence judgments, so surfacing it before search
matters.

------------------------------------------------------------------------

## 78. Added the ION algorithm for searches over overlapping variable sets.

**ION (Integration of Overlapping Networks)**, due to Tillman and
Danks, has been moved out of work-in-progress and into the search
interface. The wrapper now runs **BFCI** for the per-dataset searches,
since ION requires legal PAG inputs and FCI does not guarantee legality.
The algorithm has also been made robust to noisy, mutually inconsistent
inputs -- the situation that arises whenever the per-dataset searches
make finite-sample errors -- via majority voting over conflicting
independence facts, best-effort fallbacks when the constraint set is
jointly unsatisfiable, and corrected trek-elimination accounting. On
simulated overlapping datasets that previously returned empty graphs,
the revised algorithm now recovers most true edges at high precision.
Related fixes to the companion **IOD** algorithm are listed under Bug
Fixes below.

------------------------------------------------------------------------

# Bug fixes and technical improvements

1.  Unified independence testing and p-value caching for vertex
    diagnostics.

2.  Improved consistency of Markov and vertex-level diagnostics.

3.  Locality-based speedups for Vertex Repair.

4.  Improved ranking and filtering of Vertex Repair candidates.

5.  FF-CI p-value approximation options fixed.

6.  Improved defaults for FF-ML bandwidth estimation.

7.  Fixed BOSS non-termination bug under background knowledge.

8.  GridSearch reliability improvements.

9. Standardization added to additive noise simulator.

10. Required knowledge handling fixed for PC.

11. Junction Tree and Row Summing Exact updaters now produce identical
results.

12. Improved numerical stability of BOSS under background knowledge.

13. Improved simulator consistency across nonlinear model families.

14. Improvements to the infrastructure of the Tetrad interface,
addressing long-standing issues in session node lifecycle management,
event dispatch, and UI state consistency.

15. Switched to natural sorting through out the code, so that X10 doesn't get sorted before X2 alphabetically, e.g.

16. Moved algorithms flowchart dialog to inside the Tetrad codebase.

17. Scaled up Chi Square test by improving the AD Tree implementation.

18. Fixed bugs relating to identification of target and source graphs for stats list comparison and related tools.

19. Fixed issues with replicating graph support for BOSS and other algorithms.

20. Fixed buggy knowledge layouts in the interface.

21. Fixed issues for Vertex Checker and Markov Checker (including Vertex Repair) related to coordination across tools and default parameterization handling.

22. Added simulation study for Vertex Repair.

23. Fixed bug in data loader where if an Excel file with blank columns was loaded the interface would hang; an error message is now shown.

24. Fixed directed cycles introduced by revertToUnshieldedColliders in MeekRules.

25. Fixed non-standard implementation of Meek Rule R4.

26. Added Fisher Z causal-learn Python bridge test.

27. Deprecated Rcit.java; FFCI documented as RCIT variant.

Rcit.java has been deprecated to avoid confusion with the published RCIT method. Users
requiring RCIT as a baseline are directed to the causal-learn implementation via the
Python bridge. FFCI is now documented as a variant of RCIT.

28. Fixed a systematic miscalibration in Anderson-Darling uniformity tests
used by the Markov and Vertex checkers. The tests incorrectly applied an
inflated A-squared-star statistic; the uninflated A-squared statistic is
now used, restoring correct rejection rates. Markov check results
computed with earlier betas should be re-run.

29. Fixed several issues in the Basis Function (BF-BIC) score and BF-LRT
test: chain-rule conditioning has been restored so that the score is
equivalent across Markov-equivalent DAGs; the BF-LRT wrapper has been
rerouted to a Wilks block test (with the old trace-averaged LRT
deprecated); block-size truncation has been removed from the Wilks test;
basis orthonormalization now uses rank-revealing modified Gram-Schmidt
instead of QR decomposition; and effective sample size now persists
correctly across row-subset changes.

30. Fixed bugs in the nonlinearity diagnostic tests: regressions were fit
without an intercept on uncentered data, and one test ignored its seed.
The additive-vs-RFF cross-validation test has been redesigned with
nested model comparisons, GCV-tuned ridge penalties, and signed-rank
inference, substantially improving power while retaining correct size.
The interface panel now includes a "Notes..." dialog with full
interpretation guidance, and per-test tooltips have been expanded to
cover the RESET, CV, Moment, Additive, and Additivity (Parents) tests.

31. Switched the wild-bootstrap omnibus statistic to max-|T|, which
retains power under sparse alternatives where sum-type statistics lose
power as the number of tested facts grows; also enforced all-continuous
dataset requirements for the wild bootstrap checks. Dependence-aware
wild bootstrap-t methods (cluster and kernel) have since been added to
`WildBootstrapMarkovCheck` to calibrate under row dependence, with a
`DependentWildBootstrapUsage` example harness.

32. Fixed possible thread-collision issues in the Fisher Z test when used
in parallel searches, and fixed a delegation bug in the caching
independence test wrapper so base-test properties (alpha, sample size,
covariance, data) are exposed correctly and the cache stays consistent
when alpha changes.

33. Added a warning when BOSS reaches its maximum iteration limit, and
ensured thread pools are shut down properly. The warning is now issued
only when score-improving moves remain at the iteration cap, and
`PermutationSearch` skips empty tiers, avoiding both wasted computation
and spurious warnings.

34. Fixed a GRaSP blind spot in handling tiered background knowledge, and
expanded Knowledge validation to handle undirected edges, with stricter
knowledge-consistency checks in Vertex Repair.

35. Replaced permutation-based Gamma p-value estimation in KCI and FF-CI
with analytic moment-matching approaches, improving speed and
reproducibility.

36. Guarded Markov check statistics against invalid alpha thresholds;
dependency fractions and binomial p-values now return NaN rather than
misleading values when the threshold is unusable. The Markov Checker
also handles undefined p-values more robustly, counting test verdicts
accurately even when calibrated p-values are unavailable.

37. Fixed the data loader to treat columns containing non-numeric values
as discrete, preventing downstream parsing errors.

38. Migrated JSON handling from com.fasterxml.jackson to the tools.jackson
library across all modules.

39. The Save Session dialog now defaults to the session name when
available, with improved overwrite handling.

40. Capped Anderson-Darling p-values for extreme statistics. Very large
A-squared values (≥ 10) previously produced p-value overflow; a hard
floor has been introduced, aligned with R's `nortest::ad.test`, in
`AndersonDarlingTest`, `GeneralAndersonDarlingTest`, and
`MultiGeneralAndersonDarlingTest`. Regression tests check p-value
continuity and correct handling of strongly non-Gaussian data at large
n. This is a second calibration correction to the Anderson-Darling path
and, like item 28, invalidates earlier results computed at the extremes.

41. Fixed thread safety and degrees of freedom in the Conditional
Gaussian likelihood. `ConditionalGaussianLikelihood` and
`IndTestConditionalGaussianLrt` previously carried mutable state via
`setRows`, which could be corrupted in parallel searches; row support is
now passed explicitly. A new `getLikelihoodRatio` method computes nested
likelihood-ratio statistics on a common support, which is required for
correct LRT calibration under pruning and discrete-target
configurations, and degrees-of-freedom calculation has been refined for
sparse-table edge cases. Calibration and score harnesses
(`CgCalibrationHarness`, `CgScoreHarness`) were added to validate the
behavior across scenarios including rare-parent false attachment,
true-parent detection, and integer-valued targets under bootstrap
resampling.

42. Enforced consistent background knowledge semantics in FCI: removed
the forbidden-edge veto on collider arrowheads, ensured tier knowledge is
applied regardless of the selection-bias flag, and restricted
possible-D-SEP conditioning to knowledge-admissible sets, with
regression tests.

43. Guarded collider orientation in `GfciOld`, enforcing the
unshieldedness precondition per the published R0' rule, with explicit
safeguards and invariant logging. Possible-D-SEP handling in
`StarFciGuaranteePag` was likewise clarified so that gated and ungated
paths behave consistently.

44. Fixed a stall in BFCI arising from `ApplyFinalFciRules` using the
true PAG as the R4 reference, which produced different orientations than
using the graph itself to find a separating set. The user is now
prompted to select an oracle graph, with reference-graph support and
m-separation queries in R4.

45. Optimized Vertex Repair. Baseline computations are memoized in a
`BaselineBundle` keyed by a `graphVersion`, an affected-only
invalidation mode recomputes only candidates touched by the last edit,
and graph-level MAG preparation avoids redundant legality checks and
conversions per vertex. A `VertexRepairSpeedBenchmark` compares full and
affected-only invalidation and confirms that fixed-point convergence
quality is unchanged.

46. Corrected graph handling in Vertex Repair: selection bias is now
excluded (biased inputs are rejected and selection-only edge types
disallowed for MAG and PAG), PAG candidates are canonicalized
consistently with CPDAG handling, and knowledge-compelled orientations
are restored during PAG refinement using FCI-based orientation logic.
The default repair strategy has changed from `LOCAL_SWEEP` to
`GLOBAL_QUEUE` to align with the memoization-based features.

47. Generalized seed selection for Vertex Repair. Seed handling was
previously specific to PcAR; it now uses search-agnostic Markov audit
seeds via a new `MarkovAuditUtils` providing FDR-controlled
(Benjamini-Hochberg) failure detection, implicated-vertex derivation,
and seed stamping. This makes targeted repair available for any input
graph, with on-demand audits from the interface.

48. Restored knowledge-compelled orientations in CPDAG canonicalization
via a new `applyKnowledgeOrientations`, addressing prior
under-orientation of knowledge-consistent CPDAGs.

49. Fixed knowledge propagation and lagging logic in `ImagesFges`, and
added a `TIME_LAG_REPLICATING_GRAPH` parameter; lagged graph layout logic
was corrected at the same time. Time-lag-replicating graph support was
also extended to `StarFci` and `StarFciGuaranteePag`, with improved edge
mirroring in `ReplicatingGraph`.

50. Refined the serial dependence check to distinguish periodic
dependence from AR(1) approximations, with corrected messages and
values, and tests covering both cases.

51. Completed missing-data policy enforcement. Phases 2 and 3 extend
`MissingDataUtils.gate` across the remaining tests and scores, enforce
the "testwise" policy where required, route the Poisson Prior Test
through the EM covariance path, set native policies for discrete and
CG-BIC scores, and add AD-tree handling under missingness, with
comprehensive test coverage of the explicit-policy contract.

52. Sped up chi-squared CDF computation by replacing repeated
`ChiSquaredDistribution` instantiation with a concurrent cache, which
materially affects independence and likelihood-ratio tests in large
searches.

53. Determined bootstrapping capability by inheritance from
`AbstractBootstrapAlgorithm` rather than by the `@Bootstrapping`
annotation, correcting inconsistent parameter display across algorithms;
`Images` and `ImagesFges` now extend `AbstractMultiBootstrapAlgorithm`.

54. Fixed a determinism hazard in the adjacency phase of `Fas` by
declining contaminated separating sets, tracking blocked deletions, and
reporting them diagnostically. `PcAR` gained tiered recovery modes,
Markov audit integration, corroboration-based rescues, and a
discriminating test-based odds estimator.

55. Fixed image loading in the session workbench: `ImageUtils` now
decodes and caches synchronously rather than asynchronously, correcting
icon rendering on interrupted threads, and `SessionEditorNode` respects
the Swing event dispatch thread.

56. Fixed stuck parameter popup menus by introducing
`resolveModelClassQuietly` and `hasEditableParameters`, so that a model
whose class cannot be resolved no longer leaves a popup open.

57. Restricted old-model binding in constructor arguments to the exact
class, preventing unintended reflection matches from affecting node
behavior.

58. Guarded covariance-backed test selection in the interface.
`IndependenceFactsDslEditor` now uses `safeGetEvaluatorFromSelection`
and filters models that require row data or block specs, and
`VertexCheckEditor`, `VertexRepairSearch`, and `VertexCheckIndTestModel`
skip invalid row assignments so that covariance-backed tests no longer
produce NaN outputs or `ClassCastException`.

59. Fixed the target graph name assignment in
`EdgewiseComparisonParamsEditor`, which used `getString` where `set` was
required.

60. Ensured symmetry in correlation matrix calculations and removed
redundant row/column index checks.

61. Synchronized algorithm parameter fields via `ParameterFieldSync` so
that dependent fields update consistently.

62. Updated several parameter defaults in the documentation and code:
`faskLeftRightRule` to 2, `twoCycleAlpha` to 0.05, `applyR1` to false,
`excludeSelectionBias` to true, and `randomSelectionSize` to 0 with a
lower bound of 0.

63. Corrected the `CdnodPag` annotation to allow latent common causes
rather than forbidding them.

64. Renamed the CPW algorithm to **Cyclic Pairwise** and revised its
documentation and Javadoc to clarify PAG-based interpretation of cyclic
graphs.

65. Refactored `DataSubsetModel` and `DataSubsetEditor` around a
centralized `DataSubsetter` for row parsing, sampling, and subsetting,
with improved spec-based subset propagation and validation for legacy
subsets.

66. Improved tooltip behavior and error reporting: tooltip display timing
was adjusted, exception and edge tooltips now report errors usefully,
parameter tooltips were refactored, and edge gloss descriptions were
added.

67. Added keyboard navigation and clearer window titles. An
`ArrowKeyNavigation` utility provides consistent arrow-key navigation in
tabbed panes and combo boxes across editors, and a `DataWindowTitles`
utility gives tool windows titles that name the associated dataset,
which matters in multi-dataset sessions.

68. Updated the manual with descriptions, parameters, and references for
algorithms and tests added since the last release (including BFCI, GMAS,
Mimbuild, BE-GCM, and CORD), with improved naming consistency and
expanded documentation of statistical tests and scores. Javadoc coverage
was expanded across new and recently modified classes, with particular
attention to constructors, threading behavior, and parameter semantics.

69. Reordered the Tools menu items in `DataEditor` and
`SimulationEditor` for more logical grouping, and moved the "Settings as
Text..." and "Paste Settings..." buttons to their own row in
`ParameterTab`.

70. Fixed a long-standing bug in `RandomUtil.nextGaussian(mean, sd)`.
Since an April 2026 refactor, the two-argument form had been returning
an unscaled standard normal draw, silently ignoring both the mean and
the standard deviation. This affected subject intercepts in the
Observational Study simulation, error draws in `StandardizedSemIm`,
`SemIm.simulateDataRecursive` and `simulateTimeSeries`,
`LargeScaleSimulation` shocks, `LinearFisherModel`, `GpSemSimulation`,
and the `util.dist` distribution classes. The default SEM simulation
path (the reduced form via Cholesky) was unaffected because it draws
standard normals and scales afterward. Simulations run through the
affected paths since April had larger-than-declared noise, so results
that depended on the declared scale should be re-run. Relatedly, the
subject shift standard deviation in the Observational Study panel
simulation is now exposed as an `osPanelSubjectShiftSd` parameter
(default 0.5) rather than being hardcoded.

71. Cleaned up the SEM Estimator editor and fixed propagation error
dialogs. Fixes include a dead Report button, a broken node edit dialog,
a `setValueAt` index bug affecting models with fixed parameters, a
consolidated bottom control bar with contextual enabling of the Score
and Restarts controls, preservation of view state across re-estimation,
an aligned monospaced report, and a semantic-rank default sort on the
parameter Type column. Separately, downstream session propagation
failures that previously produced blank or hanging dialogs are now
routed through EDT-safe error dialogs that report the actual error.

72. Fixed missing-value handling in scatter plots and Q-Q plots. Rows
with missing x or y values are now excluded from plotted points, the
displayed correlation is computed from the same complete pairs as the
points, and Q-Q plot construction was rewritten to compute quantile
positions over the non-missing count only, replacing a quadratic sort
and a recursive quantile search.

73. Fixed interaction bugs across the Bayes editors. Click-to-select
now works in all Bayes wizards (selection is gated separately from
structural mutations in the shared workbench), panel-stacking and
model-bar visibility bugs were fixed, informational text areas are now
read-only, and deleting a cell in an otherwise complete probability row
immediately fills it with the complement of the remaining cells,
clamped at zero for rounding.

74. Fixed `osTypePropContextDiscrete` to select a fixed count of
discrete context variables via seeded sampling, matching the
discrete-system convention, rather than flipping a per-variable coin
that could produce fully continuous data at moderate proportions.

75. Sped up Vertex Repair with two-phase PAG scoring and added a live
repair display. Candidate edits are now screened using only the cheap
MAG-side half of canonicalization, with full certification (PAG
conversion, knowledge refinement, and legality checking) performed only
when a candidate is actually committed; a canonicalization memo caches
results across sweeps. The Show Graph window in the Vertex Checker now
updates live as repair edits are applied, with coalesced,
EDT-safe rendering and the source layout preserved. Along the way,
repair events now hand listeners a defensive copy of the working graph,
and a duplicated undo-history entry was removed.

76. Fixed six issues in the IOD algorithm (`FciIod`): the algorithm
annotation incorrectly forbade latent common causes; the comparison
graph was the raw DAG rather than the true PAG; pairs of variables
never jointly measured in any dataset received confident bidirected
orientations, which are now reset to circle endpoints; time-lag
knowledge is now merged across all datasets rather than taken from the
last; a null test guard was added to `getParameters`; and `IndTestIod`
no longer reports NaN as its score and now logs when verbose.