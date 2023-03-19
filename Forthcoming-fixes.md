Forthcoming new features and bug fixes.

1. Added a new Python project, [py-tetrad](https://github.com/cmu-phil/py-tetrad), which shows how to integrate arbitrary Tetrad code into a Python workflow using [JPype](https://jpype.readthedocs.io/en/latest/).
1. Updated the existing [examples](https://github.com/cmu-phil/algocompy/blob/main/old/causalcmd/tetrad_cmd_algs.py) that show how to incorporate [causal-cmd](https://github.com/bd2kccd/causal-cmd) into Python.
1. Updated the command-line [causal-compare tool](https://github.com/bd2kccd/causal-compare) to the latest Tetrad version.
1. The string "new thread" was confusingly being printed sometimes--removed this.
1. Changed the name of BicScore to DiscreteBicScore for clarity.
1. Consolidated versions of PC, CPC, and PCMAX in the code to use the more up-to-date ones.
1. Revised the constructors for CG, took structure prior out, and made it separately settable.
1. Fixed some bugs in the mixed variable tests and scores so that they can successfully be run from Python.
1. Renamed DegenerateGaussianScore--the old one as DegenerateGaussianScoreOld (deprecated), the new one as DegenerateGaussianScore.
1. Moved a new implementation of Boss into the build from another branch.
1. Rewrote the [Tetrad README](https://github.com/cmu-phil/tetrad/blob/development/README.md) for clarity.
1. Fixed issue with "high" bootstrap graph not being rendered correctly.
1. Fixed calculation of true negatives for ArrowConfusion and BidirectedConfusion. (Thanks huiouyang16!)
1. Fixed an issue with BOSS where the variables were returned in an order different from the original order.
1. Switched FGES &c from storing node and model scores as "BIC" (using a BIC score) to "Score" (using the score from the constructor).
1. Fixed a problem with the Bayes estimator where correct p-values, BIC scores, etc., were not displayed.
1. Simplified the IndependenceTest interface, making default implementations for several methods in preparation for use in py-tetrad.
1. Simplified the Score interface, making default implementations for several methods in preparation for use in py-tetrad.
1. Added new knowledge functionality for the permutation algorithms BOSS, SP. Now searches are done within each tier separately, allowing for more extensive searches if tiered background knowledge is available, and, e.g., forbid within tier works as expected.