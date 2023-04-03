Forthcoming new features and bug fixes.

1. Fixed a problem with DiscreteBIC (setting structure prior to 0 didn't work).
1. Re-set-up BOSS and SP for bootstrapping.
1. Added citation block to the README.
1. Added a method to save graphs in lavaan (https://lavaan.ugent.be/tutorial/) format in R.
1. Capitalized all algcomparison algorithm wrapper names.
1. Deleted unused algcomparison algorithm wrappers.
1. In py-tetrad, insisting all of the algorithm, score wrappers deal in Java objects and that datasets, graphs be translated to Python objects outside of the methods for now.
1. In py-tetrad, renaming some methods for clarity for data translation.
1. Fixed a knowledge bug for BOSS, where some acyclic graphs were triggering a cyclic exception.