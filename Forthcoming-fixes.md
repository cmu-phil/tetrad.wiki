Forthcoming changes for 7.6.5

1. Expanded offerings in the Graph menus.
    1. Added a Highlights menu that allows various graph features to be highlighted in the graph.
    1. Added a Check Graph Type to allow the user to check whether a graph is a legal DAG, CPDAG, MPDAG, PAG, or MAG.
    1. Added a Manipulate Graph menu to allow the user to so the following:
        1. Apply Meek rules.
        1. Revert a graph to its CPDAG.
        1. Pick a random DAG in a CPDAG.
        1. Apply final FCI rules.
        1. Revert a graph to its PAG.
        1. Pick the Zhang MAG in a PAG.
    1. Added tools in the Edit menu to undo graph manipualtions or redo them.
    1. Expanded the offerings of the Paths dialog in the Graph box.
        1. Added more path types to the Paths dialog to find paths and sets involving pairs or nodes (or single nodes) in the graph:
            1. Directed paths
            1. Semidirected paths
            1. Treks
            1. Confounder paths 
            1. Latent confounder paths, 
            1. Cycles
            1. All paths
            1. Adjacents
            1. Adustment sets
            1. Amenable paths
            1. Backdoor paths
        1. Added adjustment sets tools to the Paths dialog, with the capacity to check to see if a given set is an adjustment set.
        1. Added a parameter editor to the Paths dialog.
1. Made some algorithm changes.
    1. Pulled the version of FASK used in publication from the repository so that FASK results from those papers can be replicated. The parameters were adjusted a bit.
    1. Added a new experimental algorithm, LV-Lite, which begins with BOSS or GRaSP and substitutes score-based steps for subsequent steps in GFCI.
        1. Made LV-Lite correct from a d-separation oracle.    
        1. Added clear logging to LV-Lite.
    1. Fixed MagSemBic code in algcomparison and added corresponding scores for Degenerate Guassian and Conditional Gaussian.
    1. Adjusted code of PC to ensure a CPDAG is output, by inserting new unshielded colliders to avoid Meek rule cycles.
    1. Added a new heuristic algorithm, BOSS-PAG, which runs BOSS and reports the PAG of the DAG it generates.
    1. Optimized the final FCI rule.
    1. Adjusted the repairFaultyPag() method in LV-Lite to guarantee that a legal PAG is output and added this option to FCI, FCI-Max, BFCI, 
    1. Fixed an issue in the Degenerate Gaussian score.
1. Added a new API, GridSearch, which presents the Algcomparison tool as an interface tool in the Tetrad interface.
    1. Added a number of new statistics to GridSearch.
    1. Added utility dialog to GridSearch, to sort comparison tables by a certain function.
    1. Added ability to specify user-defined data and/or knowledge for GridSearch.
    1. Made several issue fixes to GridSearch to make it work better for large comparisons.
    1. Added a tab to GridSearch to allow the user to view the graphical models described in comparison tables.
GRaSP-FCI, SP-FCI, GFCI, and LV-lite.
1. Added a new tool to the interface to allow one to calculate total effects given adjustment sets for linear models.
1. Made some changes the MarkovCheckEditor.
    1. Replaced regex filtering by internal regex filtering that selects rows for Ind(x, y | Z) where x or y is a node selected from a dropdown (or all nodes).
    1. Adjusted some parameters in the MarkovCheckEditor.
1. Fixed some bugs/issues.
    1. Fixed a bug in the semidirected path code (and other recursive path-finding codes) that allowed a node to be repeated on a path.
    1. Added row settability to Conditional Gaussian and Degenerate Gaussian.
    1. Rendered several parameters in various LV searches more consistent in behavior.
    1. Ensured knowledge is correctly used for all LV algorithms.
    1. Fixed buggy row selection setters for various independence tests.
    1. Fixed readObject and writeObject methods throughout code to catch and localize serialization errors so they can be addressed more precisely.
    1. Updated Degenerate Gaussian score.
    1. Added an implementation for D-SEP (see CPS) and revised DAG to PAG to use it; this greatly speeds up DAG to PAG.
1. Updated manual for recent changes.


