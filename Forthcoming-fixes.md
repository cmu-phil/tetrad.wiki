# Updates for Version 7.6.11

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
workflow, introducing orthogonal polynomial (Legendre) and random
Fourier feature (RFF) modeling frameworks with heavy-tailed likelihoods,
alongside strengthened diagnostics, improved simulation tools, exact
discrete inference improvements, and a new dark-mode--compatible
interface. In addition, all identified bugs in the Tetrad interface
have been fixed and the py-tetrad Python wrapper updated to the latest 
version.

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
-   nonlinear and mixed-data scores such as **FF-ML**, **Legendre BIC**,
    and **Minimax t-RFF BIC**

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

## 15. Added Legendre BIC Score.

A new nonlinear BIC-style score, **Legendre BIC**, replaces the
earlier BF Blocks and BF LRT BIC scores.

The score represents conditional response functions using an orthogonal
Legendre polynomial basis, enabling stable estimation of nonlinear
effects while preserving good numerical conditioning. Interaction terms
between parents are optionally included.

Model fitting uses a robust heavy-tailed likelihood and a minimax
aggregation principle to guard against heterogeneity and local
misspecification.

------------------------------------------------------------------------

## 16. Added TRFF BIC Score.

A complementary nonlinear score, **TRFF BIC**, represents
conditional response functions using random Fourier feature expansions
combined with a heavy-tailed likelihood and minimax aggregation.

It scales well to larger datasets and often performs competitively with
FF-ML.

------------------------------------------------------------------------

## 17. Added Legendre LR Test.

A likelihood-ratio conditional independence test corresponding to the
Minimax Legendre BIC score has been added. The test models conditional
relationships using orthogonal Legendre polynomial expansions and
evaluates nested models under a robust heavy-tailed likelihood.

------------------------------------------------------------------------

## 18. Added GCM CI Test.

The **Generalized Covariance Measure (GCM)** test fits regressions for
X\|Z and Y\|Z, computes residuals, and tests independence between
residuals. The method is computationally efficient because its runtime
is dominated by the regression fits rather than kernel operations.

------------------------------------------------------------------------

## 19. Added a new text-based Bayes Updater interface.

The previous interface has been replaced with a simpler text-based
interface designed to be easier to use and more compatible with
LLM-based workflows.

------------------------------------------------------------------------

## 20. Added experimental doubly robust ATE tool.

An experimental tool for computing **doubly robust average treatment
effects (ATEs)** has been added in the Regression box.

------------------------------------------------------------------------

## 21. Unified mixed-data nonlinear causal discovery workflow.

Nonlinear tests, scores, simulation, and ATE estimation now consistently
support **mixed continuous and discrete datasets** across the interface.

------------------------------------------------------------------------

## 22. Experimental: causal-learn KCI integration via Python bridge.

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

## 23. Added Trek-MIMIC latent structure discovery algorithm.

**Trek-MIMIC** has been added to the search interface as a new latent
structure discovery algorithm targeting Multiple Indicators Multiple
Causes (MIMIC) models. Trek-MIMIC assumes linearity and uses rank-based
tests to identify clusters of indicators sharing a common latent cause,
recover measured input variables that drive those latents, and orient
and prune the latent-latent structure. Parameters controlling latent
subset size, higher-rank expansion, and orient-and-prune behavior are
configurable from the interface.

------------------------------------------------------------------------

## 24. Added Random MIMIC graph generator.

A new **Random MIMIC** graph generator has been added for simulation
and benchmarking of MIMIC-style models. Each group in the generated
graph has a single latent factor with private measured cause nodes
(parents of the latent) and measured indicator nodes (children of the
latent). A random meta-DAG is built over the latents, with optional
shared measured parents wired across pairs of latents and optional
impurities including cross-loadings, directed edges among measured
nodes, and bidirected associations.

## 25. Added DAO simulation.

A linear simulation type that avoid VAR-Sortability issues.
https://arxiv.org/pdf/2405.13100

