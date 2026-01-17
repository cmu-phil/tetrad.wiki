## New fixes

Interim up-to-date beta versions of the Tetrad launch JAR with the updates listed below can be downloaded using this link in **py-tetrad**:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click the link above and then click the button with the downward-pointing arrow in the upper-right corner of the page. This will save a file called **`tetrad-current.jar`**, which is a launchable Tetrad interface JAR. You may rename this file if you wish to distinguish versions.

---

## New features

1. **Added KFF-RCIT conditional independence test.**  
   A new fast, general conditional independence test, **KFF-RCIT**, has been added. This test combines the RCIT testing framework with the same Random Fourier Feature kernel approximation used in the KFF-ML score, providing a well-matched test/score pair for hybrid causal discovery algorithms.

2. **Added KFF-ML score.**  
   A new nonlinear likelihood-based score, **KFF-ML (Kernel Fourier Features – Maximum Likelihood)**, has been added. This score approximates Gaussian-process marginal likelihood using random Fourier features and scales well to moderate and large sample sizes. A slower full-Gram-matrix version is also available as KML (Kernel Maximum Likelihood). These are optimizations of the Gaussian-process score introduced in Huang, Zhang, Schölkopf, and Zhang (2018).

3. **General BIC scores exposed for additive noise models.**  
   The general BIC scores **KCV-BIC** (full-Gram-matrix, slow) and **RFF-BIC** (Fourier feature approximation, faster) remain available for users who wish to orient *all edges* in a DAG under additive noise assumptions.  
   - These scores are intended for DAG-search methods (not FGES).  
   - They are useful when full orientation is desired rather than a CPDAG.

4. **Improved PC-Max performance and robustness.**  
   PC-Max has been substantially improved when used with KFF-RCIT, often matching or exceeding the performance of score-based methods in simulation for moderate-density nonlinear models, while remaining fast.

5. **Added cycle-prevention checks during collider orientation.**  
   PC now explicitly forbids collider orientations that would introduce directed cycles, improving correctness and stability in finite-sample settings.

6. **Expanded MAX-P collider orientation options.**  
   MAX-P collider orientation now supports global and depth-stratified variants, improved tie handling, and optional logging for diagnostics.

7. **New tool for detecting nonlinear and additive relationships.**  
   A new analysis tool has been added to the **Tools menu of the Data box**, allowing users to detect nonlinear and additive relationships directly from data. This tool is intended to help users choose appropriate causal discovery algorithms for their data.

---

## Bug fixes / Technical improvements

1. **Fixed a concurrency bug in RCIT p-value handling.**  
   A bug was fixed where RCIT stored p-values in a shared class-level field, which could lead to incorrect independence decisions in concurrent or parallel searches.

2. **Improved numerical stability of kernel-based likelihood computations.**  
   Additional numerical safeguards were added to stabilize likelihood and test statistic calculations.

3. **GridSearch tool fixes for general tests and scores.**  
   Multiple bugs in the GridSearch tool were fixed to allow reliable use of general conditional independence tests and general scores.

4. **Updated defaults and behavior for RCIT and KCI.**  
   Default parameterizations and internal handling were revisited to improve robustness and practical performance in nonlinear and non-Gaussian settings. KCI tuning from the causal-learn package was ported to Tetrad.

5. **General improvements to hybrid score/test workflows.**  
   Hybrid workflows combining fast nonlinear tests and scores were refined to ensure consistency between test and score assumptions.
