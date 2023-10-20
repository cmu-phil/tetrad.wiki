Updates for 7.5.2:

Updates for Tetrad:

1. Added parallelization code to BOSS.
1. Fixed some knowledge issues in BOSS and GRaSP.
1. Fixed sluggishness of graph display.
1. Fixed a problem in the simple data loader where the first column was sometimes ignored.
1. Took out interim lines in graph layouts that were trying to find valid orders of nodes; these failed for cyclic graphs.
1. Fixed the disappearing parameters problem by moving the docs directory into the tetrad lib resources directory. The problem was that sometimes parameter settings wouldn't load in the Swing GUI or other interfaces, and you had to do a Maven clean compile to get them back. This should fix that going forward.
1. Fixed a problem in which, for time lag knowledge, the knowledge was not getting into some of the FCI-style algorithms.
1. Fixed variable ordering problem for knowledge editor (1, 2, 3; not 1, 10, 2. 3).
1. (Code) Collapsed duplicate methods for detecting semidirected paths.
1. Adjusted code for all independence tests so exceptions are thrown when encountering singularities.
1. Copied some layout methods from Tetrad-FX and some modified methods for loading data.
1. (Code) Moved all data transform and graph transform methods into DataTransform and GraphTransform, respectively (a change made for Tetrad-FX). This corrects the continuous, discrete, and mixed data loading method in SimpleDataLoader.
1. Added a menu item to the PlotMatrix interface to remove zeros per plot.
1. Changed the default layout to circle for # notes <= 20 and square otherwise.
1. Revised PC-LiNGAM code to do BOSS + non-gaussian orientation for undirected edges.
1. Factored out the method in Markov Check that generates the lists of all m-separation and m-connecting independence checks from the all sets option in the Markov Checker.
1. (Code) Fixed some Javadoc errors preventing successful build.
1. Added PC-LiNGAM, DirectLiNGAM, and DAGMA to the interface.
1. Fixed a bug in Knowledge where deleting required or forbidden edges in the Knowledge editor didn't guarantee that they were deleted from Knowledge.
1. Fixed a bug for FCI-style algorithms where rules R1 and R9 were able to orient directed edges against knowledge.
1. Fix and issue for FCI-style algorithms where Xo->Y was not oriented as X<->Y when forbidden(X, Y).
1. Updated the wrapper for the CFCI algorithm and put it back in the interface (and list of algorithms for other interfaces).

Updates for py-tetrad and rpy-tetrad:
1. Added PC-LiNGAM, DirectLiNGAM, and DAGMA methods to TetradSearch (available in Python and R).
1. Added a method to TetradSearch to check whether a graph is a legal PAG, along with a method to determine a reason why not, if not.
1. Added a method to TetradSearch to list all independence facts checked (or dependence facts checked) by the Markov Checker in the all-sets option.
1. Updated the Tetrad jar for py-tetrad.
1. All of these changes carry over to rpy-tetrad.






