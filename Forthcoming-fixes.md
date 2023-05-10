Fixes since 7.3.4

1. Refactored the Degenerate Gaussian BIC score so that it wraps SEM BIC. (Faster.)
1. Added new implementations of LiNGAM and LiNG-D. The implementations could be more stable but work with proper distributions and parameter settings.
1. Reorganized and fixed Javadoc documentation for the search package in Tetrad. This involved general code cleanup, removing unused classes, fleshing out documentation, and doing some repackaging. All scores are now in the edu.cmu.tetrad.search.score package, and all tests are now in the edu.cmu.tetrad.search.test package. All utility classes for search are now in the edu.cmu.tetrad.search.utils package. Classes not ready for publication are in the "work_in_progress" package.