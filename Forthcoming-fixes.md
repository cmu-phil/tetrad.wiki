Forthcoming new features and bug fixes.

1. Added a new Python project, [py-tetrad](https://github.com/cmu-phil/py-tetrad), which shows how to integrate arbitrary Tetrad code into a Python workflow using [JPype](https://jpype.readthedocs.io/en/latest/).
1. Updated the existing [examples](https://github.com/cmu-phil/algocompy/blob/main/old/causalcmd/tetrad_cmd_algs.py) that show how to incorporate [causal-cmd](https://github.com/bd2kccd/causal-cmd) into Python.
1. Updated the command-line [causal-compare tool](https://github.com/bd2kccd/causal-compare) to the latest Tetrad version.
1. IN PROGRESS: Started writing a Python wrapper to [the command line algcomparison](https://dl.acm.org/doi/abs/10.5555/3455716.3455954) to allow algorithm comparisons cross-platform for Java, R, Matlab, Python algorithms.
1. IN PROGRESS: Started figuring out how to run Tetrad algorithms in R for the most recent version of Tetrad.
1. The string "new thread" was confusingly being printed sometimes--removed this.
1. Changed the name of BicScore to DiscreteBicScore for clarity.
1. Consolidated versions of PC, CPC, and PCMAX in the code to use the more up-to-date ones.
1. Revised the constructors for CG, took structure prior out, and made it separately settable.
1. Fixed some bugs in the mixed variable tests and scores so that they can successfully be run from Python.
1. Renamed DegenerateGaussianScore--the old one as DegenerateGaussianScoreOld (deprecated), the new one as DegenerateGaussianScore.
1. Moved a new implementation of Boss into the build from another branch.
1. Rewrote the [Tetrad README](https://github.com/cmu-phil/tetrad/blob/development/README.md) for clarity.