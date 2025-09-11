Changes for version 7.6.9.

New features:

1. Added new options for cyclic SEM initialization (Fixed Radius and Product Capped) with parameters exposed in the interface and config, ensuring stable simulation of feedback loops.
1. Improved Fisher Z independence test by adding Ledoit–Wolf shrinkage and a dedicated ridge option, producing more reliable results in cyclic settings.
1. Enhanced CCD and related algorithms: stable SEM initialization plus shrinkage-based Fisher Z now yield correct behavior on the canonical 4-node cyclic model.
1. Updated configuration defaults and interface controls to include cyclic parameters (CYCLIC_RADIUS, CYCLIC_MAX_PROD, CYCLIC_COEF_STYLE) with conservative values pre-set.
1. Revised Fisher Z regularization handling by separating ridge and pseudoinverse modes for greater clarity and control.
1. Expanded unit tests to cover expected vs. spurious independencies in cyclic SEMs, improving robustness of regression checks.

