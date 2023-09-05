Updates for the next version:

1. Fixed sluggishness of graph display.
1. Fixed a problem in the simple data loader where the first column was sometimes ignored.
1. Took out interim lines in graph layouts that were trying to find valid orders of nodes; these failed for cyclic graphs.
1. Deleted unused pdfs and notes from the docs directory.
1. Fixed the disappearing parameters problem by moving the docs directory into the tetrad lib resources directory. The problem was that sometimes parameter settings wouldn't load in the Swing GUI or even for other interfaces, and you had to do a Maven clean compile to get them back. This should fix that going forward.
1. Fixed a problem in which, for time lag knowledge, the knowledge was not getting into some of the FCI-style algorithms.