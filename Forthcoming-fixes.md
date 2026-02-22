## New fixes

Interim up-to-date beta versions of the Tetrad launch JAR with the updates listed below can be downloaded using this link in **py-tetrad**:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click the link above and then click the button with the downward-pointing arrow in the upper-right corner of the page. This will save a file called **tetrad-current.jar**, which is a launchable Tetrad interface JAR. You may rename this file if you wish to distinguish versions.

---

This release transforms Tetrad’s nonlinear and mixed-data workflow by introducing orthogonal polynomial (Legendre) and random Fourier feature (RFF) modeling frameworks with heavy-tailed likelihoods, alongside strengthened diagnostics and exact discrete inference.

## New features

1. Renamed and unified FF tests and scores (formerly KFF).

The previously named KFF tests and scores have been renamed to FF (Fourier Features) tests and scores to better reflect their underlying methodology. Naming, defaults, and parameterization have been unified across tests and scores, improving clarity and consistency in hybrid workflows.

2. Added FFCI conditional independence test.

A new fast, general conditional independence test, FFCI, has been added. FFCI uses random Fourier feature approximations to perform nonlinear conditional independence testing efficiently and is designed to scale to moderate and large sample sizes.

3. Added FFML score.

A new nonlinear likelihood-based score, FFML (Fourier Features – Maximum Likelihood), has been added. FFML approximates Gaussian-process marginal likelihood using random Fourier features and scales well to larger datasets. A slower full-Gram-matrix version remains available as KML (Kernel Maximum Likelihood). These scores are optimizations of the Gaussian-process score introduced in Huang, Zhang, Schölkopf, and Zhang (2018).

4. Added mixed versions of FFCI and FFML.

Mixed-data variants of both the FFCI test and the FFML score have been added to support datasets containing both continuous and discrete variables. Discrete variables are handled natively through appropriate feature encodings, allowing nonlinear causal discovery to be applied directly to mixed datasets.

5. General BIC scores exposed for additive noise models.

The general BIC scores KCV-BIC (full-Gram-matrix, slower) and RFF-BIC (Fourier feature approximation, faster) remain available for users who wish to orient all edges in a DAG under additive noise assumptions. These scores are intended for DAG-search methods (not FGES) and are useful when full orientation is desired rather than a CPDAG.

6. Improved PC-Max performance and robustness.

PC-Max has been substantially improved when used with FF-CI, often matching or exceeding the performance of score-based methods in simulation for moderate-density nonlinear models, while remaining fast.

7. Added cycle-prevention checks during collider orientation.

PC now explicitly forbids collider orientations that would introduce directed cycles, improving correctness and stability in finite-sample settings.

8. Expanded MAX-P collider orientation options.

MAX-P collider orientation now supports global and depth-stratified variants, improved tie handling, and optional logging for diagnostics.

9. New tool for detecting nonlinear and additive relationships.

A new analysis tool has been added to the Tools menu of the Data box, allowing users to detect nonlinear and additive relationships directly from data. This tool is intended to help users choose appropriate causal discovery algorithms.

10. Added Vertex Checker and Local Model Repair for Markov diagnostics.

A new Vertex Checker tool has been added for diagnosing local violations of the Markov property in an estimated graph. For each vertex, the tool evaluates whether the conditional independencies implied by the graph (given its Markov blanket) are supported by the data, using a selected conditional independence test. The resulting p-values are aggregated into per-vertex diagnostics, allowing users to identify specific variables where the model appears mis-specified.

This tool extends the global Markov checking framework by localizing discrepancies to individual vertices, enabling targeted model evaluation rather than only model-wide assessment. In addition to reporting vertex-level and model-wide uniformity statistics, the tool includes a model repair option, which explores nearby graphs (via single-edge edits) and ranks candidate modifications according to improvements in vertex-level and overall Markov fit. This allows users to investigate where structural adjustments may improve statistical consistency with the data.

The Vertex Checker and repair workflow are intended as diagnostic and model-comparison tools rather than standalone search algorithms, supporting principled refinement and comparison of competing models for the same dataset.

The Vertex Checker transforms Markov checking from a global goodness-of-fit statistic into a localized model-debugging framework, helping users identify which parts of a model are statistically inconsistent with the data and how nearby models may improve fit.

11. Added Trained DAG Simulator (mixed data).

A new Trained DAG Simulator has been added to the Simulation box. The simulator learns variable-wise mechanisms from a supplied dataset (supporting mixed continuous and discrete variables) and generates new synthetic datasets by simulating forward along a supplied DAG.

