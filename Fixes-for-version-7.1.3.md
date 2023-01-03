Upcoming fixes for 7.1.3

1. Added CStaR as an experimental algorithm.
1. Consolidated BOSS1/2 using a paramter.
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
1. Fixed the Fruchterman-Reingold layout so that it doesn't hang
1. Fixed the Bayes PM parameter setter in the GUI. Made 3-valued the default.
1. In Graph displays, put Graph/Edges selector into a tab on the right of the display.
1. For bootstrapping, fixed some counting bugs.
1. For Bayes IM, made random initialization the default.
1. Changed default coefficient range to (-1, 1) throughout.
1. Added some more dialogs to the simulation box to make sure user want to simulate a new model &c.
1. Made BFCI experimental.
1. Made BOSS non-experimental.
1. Made LV-swap (very) experimental.
1. For linear, Gaussian models, made EBIC with gamma 0.8 the default score.
1. Added Kim et al. scores, Poisson Prior score, Zhang-Shen bound scores as optional linear, Gaussian scores.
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
1. Making CSTAR non-experimental.






