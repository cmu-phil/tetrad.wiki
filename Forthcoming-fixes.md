Updates for 7.6.2

Note: SNAPSHOT builds have periodically been posted for this, though 7.6.2 hasn't been officially released yet.

https://s01.oss.sonatype.org/content/repositories/snapshots/io/github/cmu-phil/tetrad-gui/7.6.2-SNAPSHOT/

1. Sped up M/D-Separation.
1. Added a tool to let users check violations of knowledge for a graph.
1. Removed BIC stamping for discrete searches, causing confusing messages that discrete searches were "expecting continuous data."
1. Made G-Square an option in ChiSquareTest and eliminated the previous GSquare class.
1. Added a parameter for the minimum expected count per cell, for the Chi-Square and G-Square tests, defaulting to 1.
1. Added the isValid parameter to independence results if an algorithm wants to use this information. A result is invalid if the test cannot determine whether the result is 'dependent' or 'independent.'
1. Added a method, isPdag, to GraphSearchUtils. (Checks if any cycles can be produced by orienting undirected edges and running Meek rules.
1. Moved docs to lib/resources.
1. Added Anderson-Darling test of U(0, 1) to the Markov checker.
1. Added IMaGES-BOSS algorithm.
1. Changed the causal order layout to judge both --> and o-> as putting nodes in a subsequent tier.
1. Adjusted the randomization of Bayes IMs to reflect, e.g., the ALARM network, where, to the extent possible, a different category in each CPT row has a high probability, and other categories have a low probability. This has much higher power.
1. Made a parameter to allow the user to specify the minimum row and cell counts for calculating chi-square and g-square.
1. Improved randomization of ML Bayes IMs to allow more correct dependencies in the data.
1. BIC score stamping was added for discrete models. (It was just for continuous.)
1. Fixed the sign of the penalty term for DiscreteBIC.
1. Added the F-beta statistic.
1. Changing the default structure prior to the BDeu score to 0.
1. Re-introduced the 'pcHeuristic' parameter, which allows one to select one of the PC heuristics given in Spirtes et al., Causation, Prediction, and Search, for algorithms using the Fast Adjacency Search.
1. Made some corrections to the Discrete BIC score for the case where CPTs had rows summing to zero.
1. Added an option in the SEM BIC score to use pseudoinverses rather than inverses for calculating residual variances.
1. Added the pseudoinverse option to the Fisher Z test.
1. Extended the pseudoinverse option to all other feasible tests and scores that follow the same pattern.
1. In the Simulation box, changed the menu item for "Bayes net" to "Bayes Net (Multinomial)" and "SEM BIC" to "Linear SEM BIC" for clarity and slightly reordered the options. The underlying code for these did not change.
1. Added "local Markov check" options to the Markov checker--using a knowledge object to specify for Ind(X, Y | Z) which set X and Y come from (the last tier) and which set the Z variables come from (previous tiers).
1. Added a menu item for the graph box to highlight all triangles in a graph.
1. Added caching of independence results for all independence tests (except for ProbabilisticTest, which has an element of randomness). 
1. Fixed a bug in the GrowShrink class.