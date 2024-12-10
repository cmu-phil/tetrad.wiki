Changes for upcoming 7.6.6

Main changes.

1. Made some corrections to implementing the final FCI orientation rules in response to a review from Peter Spirtes.
1. Updated the discriminating path rule to make it more efficient.
1. Refactored FciOrient to always use the discriminating path rule.
1. Reimplemented R8, R9, R10 in final FCI orientation rules for efficiency.
1. Revised the AD Tree class implementation and incorporated it into the Chi-Square and G-Square discrete independence tests as an alternative to sample counting.
1. Revised DiscreteBicScore to ignore unattested categories for variables.
1. Removed several "experimental" designations for algorithms.
1. Added an implementation of CellTable using AD Trees for space-savings and switched discrete ChiSquare to use it. 
1. Improved AdTree for efficiency and clarity.
1. Improved MvpBicScore.
1. Added InterruptedException to MarkovCheck and handling for it in several classes.
1. Added an IDA editor to calculate IDA and IDA-like average distances of parameter values from true values.
1. Added CpdagParentDistancesFromTrue class.
1. I added a column to the bootstrap table to show edge properties.
1. Refacted all sepset finding methods into a new class, SepsetFinder, and added several new new methods.
1. Improved logging consistency across LV algorithms.
1. Improved LvLite.
1. Added "recursive msep" and "noncolliders only" options to MarkovCheckEditor.
1. Added selection bias option to nodes in the graph editor.
1. Adjusted DagToPag to account correctly for selection bias.
1. Added method to produce data with selection nodes conditioned to > 0 as a new DataBox item.
1. Refactored logic to find unshielded colliders and to R4 discriminating path orientations into a separate interface.
1. Implemented the R0R0 methods for both test-based and DagToPag contexts.
1. Added logic in R4 to handle the case of multiple discriminating paths between two nodes for the test-based implementation (using the msep path blocking method).
1. Removed independence test caching for the IndTestFisherZ class, which was causing errors in places.
1. Added nodewise Markov check methods.
1. Did several optimizations for PAG-related functions to improve speed of interface, aiming at PAGs with 100 nodes plus 10 latent common causes, with an average degree of 10.
    - Cached some types of paths in the graph class.
    - Replaced some depth-first methods with breadth-first equivalents.
    - For looking for latent common causes, limited length of treks (correctly) to 3.
    - Introduced the PagCache class to store calculated PAGs for DAGs and DAGs for their calculated PAGs, for speed of lookup, so DagToPag only needs to be called once per DAG and that statistics that require a DAG can get one.
1. Added missing Javadocs and corrected some errors.
1. Made repairs to testwise deletion and optimized it.
1. For the Markov check, made the ordered local Markov the default.
1. Added Polynomial Basis BIC Score (PC-BIC). This adds columns for a truncated polynomial basis (x, x^2,...,x^p) to the data and adjusts the Degenerate Gaussian BIC Score (DB-BIC) to treat these per variable as an ensemble. Discrete variables are handled as in DG, so this will work for mixed data.
1. Simplified, updated, and tuned the Conditional Correlation Test for general additive models.
1. Added (experimental) BasisFunctionBicScore, allowing score-based algorithms to handle nonlinear models.
1. Optimized KCI using the EMJL matrix library.
1. Added graph saving menu items to the Search box (user request).
1. Adjusted the Markov Checker interface for KCI so that new samples aren't calculated until clicking the Sample button.
1. A checkbox was added in the Markov Checker interface so the user can request that the dependent distribution be calculated.
1. To accommodate KCI and large searches, threading in the FAS algorithm (used by PC and FCI) was adjusted to allow the algorithm to stop properly with an interrupt signal.

Selected Minutiae.

1. Made table counting classes for the chi-square and g-square tests immutable to be safe in multi-threaded environments in response to a worry discovered when moving to JDK 21.1. 
1. The block real matrix was replaced with MatrixUtils where used.
1. Corrected pseudoinverse calculation.
1. Improved fast adjacency search.
1. Improved KCI implementation. (Still needs work.)
1. Removed the Meek verbose flag where used.
1. In MultiDimensionalIntTable and CellTable, Longs with Integers to save space.
1. Added "no rows" check to ChiSquareTable for efficiency.
1. Improved MnlrLilklihood and MvpLikelihood.
1. In AdTree, the Subdivision class was refactored to use the Java record.
1. Added validation checks to AdTree.
1. Bootstrap row sampling was added to MarkovCheck and AdTree.
1. Handled empty total effects in various methods.
1. Corrected some edge marking logic in AbstractWorkbench.
1. Refactored compareTo() method in IndependenceFact for efficiency.
1. Added menu items to the Search box to save graphs in various formats.

To do:

1. Get final bootstrapping changes from Kevin and Jessi.
1. Update documentation.



