Issue fixes for 7.1.3-1

1. Added CStaR as an non-experimental algorithm. Note that the CStaR and Stability Selection tables only appear if logging is enabled, or else in the terminal/console if Tetrad is launched from the command line or run through causal-cmd.
1. Consolidated BOSS1/2 using a parameter.
1. Made a version of BOSS called BOSS-MB that calculates causes and effects of a variables or graphs over Markov blanket variables plus target. Allows for multiple targets. Added this as an experimental algorithm.
1. Did some work on IMaGES to allow it to specify time series and do boostrapping.
1. Pulled the Zhang-Shen score and the Kim et al. scores (for linear Gaussian high dimensional search) back into the current code.
1. Renamed MBFS (Markov Blanket Fan Search) to "PC-MB" for clarity.
1. Fixed a bug in DagToPag that was generating some reversed edges.
1. Made the FCI complete final orientation ruleset the default throughout Tetrad.
1. Turned on PAG edge coloring for DAG to PAG in GUi.
1. Changed the display of PAG edge coloring; now solid edges are visible, dashed invislble, thick edges definitely direct, think edges not definitely direct.
1. Added cancel buttons to the Random Graph popup in the GUI.
1. Fixed the Paths dialog to get rid of duplicates and rendering issues.
1. Added notation for latent variables to the Paths dialog (putting the latents in parentheses) to make it easy to find latent confounders for PAGs.
1. Fixed the Fruchterman-Reingold layout so that it doesn't hang.
1. Fixed the Bayes PM parameter setter in the GUI. Made 3-valued the default.
1. In Graph displays, put Graph/Edges selector into a tab on the right of the display.
1. For bootstrapping, fixed some counting bugs.
1. For Bayes IM, made random initialization the default.
1. Changed default coefficient range to (-1, 1) throughout.
1. Added some more dialogs to the simulation box to make sure user want to simulate a new model &c.
1. For linear, Gaussian models, made EBIC with gamma 0.8 the default score.
1. Added Kim et al. scores as an optional linear, Gaussian scores, following GIC theory of Kim et al.
1. Some updates to data loading.
1. Some fixes to the data editor.
1. Rescaled the scatterplot, q-q plot, and histogram.
1. Using Zhang's algorithm for PAG to MAG.
1. Putting linear Fisher model back. Still useful for simulating data from large LG models.
1, Fixed time series simulator in simulation box.
1. Added Erdos-Renyi DAG graph type.
1. Added method to generate times series model automatically within various search algorithms. (Specify a maximum lag, automatically generates forbidden knowledge.)
1. Fixed several bugs in bootstrapping; it appears to work correctly now for all algorithm, except for the time series/bootstrapping combo for IMaGES.
1. Fixed IMaGES so that it can take an arbitrary score.
1. Turned caching back on in the Teyssier scorer (and off in the SEM BIC score), to accommodate different score types.
1. Made several adjustments to the Markov checker.
1. Refactored Knowledge, fixing several bugs.
1. Added some additional statistics to the algorithm comparison and StatsListEditor--notably some PAG comparison to the true DAG statistics (which appear in the GUI when you compare an estimated PAG back to the true DAG with latents).
1. Added an intron optimization to BOSS.
1. Switched from floats to doubles for scores.
1. Fixed the edge comparison dialog so that now it tells the truth.
1. Some cleanup/correction to the algorithm Comparison class.
1. (For coders.) Added DAG to PAG method in SearchGraphUtils for convenience.
1. Added some bidirected edge stats.
1. Added a note in contributors section for SEI contributors.
1. Added code for required edges for GRaSP and BOSS.
1. Added some context menus in Search and Simulation boxes where possible for saving graph images, showing graph properties, etc., directly without having to make a graph box first.
1. (For coders.) Got rid of IKnowledge interface and renamed Knowledge2 to Knowledge throughout (since it was the only remaining implementation of Knowledge.
1. Added some new graph stats to the Graph Properties dialog.
1. Got rid of unnecessary graph displays in the comparison editors. (These were slowing things down.)
1. Got rid of some non-working graph layouts.
1. Fixed edges so that once again for X-->Y and Xo->Y edges the heads of these edges are to the right. Fixed several corresponding such bugs throughout the code.
1. Added an API to set graph types (DAG, PAG, unspecified). When random graphs are generated, they are stamped as DAGs, and then algorithms find PAGs, they are stamped as PAGs.
1. Fixed several errant alternate code notations for < or >.
1. Switched to using a library lngamma function.
1. Fixed several unit tests.
1. Changed bookmarking in TeyssierScorer. Now you can bookmark once and then to go that same bookmark repeatedly after that.
1. Added function to compute edge probabilities.
1. Added edge probability column to edge table.
1. Fixed label for edge probabilities.
1. Fixed edge coloring.
1. Fixed missing edge properties.
1. Added a menu item to the Graph menu in relevant components to set the graph type to PAG (and therefore do PAG coloring).
1. Set font for logging text area to monospaced to accommodate CStaR.
1. Added edge numbering to bootstrap edge probability table.
1. Added path statistics to Stats List Comparison--ancestor F1, semidirected path F1, no semidirected path F1. Can compare arbitrary graphs, with varying interpretations.
1. Added edge marking statistics to Stats List Comparison--arrow precision, tail (-->) precision, % bidirected edges implying latent confounders, number of edges of various sorts.
1. Updated manual to include recent details.
1. Added Poisson Prior linear, Gaussian score, which uses the Poisson distribution as a prior.
1. Added Zhang Shen Bound linear, Gaussian score, which adapts theory by Zhang and Shen.
1. Added knowledge sensitivity to SP and SP-FCI.
1. Added choice of DAG/CPDAG/PAG for comparison graph for Edge Comparison and Misclassifications Comparison as in Stats List Editor.
1. Added row numbers to Edge Probability Table for bootstrapping.
1. Added menu items in Graph box to save and load graphs in PCALG PAG format.
1. Fixed saving and loading of graphs with additional bootstrap edge probability information in text format.
1. Re-added the parallelized option for the algcomparison API.
1. Added a seed parameter to the bootstrap API, so that successive bootstrap runs (even with different algorithms) will use the same datasets (if a seed is set).
1. Added a menu item to the Graph box that allows the PAG designation for graphs to turned on or off. When graphs are marked as PAGs, the PAG graph coloring is applied.
1. Fixed the graph comparison type choosers for the edgewise, misclassification, and stats list comparisons so that they remember the last choice you made.
1. In the stats list comparison, moved the new path statistics to the bottom of the list for backward compatibility.
1. Fixed the loading of text graphs with bootstrap information so that they will be compatible with the causal-cmd revision.
1. Made all random graph dialogs cancelable.
1. Updated the date on the manual.








