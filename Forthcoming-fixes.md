Forthcoming new features and bug fixes.

1. Fixed a problem with DiscreteBIC (setting structure-prior to 0 didn't work).
1. Re-set up BOSS and SP for bootstrapping.
1. Added citation block to the README.
1. Added a method to save graphs in lavaan (https://lavaan.ugent.be/tutorial/) format in R.
1. Capitalized all algcomparison algorithm wrapper names.
1. Deleted unused algcomparison algorithm wrappers.
1. In py-tetrad, insisting all of the algorithms and score wrappers deal in Java objects and that datasets and graphs be translated to Python objects outside the methods for now.
1. In py-tetrad, renaming some methods for clarity for data translation.
1. Fixed a knowledge bug for BOSS, where some acyclic graphs were triggering a cyclic exception.
1. Re-added the CCD algorithm to the interface and py-tetrad per user request.
1. Added a method to run Tetrad algorithms through py-tetrad in R. Here are the [instructions](https://github.com/cmu-phil/py-tetrad/blob/main/pytetrad/R/).
1. Fixed issues with PC, CPC, and PC-Max with knowledge not passed in through their algcomparison wrappers. This affected the 7.3.0 interface.
1. Added a unit test to ensure knowledge is passed into algcomparison wrappers for interface and algcomparison stability.
1. Fixed a couple of issues with the graph to DOT method so that Graphviz will correctly display current bootstrap graphs.
1. Fixed a problem with GRaSP-FCI and some other searches where the wrong knowledge was passed into the bootstrapping API, so bootstrap ensemble graphs wouldn't follow knowledge.