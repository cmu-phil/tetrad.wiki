## New fixes

Interim up-to-date beta versions of the Tetrad launch JAR with the updates listed below can be downloaded using this link in **py-tetrad**:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click the link above and then click the button with the downward-pointing arrow in the upper-right corner of the page. This will save a file called **`tetrad-current.jar`**, which is a launchable Tetrad interface JAR. You may rename this file if you wish to distinguish versions.

---

## New features

1. **Renamed and unified FF tests and scores (formerly KFF).**  
   The previously named *KFF* tests and scores have been renamed to **FF (Fourier Features)** tests and scores to better reflect their underlying methodology. This includes consistent naming and parameterization across tests and scores, improving clarity and alignment within hybrid workflows.

2. **Added FF-CI conditional independence test.**  
   A new fast, general conditional independence test, **FF-CI**, has been added. FF-CI uses random Fourier feature approximations to perform nonlinear conditional independence testing efficiently, providing a well-matched counterpart to the FF-ML score.

3. **Added FF-ML score.**  
   A new nonlinear likelihood-based score, **FF-ML (Fourier Features – Maximum Likelihood)**, has been added. This score approximates Gaussian-process marginal likelihood using random Fourier features and scales well to moderate and large sample sizes. A slower full-Gram-matrix version remains available as **KML (Kernel Maximum Likelihood)**. These scores are optimizations of the Gaussian-process score introduced in Huang, Zhang, Schölkopf, and Zhang (2018).

4. **Added mixed versions of FF-CI and FF-ML.**  
   Mixed-data variants of both the **FF-CI test** and the **FF-ML score** have been added to support datasets containing both continuous and discrete variables. Discrete variables are handled natively through appropriate feature encodings, allowing nonlinear test/score-based causal discovery to be applied directly to mixed datasets without ad-hoc preprocessing.

5. **General BIC scores exposed for additive noise models.**  
   The general BIC scores **KCV-BIC** (full-Gram-matrix, slower) and **RFF-BIC** (Fourier feature approximation, faster) remain available for users who wish to orient *all edges* in a DAG under additive noise assumptions.

    The general BIC scores KCV-BIC (full-Gram-matrix, slower) and RFF-BIC (Fourier feature approximation, faster) remain available for users who wish to orient all edges in a DAG under additive noise assumptions.

    - These scores are intended for DAG-search methods (not FGES).
    - They are useful when full orientation is desired rather than a CPDAG.

6. **Improved PC-Max performance and robustness.**  
   PC-Max has been substantially improved when used with FF-CI, often matching or exceeding the performance of score-based methods in simulation for moderate-density nonlinear models, while remaining fast.

7. **Added cycle-prevention checks during collider orientation.**  
   PC now explicitly forbids collider orientations that would introduce directed cycles, improving correctness and stability in finite-sample settings.

8. **Expanded MAX-P collider orientation options.**  
   MAX-P collider orientation now supports global and depth-stratified variants, improved tie handling, and optional logging for diagnostics.

9. **New tool for detecting nonlinear and additive relationships.**  
   A new analysis tool has been added to the Tools menu of the Data box, allowing users to detect nonlinear and additive relationships directly from data. This tool is intended to help users choose appropriate causal discovery algorithms for their data.

10. **Added Vertex Checker for local Markov diagnostics.**  
    A new **Vertex Checker** tool has been added for diagnosing violations of local Markov properties in an estimated graph. For each vertex, the tool checks whether conditional independencies implied by the graph (given the vertex’s Markov blanket or local neighborhood) are supported by the data, using a selected conditional independence test.
    The Vertex Checker is intended as a model-diagnostic tool, not a search algorithm: it helps identify missing adjacencies, over-aggressive edge removals, or local structural errors by highlighting where the graph asserts independencies that the data do not support. It is particularly useful for evaluating sparse graphs produced by constraint-based or hybrid methods, and for comparing alternative models on real data.

11. **Added “Trained DAG Simulator” (mixed data).**  
    A new **Trained DAG Simulator** has been added to the **Simulation box**.

    A new Trained DAG Simulator has been added to the Simulation box. This simulator:
    - takes a DAG and a dataset containing all variables in the DAG as input,
    - learns variable-wise mechanisms from the data (supporting mixed continuous and discrete variables),
    - and generates new synthetic datasets by simulating forward along the supplied DAG.

    This simulator is intended for evaluating causal discovery methods under realistic mixed-data conditions, by testing whether known structure can be recovered when the data-generating process is consistent with a given DAG.

---

## Bug fixes / Technical improvements

1. **Fixed a concurrency bug in RCIT p-value handling.**  
   A bug was fixed where RCIT stored p-values in a shared class-level field, which could lead to incorrect independence decisions in concurrent or parallel searches.

2. **Improved numerical stability of kernel-based likelihood computations.**  
   Additional numerical safeguards were added to stabilize likelihood and test-statistic calculations.

3. **GridSearch tool fixes for general tests and scores.**  
   Multiple bugs in the GridSearch tool were fixed to allow reliable use of general conditional independence tests and general scores.

4. **Updated defaults and behavior for kernel-based tests.**  
   Default parameterizations and internal handling were revisited to improve robustness and practical performance in nonlinear and non-Gaussian settings.

5. **General improvements to hybrid score/test workflows.**  
   Hybrid workflows combining fast nonlinear tests and scores were refined to ensure consistency between test and score assumptions.
