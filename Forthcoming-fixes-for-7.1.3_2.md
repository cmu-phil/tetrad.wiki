Forthcoming fixes for 7.1.3-2

1. Fixed an issue with converting DAGs to CPDAGs with background knowledge for GRaSP, BOSS, SP, etc.
1. Added a Wiki page https://github.com/cmu-phil/tetrad/wiki/Dealing-with-Tetrad-on-a-Mac--security-issues. This will be kept up to date if new details emerge.
1. Switched beta distribution sampling to library method.
1. Re-added menubar in SEM Estimator Editor, so that graph images can be saved there and the SEM IM being edited can be saved as XML, amont other things.
1. Fixed a bug in GraphUtils which was doing the wrong check for the existsInducingPath(.) check.
1. Added test for legal PAG and added this check to the relevant latent variable algorithms.
1. Added facility in legal PAG check to return a reason why a graph is not a legal PAG, so the user can check.
1. Fixed the PAG graph coloring so that PAGs are only colored by the program if they are legal, though the user is given the opportunity to override this (machine) judgment by selecting "Set type to PAG" in the various Graph menus.
1. Removed the random element of the PAG to MAG converter so that exactly the same MAG is returned every time. This is so that those interested in why graphs are not labeled by the machine as legal PAGs can look to see which implied MAG is being judged.
1. Added a MAG graph type, for cases when a graph is known to be a MAG, as in results from the PAG to MAG converter.
1. Added a legal MAG method factored out from the legal PAG method.
1. Implemented Zhang 2008 Theorem 2 as a revised PAG to MAG algorithm; substituting this for previous PAG to MAG algorithm.
1. Fixed a bug in the nonparanormal transform where infinite transformed values (due to overflow of the inverse Normal distribution) were messing up the nonparanormal transform calculation and the histogram. Set these to the max or min of the data without the infinite values.
1. Switched from wall time to CPU time in reporting runtimes for algcomaprison.
1. Switching data saving to false by default for algcomparison.
1. Setting parallelism down to # processors in algcomparison to accommodate large memory processes.
1. Replaced "-" by "0.0" in algorithm comparison tables to aid in further statistical analysis of that data.