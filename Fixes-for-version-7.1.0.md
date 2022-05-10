Issues fixed for version 7.1.0:

1. Fixed a problem in the data editor in the GUI where if you delete a column sometimes it would just delete the variable name instead.
1. Changed defaults for (coef low, coef high) to (0.0, 1.0).
1. Renamed “depth” back to “maximum size of conditioning set”.
1. Fixed an issue with knowledge where for oracle searches the knowledge wan’t being passed into the algorithm.
1. Fixed a problem in PC where an exception was being thrown because of a null pointer in a map.
1. Revised method for selecting random seeds.
1. Re-added SemBicTest as per request.
1. Non-Gaussian orientation methods like R3 were not working; fixed this.
1. Fixed a null pointer exception in PC.
1. Knowledge wasn’t being passed to the search box in the GUI app; this has been fixed.
1. Fixed a bug in FCI orientation where some circles were being prevented from being reoriented as arrows illegitimately.
1. Fixed some bugs in Degenerate Gaussian and Conditional Gaussian scores (for the mixed case).
1. Fixed bugs affecting equality judgments for edges and graphs.
1. Fixing default linear, Gaussian score to BIC, penalty 2.
1. Per request, removed TsImages and renamed TsFCI to SvarFCI and TsGFCI to SvarGFCI to align with publication.
1. Consolidated internal methods for getting a DAG from a CPDAG.
1. Fixing the problem where for a fixed IM you can’t get a new dataset when you click Simulate.
1. Changed “Pattern” to “CPDAG” throughout the code for consistency.
1. Added a new algorithm, GRaSP, to the search box, with manual entry.
1. Fixed nonparanormal transform so that it copies over discrete columns.
1. Turning off randomness inside the algorithm for GRaSP (not for initial permutations per run)
1. Set GRaSP so that by default it’s not random.
1. Debugged forbidden knowledge in GRaSP
1. Fixed a problem with testwise deletion where correlation matrix calculation was throwing an exception for missing data
1. Separated out PC, CPC, PC-Max in place of PC-All.
1. Put edge display in the graph editor into a separate tab.
1. Fixed discrete to continuous transform so that it uses actual numerical discrete values (instead of indices) if all categories are numerical.
1. Fixed knowledge so that it can be loaded in the interface without a parent source of variables.
1. In the code, got rid of the problematic CpdagToDag, replaced it with a call to the dagFromCpdag method in SearchGraphUtils
1. Fixing the problem where for a fixed IM you can’t get a new graph when you click Simulate.
1. Moved Knowledge up to after Search in the Session window to better associate it with search.
1. Passed knowledge into GRaSP.
1. Added GRaSP-FCI.
1. Adjusted options for FASK for non-skew adjacency search.
1. Fixed the search box so that it can take as inputs a graph source, data, and knowledge.
1. Fixed FASK so that it can take both a test and a score (score for FGES option).
1. Allow non-Gaussian errors in the SEM IM.
1. Added citation instructions to the manual.
1. Fixed a bug in the hashcode methods of Edge and EdgeListGraph where node order was being checked prior to giving the equality problem to the equals() method.
1. Fixed log4j vulnerability
1. Fixed a bug in FCI orientation where some circles were being prevented to being reoriented as arrows illegitimately.
1. Fixed a bug in the Data Editor where if you selected a range of columns but the mouse was released in a variable name field, the variable name would be deleted
1. Fixed Knowledge Box bug where changes were detected when not changes were made.
1. Removed  ineffectual calculator menu item from the data editor.
1. Fixed problem with FGES not honoring single thread request.
1. Made simulation a graph source
1. Fixed size of QQ plot.
1. Changed “More information on graph edge types” to “More information on graph edge types and colorings” to avoid confusion.
1. Eliminated uses of deprecated DataReader from code.
1. Added directory structure instructions to the formatting file in examples repository.
1. Adjusted graph text loading algorithms so that numbers aren’t needed for loading graph text files.
1. Fixed sizes of histograms and scatterplots.
1. Fixed quality of saved PNGs.
1. Fixed knowledge so that if you change the variables for a dataset knowledge is cleared and the new variables are used. Otherwise the knowledges is kept.
1. Fixed a problem in FAS (and so PC, FCI, etc.) where the search was not always doing depth 0. (This is a novel problem.)
1. Fixed a problem with Fisher Z where it was sometimes using the covariance matrix instead of the correlation matrix to calculate conditional independence using the precision matrix method.
1. Fixed the problem with the run button not always being re-selected in the search.
1. Disabled remote job execution to allow the Tetrad GUI to launch properly.
1. Fixed an infinite loop in the possible d-sep search in FCI.
1. Reintroduced a switch for FCI to turn off the possible d-sep search (default on).
1. Removed the Linear Fisher simulation model. Again. Somehow it got back in.
1. Made sure the in the manual it is stated that for the SVar algorithms the time lag converter needs to be used to format the data.
1. Fixed the graph editor so that it remembers the last layout that was done.
1. Added dialogs to make it clear to the user when they are simulating a new dataset; allows them to cancel the operation.
1. Ensured that all algorithms in the Search box have at least a minimal description in the description box there (gotten from the manual).
1. Fixed size of Paths dialog so it fits on a small screen.
1. Added FASK-PW as a pairwise algorithm.
1. Fixed edges panel in Search to be a separate tab.
1. Adjusted the size of the graph editor in the search box so that it fits on a small screen.
1. Added colors to the Compare to DAG/PAG/CPDAG menu items for emphasis.
1. Set random graph generator for GraphEditor to the same as that of the other graph editors; MIM and scale-free graphs were not being generated there.
1. For FOFC, added an independence test (in addition to the tetrad test) and print out (if not null) whether for each cluster the variables in the cluster are marginally dependent pairwise.
1. Switched edges display in time lag graph editor from split pane to tabbed pane.
1. Changed name of Edit menu in time lag graph editor to “Number-of-Lags” and put the number of lags in the name of the menu.
1. Added a confirm messages to the Save As action to make sure the user wants to save a session to a particular directory, to avoid common mistakes like this.
1. Increased the snap-to-grid grid size to 20 pixels (from 15) to make it a little more obvious when you’re aligning boxes in the graph editor.
1. Added annotations for relevant scores/tests. The new categories are “Linear/Gaussian”, “Mixed Discrete/Gaussian”, “General”, and “All”.
1. Adjusted Search box to reflect the new categories for scores/tests.
1. Changed “Number of latent variables” in interface to “Number of additional latent variables” for clarity.
1. Added an Erdos-Renyi graph type (edge probability fixed, # edges not fixed).
1. Relabeled Random Forward and Erdos-Renyi graphs types to specify “Fixed Average Degree” and “Fixed Edge Probability”, respectively, for clarity.
1. Fixed test/score filters and the spacing for them in the Search box.
1. Added an algorithm description for FASK-PW.
1. Fixed GRaSP so that it sets an attribute for score rather than number of edges.
1. Went through long descriptions in the manual and shortened ones that were too long to appear in the interface properly (“Twitter limit”, 140 characters).
1. In the code, changed “initialGraph” to “externalGraph” throughout and removed dangling uses of it in PC, FGES, etc. Still used for pairwise algorithms.
1. Fixed problem where the specification for the non-Gaussian error type was not always being used in the SEM IM simulation.
1. Fixed an issue in FASK where some 2-cycles were being inferred against claims in the documentation.
1. Fixed the stats table so that the parameter editor remembers the previously selected default model and that if a Simulation is one of the parents that is taken to be the default model.
1. Fixed an issue with Junction Tree updater where it was showing a node index problem.
1. Fixed an FCI knowledge issue found by Dan--actually other fixes I did appear to have solved this.
1. Fixed the SEM Estimator Editor so that the display window resizes when you drag the containing window to a different size.
1. Fixed an issue in FCI-Max (orientations from background knowledge were not being done).
1. Removed the Layered Drawing layout from the layouts menu.
1. Made Junction Tree Updater the default discrete updater.
1. Expanded instructions for selecting default initialization for Bayes IM: “Manually: Probabilities tables initially blank” versus “Randomly: Random probabilities are assigned, which can then be edited”, defaulting to Randomly.
1. Changed default number of categories for Bayes PM to 3 (trinary).
1. Fixed broken functionality in Bayes PM initiialization and set the choices for Bayes PM initialization to 3-valued or range (default 2-4).
1. Changed default for Dirichlet Bayes IM to symmetric prior.
1. Fixed initialization bug for estimating an ML Bayes model from a Bayes PM model and a discrete dataset, when the IM is Dirichlet.
1. In text graph loading, ignoring attributes saved out with file, which were preventing loading. (Maybe want to parse these later.)
1. Re-added Discrete BIC score to the list of discrete scores.
1. Fixed issue in Junction Tree Updater where updates done by the learning algorithm were not shown in the interface.
1. Moved the Random Graph menu item to the top for every graph editor, in the respective Graph menus.
1. Fixed the Edge tab in the graph editor so that directed edges aren’t flipped to point right to left for alphabetic reasons.
1. Removed the following buggy session node links: Dirichlet Bayes IM --> Bayes IM, Bayes IM --> Bayes IM, Sem IM --> Sem IM, SEM Estimator -> SEM IM.
1. Removing GLASSO from the list of non-experimental algorithms, since it doesn’t work very well. It still performs identically to the FORTRAN implementation it’s translated from and is available as a non-experimental algorithm.
1. In the Search box, adjusted the list of algorithms so that only one can be selected at a time. (Was confusingly multiple selection.)
1. Fixed and refactored Build Pure Clusters (BPC) and re-added it to the list of non-experimental algorithms.
1. Added missing items to the manual (Junction Tree, BPC, GRaSP, GRaSP-FCI, new image for the Stats List Editor.
1. Additional fixes starting 2022-3-29:

1. Cleaned up edu.cmu.tetrad packages.
1. Cleaned up edu.cmu.tetradapp packages.
1. Repaired and re-added CStaR to the interface as experimental. To see the table you need to open the logging window; it is also printed to the command line.
1. Made printing of p-values for independence tests uniform across Tetrad.
1. Set seed on TestCellProbabilities so that it would return a consistent result.
1. Changed the name of the main “About” menu to the more standard “Help”.
1. Added a menu item to to the main Help menu to launch the HTML manual in the development branch.
1. Adjusted copyright notices throughout code.
1. Re-added the underlinings display, to show ambiguous triples, underlinings, and dotted underlinings in a graph. It’s re-added to the Graph menu in the Graph Editor.
1. Fixed a bug introduced in this version where Display Subgraphs could not be shown as a child to Search.
1. Re-classified grasp-tol as experimental. Verified that the experimental algorithms can be made to show up by modifying the settings.
1. (Re-)set simulation box to show data after simulation after a new simulation is done.
1. Fixed some inconsistencies in the bootstrapping API, where bootstrapping parameters were not being passed or honored correctly.
1. Fixed GRaSP and GRaSP-FCI so that they use the tolerance depth parameter.
1. Fixed a null pointer preventing the cluster editor from opening with no parents.
1. Fixed a problem in which selected scores and tests in the Search box were not remembered when doing a new search with new data.
1. Commented out the Independence Facts knowledge option, as it’s not working. This is supposed to let the user store a list of independence facts entered manually.
1. Re-added CCD (Cyclic Causal Discovery) to the interface.
1. Added a description for CCD to the manual.
1. Added a note to the manual warning of coefficients that are too large for cyclic models.
1. Switched DAG and SEM Graph editors over to using the tabbed panes for the “Edges” displays.
1. Added Peter’s algorithm flowchart to the Help menu.
1. Adjusted copyright text in the Help menu and the main copyright notice in the repository to reflect the current year.
1. Fixed typo in text that comes up if you try to launch a session box with the wrong inputs.
1. Added a list of contributors to the project to the Help menu.
1. Changed “Save session to directory…” in a save dialog to “Save to directory…” since this method is used for more than sessions.
1. Renamed MuiltiFask bak to FASK-Vote (to align with internal algorithm).
1. Fixed a problem with FASK and FASK-Vote where bootstrapping was throwing an exception.
1. Adjusted random graph editor so that connected graphs are returned unless none can be found, in which case an empty graph is returned.
1. Fixed wording, “Yes if adding an original dataset as a bootstrapping” to “Yes if adding the original dataset…“.
1. Fixed a problem introduced in the file cleanup where you couldn’t launch a time lag graph editor.
1. Added a ‘timeLag’ parameter to all relevant causally insufficient and sufficient algorithms to automatically apply the time lag transform.
1. Adjusted manual entries for the new time lag parameters.
1. Compiling under Java JDK 1.8 to fix a data loading problem reported by several people. (Joe-a culpa.)
1. Clarified instructions in the manual for using the (perhaps confusing) standardized SEM IM editor.
1. The search box was not always formatting time lag data using the knowledge tiers; fixed this.
1. Added parameter to SEM BIC Score and EBIC.Score to allow covariance matrix to not be precomputed.
1. Improved parallelization for FGES.
1. Fixed a variety of bugs in the bootstrapping code.
1. Changed bootstrapping type to 1, 2, 3 (was 0, 1, 2).
1. Fixed parallelization for bootstrapping code.
1. Fixed all scores so that they return NaN if the score can’t be calculated (throws exception, calculated as NaN, or calculated as infinite; the latter is not known to be actually infinite numerically).
1. Fixed it so that if you close all sessions, a new one automatically appears.
1. Switched to common pool for parallelizing throughout code.
1. Fixed Javadoc errors (not warnings) so that Javadoecs now builds. 
1. Added maven-javadoc-plugin to Maven pom.xml so that javadocs will be attached to release. This is a requirement for release to the public Maven repository.
1. Added plugin maven-source-plugin to Maven pom.xml so that sources will be attached to release.  This is a requirement for release to the public Maven repository.
1. Fixed a bug in the bootstrapping where for a bootstrap with 100 repttitions, say, for FGES, the first 11 models and the last were identical but they were otherwise random.
1. Added the SP (Sparsest Permutation) algorithm, which can be used for small models.
1. Added the SP-FCI (GFCI wrapper for the Sparsest Permutation) algorithm, which can be used for small models.
1. Fixed error message if user tries to estimate a time lagged dataset using non-time-lagged data to recommend that they convert the data to time lagged data using the data box first.
1. Made a more descriptive error message for when MimBuild fails due to estimation degrees of freedom being too low.
1. Adding an informative error message if the user tries to create a standardized SEM IM, which is currently incoherent.
1. Fixed it so that knowledge for a Time Lag Graph can be retried from it by attaching a Knowledge box.
1. Fixed is to that if a d-separation test or score is used as input to a search algorithm, and the source graph has knowledge tiers defined in the variables, and knowledge is not otherwise defined, the tiered knowledge is used.
1. Fixed it so that if an algorithm that takes both a test and a score is run from d-separation, the graph is set for both the test and the score.
1. Fixed bug where if a SEM IM was created with non-Gaussian errors through the Graph->PM->IM->Simulation route, variables would still be simulated as Normal even if non-Gaussian errors were specified.
1. For MimBuild, switched pattern algorithm to GRaSP.
1. Made a better error message for the case where the user tries to create a standardized SEM IM with a time lag model with latent variables.
1. Changed method of randomly initializing rows in a Bayes IM conditional probability table (CPT) to use the Beta(alpha, beta) distribution to pick values, where beta = # columns and alpha = beta / 4.0.
1. Deleted many extraneous branches in the GitHub repository.
1. Revised project README file to use current information.
1. Updated the IntelliJ WIKI to use current information.
1. Changed the Tetrad version for the upcoming release to 7.1.0.
1. Fixed method in FOFC for generating structure graph from a clustering to handle the case where the clustering is empty.
1. Pulled over TestGrasp, GraphoidAxioms, and related code from source branch.
1. Fixed a bug in the GUI cycle checker.
1. Fixed p-value lookup in KCI.
1. Removed dependency on log4j.
1. Added average degree and density to the Graph Properties dialog.
1. Fixed bootstrapping code for IMaGES.
1. Re-added the 'aggressive cycle checking' parameter to Meek rules, checking for the existence of semidirected paths, and set FGES to use it by default.