## 26. Added efficient compositional graphoid singleton closure.

A new method has been added to GraphoidAxioms for efficiently computing singleton
conditional independencies implied by the compositional graphoid axiom. The method
runs efficiently and correctly recovers the additional CIs found by the All Subsets
option in the Markov Checker.

------------------------------------------------------------------------

## 27. Added a comprehensive missing-data handling framework.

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
documented in the parameter manual.

------------------------------------------------------------------------

## 28. Added a pre-search Data Audit tool.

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

## 29. Added Wild Bootstrap Markov checking.

A new **wild-bootstrap Markov check** provides joint calibration of the
dependencies tested by the Markov Checker using omnibus statistics with
per-observation bootstrap weights. Uniformity testing in the Markov and
Vertex checkers can now be performed in KS, AD, or WB modes, and wild
bootstrap p-values are available in the Vertex Checker and Vertex
Repair tools. A new **MarkovCheckFdrCutoffP** statistic reports the FDR
cutoff p-value, displayed in the interface.

------------------------------------------------------------------------

## 30. Added a modular parameter-sweep and stability-selection framework.

**ParameterSweep** and **StARS** have been refactored around a new
**SweepResult** abstraction for modular parameter tuning with adjacency
instability metrics, and **StabilitySelection** has been updated
accordingly. Sweeps are now seed-reproducible.

------------------------------------------------------------------------

## 31. Major FCIT overhaul.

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

## 32. Added FCIT-ZM and FCIT-SL variants.

Two new FCIT variants have been added: **FCIT-ZM**, which routes
commits through MAG legality gates (with configurable PAG/MAG commit
routes) and tracks interim PAGs during search, and **FCIT-SL**, a
Step-Lemma-guided representative search with closure-cover and
class-walk candidate generation. Both are aimed at improving the
soundness of PAG output under latent confounding.

------------------------------------------------------------------------

## 33. Improved *-FCI legality gating and determinism.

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

## 34. Preserved background-knowledge orientations in *-FCI PAGs.

A new **StarFciKeepKnowledgeOrientations** base class ensures that
orientations induced by background knowledge (e.g., tiers) are
preserved in the output PAGs of GFCI, SP-FCI, FCIT, FCIT-SL, and
FCIT-ZM, while maintaining legality checks. This addresses cases where
knowledge-induced orientations were previously lost or overridden
during final orientation.

------------------------------------------------------------------------

## 35. Added ICD algorithm.

The **ICD (Iterative Causal Discovery)** algorithm has been added to
the search interface for learning PAGs in the presence of latent
confounders.

------------------------------------------------------------------------

## 36. Added CORD conditional independence test.

A new conditional independence test, **CORD**, has been ported from its
Python reference implementation. The current engine supports m-fold
rotation, repeated cross-fitting, adaptive variance flooring,
GLS-weighted mean and max statistics, and a refined calibration method.

------------------------------------------------------------------------

## 37. Added new RCIT implementation.

A new implementation of the **Randomized Conditional Independence Test
(RCIT)** has been added, with feature-based kernel approximations and
configurable hyperparameters, replacing the previously deprecated
version.

------------------------------------------------------------------------

## 38. Added per-edge prior support.

New **EdgePriors**, **EdgePriorScore**, and **EdgePriorTest** classes
allow per-edge priors on adjacency presence to be combined with
existing scores and tests. Priors can be constructed from annotations
or log-odds, restricted to variable subsets, and anchored at a chosen
significance level. A Python-friendly **EdgePriorFacade** supports use
from py-tetrad, and a worked usage example is included.

------------------------------------------------------------------------

## 39. Added experimental BOSS-Top-K and PC-AR algorithms.

**BossTopK** returns a top-k pool of Best Order Score Search results
with CPDAG de-duplication, split-threshold options, and optional
cross-branch pooling. **PcAr** is an adjacency-rescue variant of PC
with tier-1 clash detection (CPC-ambiguous and bidirected clashes) and
posterior-odds-based recovery options. Both are marked experimental.

