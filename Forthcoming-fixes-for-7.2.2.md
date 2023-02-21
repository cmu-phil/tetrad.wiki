This is a bug fix release; Fixing some issues reported in 7.2.1 since release.

1. Fixed a code error in BPC that was preventing proper functioning.
1. Made CCD experimental, since it doesn't currently perform well.
1. Made PagSamplingRfci non-experimental.
1. Removed the conditional Gaussian option for CStaR, as it was throwing exceptions.
1. Added an exception if CSTaR is not given tabular data.

Our goal for this release was to have a stable interface with all algorithms working so that a stable causal-cmd can be built. We tested that each algorithm would run with every type of data it was configured for (continuous, discrete, mixed, covariance matrix, or give notification of the problem. We checked to make sure that every algorithm that accepted knowledge as input was able to use a simple tiered knowledge effectively, and that algorithms that do not take knowledge as an input, when presented with knowledge, would display an error message. See release notes for the past several releases for details, including a number of fixes to the interface and the Algcomparison API as well.

For this release, we tried to merge all outstanding PRs or close them due to staleness and to resolve all open issues that had been reported by the time of release, or move them to the [wish list](https://github.com/cmu-phil/tetrad/wiki/Current-Wish-List). This was part of our effort to produce a stable release. We will take up a discussion of the wish list separately in planning for the next release.