12. Added Minimax t-RFF CI Test.

A new robust conditional independence test, Minimax t-RFF, has been added. The test models nonlinear relationships using random Fourier feature representations and evaluates conditional dependence via heavy-tailed regression residuals. A minimax aggregation principle guards against heterogeneous effects and local violations of modeling assumptions. Compared to the earlier stratified minimax CI test (now deprecated due to low power), Minimax t-RFF substantially improves sensitivity while retaining robustness to nonlinearity, heavy tails, and mixed variable types.

13. Added Minimax Legendre BIC Score (replacing BF Blocks / BF LRT BIC).

A new nonlinear BIC-style score, Minimax Legendre BIC, has been added and replaces the earlier BF Blocks and BF LRT BIC scores. The score represents conditional response functions using an orthogonal Legendre polynomial basis, enabling stable estimation of nonlinear effects while preserving good numerical conditioning. Interaction terms between parents are optionally included, improving performance in settings with multiplicative or synergistic relationships.

Model fitting uses a robust, heavy-tailed likelihood and a worst-case (minimax) aggregation principle to guard against heterogeneity and local model misspecification. This score is well suited for nonlinear mixed-data causal discovery and provides a principled alternative to kernel-based likelihood scores.

14. Added Minimax t-RFF BIC Score.

A complementary nonlinear score, Minimax t-RFF BIC, has been added. This score represents conditional response functions using random Fourier feature (RFF) expansions, combined with a heavy-tailed (Student-t) likelihood and a minimax aggregation strategy. It scales well to larger datasets and, in many cases, competes in accuracy with FF-ML. Empirically, FF-ML often performs better in smaller-sample regimes, while Minimax t-RFF BIC provides a robust alternative under heterogeneous noise and nonlinear interactions.

15. Added Minimax Legendre LR Test.

A likelihood-ratio–based conditional independence test corresponding to the Minimax Legendre BIC score has been added. The Minimax Legendre LR Test models conditional relationships using orthogonal Legendre polynomial expansions (with optional interaction terms) and evaluates nested models via a likelihood ratio statistic under a robust heavy-tailed likelihood. This test is particularly effective when nonlinear structure is smooth and well approximated by low-degree orthogonal polynomial expansions.

16. Added GCM CI Test.

GCM (Generalized Covariance Measure) tests conditional independence by first fitting flexible regressions for X given Z and for Y given Z, then forming residuals rX and rY. Under X ⟂ Y | Z, the residuals should be mean-independent, so GCM uses a simple dependence measure like the average of rX·rY and standardizes it to get a test statistic. In practice it is powerful when the regressions remove most Z-structure, and its runtime is dominated by the two regression fits rather than any n×n kernel operations.

17. Added a new text-based Bayes Updater interface, replacing the old ones.

The old interface was a bit hard to use and not LLM-friendly; this gives a tool that allows for text-based input for all parameters and gives a table with updated marginals, with a button to display detailed results for selected lines.

18. Added an experimental tool for calculating doubly robust average treatment effects (ATEs).

This may not stay in the interface, but we are testing it out. It's in the Regression box and takes a mixed data set and a graph (DAG, CPDAG, PAG) as input. Treatment and outcome variables can be specified. The treatments all need to be binary; a tool is provided to binarize selected columns for use as treatments.

19. Unified mixed-data nonlinear causal discovery workflow.

Nonlinear tests, scores, simulation, and ATE estimation now consistently support mixed continuous and discrete data across the interface.

20. Added DAG Factorization Comparison tool.

A new visualization tool has been added for assessing how well a DAG-based factorized decoding recovers the marginal structure of a dataset. The tool takes a dataset and a DAG as input and displays two synchronized plot matrices: the original data on the left, and an encoded–decoded reconstruction on the right, where the decode step is factorized according to the supplied DAG. A shared controller keeps the same variable pair and plot type in view across both panels, making it easy to visually compare recovered scatterplots and marginal histograms.

21. Added DAG Model Scores panel.

A new model-scoring panel has been added for evaluating a proposed DAG against a dataset using a growing collection of scores and fit metrics. The panel takes a dataset and a DAG as input and reports a table of metrics such as linear-Gaussian SEM fit measures (e.g., BIC, χ², CFI, Model P-value, RMSEA) alongside general nonlinear/mixed-data scores (e.g., FF-ML, Legendre BIC, Minimax t-RFF BIC) and distributional discrepancy measures (e.g., MMD²). This provides a single place to compare multiple notions of model fit and will expand as additional metrics are added.

22. Experimental integration of causal-learn CI tests (Python bridge).

