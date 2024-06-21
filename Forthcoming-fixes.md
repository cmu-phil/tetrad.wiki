Forthcoming changes for 7.6.5

1. Pulled the version of FASK used in publication from the repository so that FASK results from those papers can be replicated. The parameters were adjusted a bit.
1. Added the experimental BFCI-SB (score-based) algorithm for the latent-variable case. BFCI takes both a test and a score as input; BFCI-SB substitutes score-based steps for the steps in BFCI to yield a score-based algorithm.
1. Expanded the offerings of the Paths dialog in the Graph box.
1. Added more path types to the Paths dialog.
1. Added adjustment sets to the Paths dialog, with the capacity to check to see if a given set is an adjustment set. This is still unfinished.
1. Added a parameter editor to the Paths dialog.
1. Fixed a bug in the semidirected path code (and other recursive path-finding codes) that allowed a node to be repeated on a path.
1. Made LV-Lite correct from a d-separation oracle.
1. Added clear logging to LV-Lite.
1. Ensured knowledge is correctly used for all LV algorithms.
1. Fixed saving/loading issue in GridSearch.
1. Added new statistics to GridSearch.
1. Added utility dialog to GridSearch, to sort comparison tables by a certain function.
1. Rendered several parameters in various LV searches more consistent in behavior.
1. Adjusted parameters in MarkovCheckEditor.
1. Added row settability to Conditional Gaussian and Degenerate Gaussian.
1. Several updates to GridSearch to make it work better for large comparisons and fix some issues.

