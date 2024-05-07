Updates since 7.6.3

1. Added elapsed wall time of algorithm run to the Stats List editor if a GeneralAlgorithmRunner is a parent of it.
1. Updated the manual so that all algorithms, tests, and scores have documentation in the Search box in the interface.
1. Added a method to MarkovCheck to print out a Markov check result as a string for use in Causal Command.
1. Resolved all JavaDoc warnings.
1. Made the handling of threads more uniform, using a ForkJoinPool for everything. A new ForkJoinPool is created for each algorithm's run, allowing all threads for that pool to be stopped by calling shutdownNow() on the pool when the current thread is interrupted.
1. For parallelized algorithms, added (where not already available) a parameter to specify the number of threads to use.
1. For bootstrapping, also added a parameter for the number of threads to use (for the bootstrapping itself).
1. Fixed a long-standing bug in the interface where clicking the stop button would not stop all threads associated with a multi-threaded algorithm.
1. Added a parameter for the number of threads to BFCI and GFCI since BOSS and FGES have this parameter.
1. Fixed the stop button in the interface so that partial work is not returned if an algorithm is stopped.
1. Added a method to test whether a given graph is a legal CPDAG.
1. Set as default for bootstrapping not to include the original dataset as an extra sample.
1. Cleaned up the TetradLogger class to use immediate logging throughout the code.
1. Cleaned up logging for PC and FCI and several other algorithms.
1. Moved the session package from the lib package to the GUI package.
1. Corrected null and alternative hypotheses for Bayes Estimator.
1. Increased the factor for off-peak randomizations for rows in CPTs for BayesIM randomization.
1. Improved deserialization procedure for LoadSessionAction.
1. Reduced the size of the initial application windows.
1. Fixed the stop button in the interface so that partial work is not returned if an algorithm is stopped.
1. Made a correction to the whitening step of FastICA, affecting ICA LiNGAM and ICA LiNG-D.
1. Did another cleanup/documentation update pass through the search package using IntelliJ's AI Assistant.
1. Did another cleanup/documentation update pass through the test package using IntelliJ's AI Assistant.
1. Fixed bug in SemSimulation where when different graphs were specified, data would not be simulated using the novel graphs.
1. Refactored the generalized SEM editors.
1. In the generalized SEM IM, for simulation, switched to a recursive method for acyclic models; the Fisher method is only used for cyclic models.
1. Fixed bug in generalized sem PM where edits to formulas would eventually cause Tetrad to hang.
1. Refactored GeneralizedSemSimulation and SemSimulation.
1. Revised the ICA-LiNGAM and ICA-LiNG-D classes again for clarity and to fix some reported issues.
1. Revised the Direct-LiNGAM class for speed and accuracy.
1. Replaced the previous implementation of bootstrapping with a new one.
1. Did more JavaDoc documentation work to resolve all JavaDoc errors and warnings.
1. Fixed issue in IDA preventing all combinations of siblings from being explored.
1. Added IDA check, plus a UI for it in the Tetrad app.
1. Remembered opening window size and position from the last size/position the user set.
1. We have added a UI for the Algcomparison API, which lets the user do simulation studies for simulation types and algorithm types from Tetrad with multiple combinations of parameter values. To use it, place a Comparison box on the workbench in the UI and follow the instructions in the Help tab.
1. Fixed the BayesIm editor so that Bayes IM files in Tetrad format can be loaded and saved using the supplied menu items.
1. Made a version of MlBayesIm that can store very large CPTs, not storing NaNs.
1. Correspondingly, I made a version of MlBayesEstimator that just stores count, not storing 0's, so it is suitable for very large models.
1. Fixed an issue with the display of random 2-factor MiM models.
1. Updated deprecated methods in the code.
1. We have added a parser and renderer for the Bayes Interchange Format (BIF) to load/save Bayes IMs.
1. Did some work to get algorithms to reclaim resources when finished or canceled.
1. Added parsers/renderers in the interface for the amat.cpdag and amat.pag graph matrix types used in PCALG.
1. Adjusted the m-separation algorithm so that it can correctly infer m-separation facts from CPDAGs and PAGs; there were some issues that surfaced (rarely) in cases where an arrow was into a directed or nondirected edge in the graph.
1. Added a link from a graph-containing box to Algcomparison in the UI to let the user specify a specific graph for the comparison.
1. New items were added to the Graph menu in the Graph box. There is now a Highlight menu to highlight certain features of a graph. (The highlight features have been expanded.) 
1. I Also added a Check Graph Type menu to check whether a graph is a legal DAG, CPDAG, MPDAG, MAG, or PAG graph type. 
1. In addition, there is a Manipulate Graph menu item to manipulate graphs (apply Meek rules, revert to CPDAG, pick random DAG in CPDAG, apply final FCI rules, revert to PAG, pick Zhang MAG in PAG, in addition to previous items to correlate or uncorrelate exogenous variables).
1. Added a menu item to add or remove PAG edge specialization markups.
1. Added a menu item to display PAG edge type information.
1. We added a new experimental algorithm called LV-Lite, a score-based correlate of FCI. This algorithm has similar precision to BFCI but better recall and is considerably faster than BFCI for similar cases.


