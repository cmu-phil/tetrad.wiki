The best way to run recent builds of Tetrad algorithms in Python that we know of as of 2023.02.08 is to make calls to causal-cmd using os.sys. Several examples of this may be found in this script:

https://github.com/cmu-phil/algocompy/blob/main/causalcmd/tetrad_cmd_algs.py

This script needs to be updated in a couple of ways. First, the causal-learn Python project has been moved into the py-why space. Second, the causal-cmd jar being used in the script is out of date; we will update this in the near future.

Note that the pycausal project (https://github.com/bd2kccd/py-causal) has been deprecated; we have no plans currently to update it.