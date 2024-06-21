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
1. Added ability to specify user-defined data and/or knowledge for GridSearch.
1. Made several issue fixes to GridSearch to make it work better for large comparisons.
1. Added a tab to GridSearch to allow the user to view the graphical models described in comparison tables.
1. Changed the behavior of the parameter meekPreventCycles parameter so that it now added new arbitrary unshielded colliders to the mixed graph to avoid cycles; these are documented. This is in service of rendering the output of PC a legal CPDAG.
1. Added a new parameter, guaranteeCpdag, to PC and related algorithms, which is by default true.
1. Rendered several parameters in various LV searches more consistent in behavior.
1. Adjusted parameters in MarkovCheckEditor.
1. In MarkovCheckEditor, replaced regex filtering by internal regex filtering that selects rows for Ind(x, y | Z) where x or y is a node selected from a dropdown (or all nodes).
1. Added row settability to Conditional Gaussian and Degenerate Gaussian.
1. Fixed MagSemBic code in algcomparison and added corresponding scores for Degenerate Guassian and Conditional Gaussian.
1. Fixed buggy row selection setters for various independence tests.
1. Fixed readObject and writeObject methods throughout code to catch and localize serialization errors so they can be address more precisely.
1. Renamed 'LvDumb' to 'BOSS-PAG'.
1. Updated manual for recent changes.


