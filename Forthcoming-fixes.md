Changes for forthcoming version 7.6.10

Interim up-to-date versions of the Tetrad launch jar with updates listed below can be downloaded using this link in py-tetrad:

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

New features:

1. Added recursive adjustment sets to the Paths dialog.

1. Added O-sets (Henckel et al.) to the Paths dialog.

1. Added Optimal IDA (Witte et al.) to the IDA editor in the Compare box.

1. Added knowledge sensitivity to DAG to PAG.

1. Added a new parameter to the LV method, like FCI, to let the user choose whether they want to exclude the possibility of selection bias. This affects required orientations from knowledge, as well as whether the final rules R4, R6, and R7 are performed.

1. Added a “Save SEM (lavaan)” export option for SEM IMs, which writes the instantiated SEM to lavaan (.lav) syntax with configurable inclusion of intercepts and residual (co)variances and a choice between fixed parameters and lavaan start() values.

1. Added support for loading and saving covariance matrices in full square-matrix format (while retaining support for the legacy lower-triangular format).

1. Added an N-tad Explorer data tool that uses canonical correlation to list rank-deficient tetrads, sextads, octads, and higher-order N-tads in a dataset or model-implied covariance matrix, reporting estimated ranks and p-values in an interactive table.

Bug fixes / Technical improvements:

1. Graph save/load methods for the PCALG amat.pag and amag.cpdag formats were buggy; this has been fixed.

1. Update MPDAG references to PDAG throughout the code.

1. Refactored and enhanced Bayes Estimator likelihood calculation to fix p-values for estimated Bayes models.

1. Fixed a rare bug in the CPDAG to DAG method, affecting scoring for FGES, among other methods.