An experimental integration has been developed allowing Tetrad to call selected conditional independence tests from the Python causal-learn library (currently KCI). This enables users to compare Tetrad’s native CI tests with widely used kernel-based implementations from the Python ecosystem.

The integration is designed to use a user-specified Python virtual environment (venv) containing causal-learn and its dependencies. Documentation has been added describing how to configure such an environment. Future updates will simplify setup by allowing users to specify the venv path directly within Tetrad and by bundling the required Python bridge scripts with the Tetrad distribution.

This integration is currently experimental and available primarily for advanced users. Additional methods from causal-learn (e.g., RFCI) may be exposed in future updates.

23. Experimental: causal-learn KCI (Python bridge).

Tetrad can optionally call the Kernel-based Conditional Independence (KCI) test from the Python causal-learn library via a lightweight subprocess bridge. This enables users to run causal-learn’s kernel-based CI implementation directly within Tetrad’s search algorithms (e.g., PC and PC-Max), facilitating cross-ecosystem comparisons and expanded nonlinear testing options.

The integration uses a user-specified Python executable (typically from a virtual environment containing causal-learn and its dependencies). By default, Tetrad uses a bundled server script included with the distribution; advanced users may optionally override this with a custom script path. Detailed setup instructions for configuring the required Python virtual environment are available here:

https://github.com/cmu-phil/tetrad/wiki/Setup-for-CL-KCI-in-Tetrad

This feature is currently experimental and intended primarily for advanced users. Early empirical results have been encouraging, particularly in nonlinear settings. Future updates may streamline configuration further and expose additional causal-learn methods (e.g., RFCI) through the same interface.

---

## Bug fixes and technical improvements

1. Unified independence testing and p-value caching for vertex diagnostics.

Independence testing, result caching, and p-value caching used by the Vertex Checker and Vertex Repair tools have been consolidated into a single shared component. This eliminates redundant evaluations, improves performance, and ensures consistent p-values across diagnostics and repair workflows.

2. Improved consistency of Markov and vertex-level diagnostics.

Model-wide Markov p-values and per-vertex diagnostic p-values are now computed from the same cached independence facts, eliminating inconsistencies where identical models previously reported different p-values in different panels.

3. Locality-based speedups for Vertex Repair.

Vertex Repair now avoids recomputing implied independences for vertices unaffected by a candidate single-edge edit. Cached results are reused where possible, leading to substantial speed improvements for moderate-size graphs.

4. Improved ranking and filtering of Vertex Repair candidates.

The Vertex Repair results table now allows filtering of candidate repairs by a minimum model-wide Markov p-value and consistently ranks remaining candidates by better Markov fit, then by sparsity, with simple tie-breakers. Only single-edge edits are considered.

5. FF-CI p-value approximation options fixed and clarified.

A bug was fixed where the FF-CI p-value approximation option was not being passed correctly. Davies–Imhof, saddlepoint, and permutation-based approximations are now handled correctly, with Davies–Imhof the default.

6. Improved defaults for FF-ML bandwidth estimation.

The default number of rows used for estimating mean bandwidth in FF-ML was increased, improving stability and empirical performance on smaller datasets.

7. Fixed a BOSS non-termination bug under background knowledge.

A bug was fixed where BOSS could fail to terminate on certain nonlinear problems when background knowledge was present. Iterative mutations are now required to improve the score beyond machine precision.

8. Fixed a concurrency bug in RCIT p-value handling.

RCIT previously stored p-values in a shared class-level field, which could lead to incorrect results in concurrent or parallel searches. This has been corrected.

9. GridSearch reliability improvements for general tests and scores.

Multiple bugs were fixed in the GridSearch tool to ensure reliable use of general conditional independence tests and nonlinear scores.

10. Standardization added to additive noise simulator.

The additive noise simulator now standardizes data internally so that scale-related parameters behave consistently with the general noise simulator.

11. Required knowledge handling fixed for PC.

A recent rewrite omitted logic for enforcing required background knowledge during edge orientation; this has now been restored. The Meek rules implementation has been hardened to ensure required orientations are never reversed or lost.

12. Fixed the Junction Tree and Row Summing Exact updaters so that they give the same results.

Some discrepancies between the two implementations had come up; this fixes that, so that the only choice point is speed for large graphs, where Junction Tree should win.

13. Improved numerical stability of BOSS under background knowledge.

Score-improvement thresholds now require improvement beyond machine precision to prevent oscillatory mutations and non-termination. This fixes a bug in the use of required knowledge for BOSS.
