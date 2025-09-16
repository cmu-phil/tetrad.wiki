Changes for version 7.6.9

New features:

1. Added new options for cyclic SEM initialization (Fixed Radius and Product Capped) with parameters exposed in the interface and config, ensuring stable simulation of feedback loops.
1. Improved Fisher Z independence test by adding Ledoit–Wolf shrinkage and a dedicated ridge option, producing more reliable results in cyclic settings.
1. Enhanced CCD and related algorithms: stable SEM initialization plus shrinkage-based Fisher Z now yield correct behavior on the canonical 4-node cyclic model.
1. Updated configuration defaults and interface controls to include cyclic parameters (CYCLIC_RADIUS, CYCLIC_MAX_PROD, CYCLIC_COEF_STYLE) with conservative values pre-set.
1. Revised Fisher Z regularization handling by separating ridge and pseudoinverse modes for greater clarity and control.
1. Expanded unit tests to cover expected vs. spurious independencies in cyclic SEMs, improving robustness of regression checks.
1. Added full implementation of the RCIT (Randomized Conditional Independence Test) and RCoT (unconditional variant) with support for multiple approximation methods (Gamma, Chi-square, HBE, LPB4, Permutation).
1. Exposed new RCIT parameters in the interface and config (RCIT_LAMBDA, RCIT_MODE, RCIT_PERMUTATIONS, RCIT_APPROX, RCIT_CENTER_FEATURES, RCIT_NUM_FEATURES, RCIT_NUM_FEATURES_XY, RCIT_NUM_FEATURES_Z) for fine-grained control, fully documented in the manual.
1. Added robustness improvements to covariance handling in kernel-based tests, ensuring compatibility with EJML 0.44.0 and improved numerical stability.
1. General cleanup of independence-test wrappers (RCIT, KCI, GIN), harmonizing parameter handling and improving verbose output for debugging.
1. Added new latent variable clustering searches (TSC, BPC, RLCD, and related methods), providing multiple strategies for discovering latent structure from measurement data.
1. Integrated new Mimbuild-Bollen and Mimbuild-PCA implementations, offering alternative approaches for latent measurement model construction with corresponding interface parameters.
1. Extended latent clustering search to support rank-based tests, clique detection, and improved handling of patchy or overlapping latent structures.
1. Expanded simulation tools for latent variable models, including flexible latent group specifications and random MIM generators.

Bug fixes / Technical improvements:
1. Fixed eigenvalue/eigenvector handling in kernel-based tests by migrating to SimpleEVD in EJML 0.44.0, eliminating deprecated API usage.
1. Corrected covariance and residual handling in RCIT implementation to ensure valid positive semidefinite matrices and reliable approximations.
1. Improved numerical stability of test statistics by enforcing minimum ridge values (lambda ≥ 1e-12).
1. Fixed permutation test logic in RCIT to properly resample residual features, yielding correct p-values under the null.
1. Standardized z-scoring (ddof=1) across all kernel-based tests for consistent variance estimation.
1. Updated parameter plumbing for independence tests: all new RCIT options now flow automatically through the Params/Parameters system and are surfaced in the manual.
1. Minor interface fixes to prevent empty/null dataset names from being dropped in result graph labels.
1. Improved verbose logging for independence tests (RCIT, KCI, GIN) to show variable triplets, p-values, and early termination conditions.