------------------------------------------------------------------------

## 40. Added CD-NOD-BOSS wrapper.

A **CdnodBoss** wrapper has been added for the CD-NOD-BOSS algorithm,
using BOSS for backbone handling with constraint-based collider
orientation, and supporting sepset logic, collider styles, and context
exclusions.

------------------------------------------------------------------------

## 41. Improved adjustment and effect estimation.

**RecursiveAdjustment** and path amenability logic have been revised to
align strictly with Perkovic et al. (JMLR 2018), including visibility
checks for MAGs, with comprehensive unit tests over DAG, MAG, and PAG
scenarios. The doubly robust ATE estimator now skips degenerate
bootstrap resamples, handles non-finite estimates, and uses ridge
regression with configurable regularization.

------------------------------------------------------------------------

## 42. Extended KML score to mixed parents.

The Kernel Marginal Likelihood (KML) score now supports mixed
continuous and discrete parents via a product-kernel approach with a
configurable categorical kernel parameter.

------------------------------------------------------------------------

## 43. Added undo/redo and live text editing in the Graph editor.

The Graph editor now supports undo/redo with full state management, and
a text editor mode supports live graph updates.

------------------------------------------------------------------------

## 44. Added new data transforms.

New data transforms include per-variable logarithmic transformations
(with safe offset computation and round-trip consistency), a **Thin
Rows** transform for thinning rows by interval and offset (useful for
serially dependent data), and a source-column option in **Concatenate
Datasets** recording concatenation provenance.

------------------------------------------------------------------------

## 45. Added new graph comparison statistics.

**AncestorPrecision** and **AncestorRecall** have been added to the
graph comparison statistics, along with a statistic for bidirected
edges corresponding to an existing latent common cause.

------------------------------------------------------------------------

## 46. Improved data-selection and table interactions.

The data subsetter now starts with all variables in the Selected list
(so subsetting is a one-step removal) and provides Sort/Restore acting
on both lists. Table copying across the interface now handles empty
selections properly, uses platform shortcut conventions (Command on
macOS, Control elsewhere), and offers "Select All Cells" menu options.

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
interpretation guidance.

31. Withdrew the Legendre BIC score and Legendre LR test from the search
interface after real-data evaluation showed them clearly inferior to
alternative nonlinear scores and tests; the implementations are
retained in the codebase. (Note that items 15 and 17 under New Features
above no longer apply to the current beta.)

32. Switched the wild-bootstrap omnibus statistic to max-|T|, which
retains power under sparse alternatives where sum-type statistics lose
power as the number of tested facts grows; also enforced all-continuous
dataset requirements for the wild bootstrap checks.

33. Fixed possible thread-collision issues in the Fisher Z test when used
in parallel searches, and fixed a delegation bug in the caching
independence test wrapper so base-test properties (alpha, sample size,
covariance, data) are exposed correctly and the cache stays consistent
when alpha changes.

34. Added a warning when BOSS reaches its maximum iteration limit, and
ensured thread pools are shut down properly.

35. Fixed a GRaSP blind spot in handling tiered background knowledge, and
expanded Knowledge validation to handle undirected edges, with stricter
knowledge-consistency checks in Vertex Repair.

36. Replaced permutation-based Gamma p-value estimation in KCI and FF-CI
with analytic moment-matching approaches, improving speed and
reproducibility.

37. Guarded Markov check statistics against invalid alpha thresholds;
dependency fractions and binomial p-values now return NaN rather than
misleading values when the threshold is unusable.

38. Fixed the data loader to treat columns containing non-numeric values
as discrete, preventing downstream parsing errors.

39. Migrated JSON handling from com.fasterxml.jackson to the tools.jackson
library across all modules.

40. The Save Session dialog now defaults to the session name when
available, with improved overwrite handling.
