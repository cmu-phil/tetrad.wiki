Fixes since 7.3.4

1. Refactored the Degenerate Gaussian BIC score so that it wraps SEM BIC. (Faster.)
1. Added new implementations of LiNGAM and LiNG-D. The implementations could be more stable but work with proper distributions and parameter settings.
1. Engaging in a general code cleanup, removing unused classes, fleshing out documentation, fixing naming, etc. for the tetrad.search, tetrad.search.test, tetrad.search.score, and tetrad.search.util packages.