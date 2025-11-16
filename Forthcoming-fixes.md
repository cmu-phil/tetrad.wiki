Changes for forthcoming version 7.6.10

Interim versions of the Tetrad launch jar with fixes can be downloaded using this link in py-tetrad":

https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/resources/tetrad-current.jar

New features:

1. Added recursive adjustment sets to the Paths dialog.

1. Added O-sets (Henckel et al.) to the Paths dialog.

1. Added Optimal IDA (Witte et al.) to the IDA editor in the Compare box.

1. Added knowledge sensitivity to DAG to PAG.

Bug fixes / Technical improvements:

1. Graph save/load methods for the PCALG amat.pag and amag.cpdag formats were buggy; this has been fixed.

1. Restored the name of LV-Dumb; it has wandered a bit in the code.

1. Update MPDAG references to PDAG throughout the code.

1. Refactored and enhanced Bayes Estimator likelihood calculation to fix p-values for estimated Bayes models.