Changes for upcoming version 7.6.7.

New features:

1. Added a new component to the interface to expand discrete variables into categorical indicator columns.
1. Fisher combined p-values were added to the Markov checker.
1. Updated all matrix operations to the EJML library because of the improved performance it gives.
1. Removed all other matrix libraries by translating or removing old code that used them.
1. Removed the deprecated MGM algorithm. Anyone wishing to use it must use version 7.6.6, the last version containing it.
1. Added a simulator for functional causal models (Zhang et al. 2015), for Xi = fi(Pa(Xi), ei), Ind(ei, Pa(Xi)).
1. Added a simulator for continuous additive causal models (Peters et al., 2014), Xi = fi(Pa(Xi)) + ei, Ind(ei, Pa(Xi)).
1. Added a simulator for post-nonlinear causal models (Zhang & Hyvarinen 2009), Xi = f2i(f1i(Pa(Xi) + ei), f2i invertible, Ind(ei, Pa(Xi)).
1. Added a simulator for the nonlinear function of linear (NFL) case, with noises added additively or post-nonlinearly.
1. Updated FOFC to remove bugs and streamline.
1. Updated Mimbuild to remove bugs and streamline.

Small fixes:

1. Added option to do sampling without replacement to the bootstrap editor in the interface.
1. Updated the calculation of the median of an array.
