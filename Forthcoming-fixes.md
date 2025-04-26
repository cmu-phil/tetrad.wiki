Changes for upcoming version 7.6.7.
Note interim snapshot builds are available. See:

https://s01.oss.sonatype.org/content/repositories/snapshots/io/github/cmu-phil/tetrad-gui/7.6.7-SNAPSHOT/

New features:

1. Added a new component to the interface to expand discrete variables into categorical indicator columns.
1. Fisher combined p-values were added to the Markov checker.
1. Updated all matrix operations to the EJML library because of the improved performance it gives.
1. Removed all other matrix libraries by translating or removing old code that used them.
1. Removed the deprecated MGM algorithm. Anyone wishing to use it must use version 7.6.6, the last version containing it.
1. Added a simulator for functional causal models (Zhang et al. 2015), for Xi = fi(Pa(Xi), ei), Ind(ei, Pa(Xi)).
1. Added a simulator for continuous additive causal models (Peters et al., 2014), Xi = fi(Pa(Xi)) + ei, Ind(ei, Pa(Xi)).
1. Added a simulator for post-nonlinear causal models (Zhang & Hyvarinen 2009), Xi = f2i(f1i(Pa(Xi) + ei), f2i invertible, Ind(ei, Pa(Xi)).
1. Added a CausalPerceptronNetworkDji simulator for general non-parametric SEM models.
1. Updated FOFC to remove bugs and streamline.
1. Added new implementations of CCA, Bollen-Ting, and Wishart, translated from Python code by B. Andrews.
1. Added a new implementation of the CCA rank estimator, following the Python code of B. Andrews.
1. Added BF-BIC and BF-LRT to handle search (using, e.g., BOSS or PC) for nonlinear SEM models.
1. Added full-sample and covariance-based variants for BF-BIC and BF-LRT.
1. Updated Mimbuild to remove bugs and streamline.
1. Fixed a bug in DAG to PAG with selection variables.
1. Added sensitivity to selection variables to the M-separation test so that, e.g., FCI now gets correct PAGs with selection variables.
1. Added class OrderedLocalMarkovProperty, to generate an IM for a MAG that implies global Markov.
1. Clarified PAG repair pipeline for outputting a legal PAG from LV methods that do not currently reliably do so.'
1. Added Dm and DmFcit implementations to search for intermediate latents.

Small fixes:

1. Added option to do sampling without replacement to the bootstrap editor in the interface.
1. Updated the calculation of the median of an array.
1. Added num tests dependent under H0 and H1 to Markov checker interface statistics.
1. Added optional seed parameter to random graph generation methods for reproducibility.
1. Removed unused parameters from BF-BIC and BF-LRT.
1. Added regularization to scoring and testing methods.
1. Added DataSetHelper class to assist in transferring mixed data files from R to Java.
1. Renamed LV-Lite to FCIT (FCI-Targeted) and made it an experimental algorithm.
1. Removed deadweight test and score wrappers from the codebase.
1. Consolidated recursive path blocking and recursive R4 code into their own classes; removed related dead code.
1. In Markov Checker, persisting state for the conditioning set type selected.
