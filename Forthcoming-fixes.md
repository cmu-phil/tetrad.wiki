Updates for 7.5.2:

Updates for Tetrad:

1. Added parallelization code to BOSS.
1. Fixed some knowledge issues in BOSS and GRaSP.
1. Fixed sluggishness of graph display.
1. Fixed the issue in some graph layouts where cyclic graphs would throw exceptions.
1. Fixed the problem where sometimes, in IntelliJ, parameter defaults would not be available if you launch the Tetrad app.
1. Fixed a problem in which, for time lag knowledge, the knowledge was not getting into some of the FCI-style algorithms.
1. Fixed variable ordering problem for knowledge editor (1, 2, 3; not 1, 10, 2. 3).
1. Adjusted code for all independence tests so exceptions are thrown when encountering singularities.
1. Fixed SEM IM so parameter settings are used in the SEM IM editor in data simulation.
1. Added a menu item to the PlotMatrix interface to remove zeros per plot.
1. Changed the default layout to circle for # notes <= 20 and square otherwise.
1. Revised PC-LiNGAM code for undirected edges to do BOSS + non-gaussian orientation (for scalability).
1. Added PC-LiNGAM to the interface.
1. Added DirectLiNGAM to the interface.
1. Added DAGMA to the interface.
1. Added CFCI to the interface.
1. Fixed a bug in Knowledge where deleting required or forbidden edges in the Knowledge editor didn't guarantee that they were deleted from Knowledge.
1. Fixed a Knowledge bug preventing Knowledge Groups from behaving correctly.
1. Fixed a bug in the forbidden edges iterator in Knowledge that allowed edges to be oriented against knowledge.
1. Added some checks so that edges forbidden in Knowledge cannot be required and vice-versa.
1. Fixed a problem with testwise deletion for the Fisher Z test.

Code-only updates:
1. (Code) Collapsed duplicate methods for detecting semidirected paths.
1. (Code) Moved all data transform and graph transform methods into DataTransform and GraphTransform, respectively (a change made for Tetrad-FX). This corrects the continuous, discrete, and mixed data loading method in SimpleDataLoader.
1. (Code) Fixed some Javadoc errors preventing successful build.
1. (Code) Copied some layout methods from Tetrad-FX and some modified methods for loading data.
1. (Code) Factored out the method in Markov Check that generates the lists of all m-separation and m-connecting independence checks from the all sets option in the Markov Checker for use in rpy-tetrad.

Updates for py-tetrad and rpy-tetrad:
1. Added PC-LiNGAM methods to TetradSearch (available in Python and R).
1. Added DirectLiNGAM methods to TetradSearch (available in Python and R).
1. Added DAGMA methods to TetradSearch (available in Python and R).
1. Added a method to TetradSearch to check whether a graph is a legal PAG and a method to determine why not.
1. Added a method to TetradSearch to list all independence facts checked (or dependence facts checked) by the Markov Checker in the all-sets option.
1. Updated the Tetrad jar for py-tetrad.
