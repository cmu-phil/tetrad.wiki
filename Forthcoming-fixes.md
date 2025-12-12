Changes for forthcoming version 7.6.10

Interim up-to-date beta versions of the Tetrad launch jar with updates listed below can be downloaded using this link in py-tetrad:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

To download the beta version, click this link and click the button there with the downward-pointing arrow in the upper right. This will save a file called "tetrad-current.jar"; this will be a launchable Tetrad interface jar. Rename this file if you want to distinguish versions.

New features:

1. Added recursive adjustment sets to the Paths dialog.

1. Added O-sets (Henckel et al.) to the Paths dialog.

1. Added Optimal IDA (Witte et al.) to the IDA editor in the Compare box.

1. Added knowledge sensitivity to DAG to PAG.

1. Added a new parameter to the LV method, like FCI, to let the user choose whether they want to exclude the possibility of selection bias. This affects required orientations from knowledge, as well as whether the final rules R4, R6, and R7 are performed.

1. Added a “Save SEM (lavaan)” export option for SEM IMs, which writes the instantiated SEM to lavaan (.lav) syntax with configurable inclusion of intercepts and residual (co)variances and a choice between fixed parameters and lavaan start() values.

1. Added support for loading and saving covariance matrices in full square-matrix format (while retaining support for the legacy lower-triangular format).

1. Added an N-tad Explorer data tool that uses canonical correlation to list rank-deficient tetrads, sextads, octads, and higher-order N-tads in a dataset or model-implied covariance matrix, reporting estimated ranks and p-values in an interactive table.

1. Added an Adjustment & Total Effects regression tool in the Regression box that uses recursive adjustment to enumerate valid adjustment sets and compute linear-regression total effects, supporting both pairwise X–Y effects and joint interventions \(p(Y \mid do(X))\).

1. Updated the IDA Check panel in the Regression box with an improved UI and clearer reporting of IDA candidates and effect estimates.

1. Replaced the prototype GIN code with a paper-accurate implementation that correctly identifies latent clusters and their causal ordering.

1. Renamed Additive Noise Model to General Noise Model and added a (correct) Additive Noise Model simulator.

1. Fixed the DG-LRT, Basis Function LRT and Blocks tests so that they can do random subsampling per test in the Markov Checker.

Bug fixes / Technical improvements:

1. Graph save/load methods for the PCALG amat.pag and amag.cpdag formats were buggy; this has been fixed.

1. Update MPDAG references to PDAG throughout the code.

1. Refactored and enhanced Bayes Estimator likelihood calculation to fix p-values for estimated Bayes models.

1. Fixed a rare bug in the CPDAG to DAG method, affecting scoring for FGES, among other methods.

1. Fixed several long-standing issues in the Data box editor: column and row deletion now behave consistently, single-cell edits work reliably, and copy/paste of wide blocks (including more than 30 columns and between different data boxes) preserves alignment between variable names and data and expands the table as needed.

1. Made several fixes to the Markov Checker component to fix some interface issues.

1. Removed the Gaussian Process SEM option from the interface, as it is much slower than other simulation models, which perform better, such as Additive Noise, General Noise, or Additive Nonlinear.

1. Removed the CCI test from the interface, as it struggles to produce Markov results. Users are encouraged to use KCI, RCIT, BF-LRT, or BF-Blocks instead.