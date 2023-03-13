We met and decided to do these issues!

Python.
1. DONE: We made a Python project, [py-tetrad](https://github.com/cmu-phil/py-tetrad), that shows how to use JPype to incorporate arbitrary Tetrad code into a Python workflow.
1. We should update our Python algorithm comparison tool, [algocompy](https://github.com/cmu-phil/algocompy), to allow comparisons of algorithms cross-platform. This will be a Python wrapper for the [causal-compare](https://github.com/bd2kccd/causal-compare), which was just updated.

R?
1. We maybe should consider incorporating Tetrad into R as an update to the old [r-causal](https://github.com/bd2kccd/r-causal). I started working on this a little.

---

Also currently underway.
1. BOSS, a revision of GRaSP that scales better, and some related algorithms.
1. Alternative, possibly more accurate FCI-like LV algorithms (like GRaSP-FCI).
1. Score-based LV algorithm.
1. Figure out how to put elapsed time into the interface. (Currently, you need to look at the console output for it.)

---

Opinions by (B) Bryan (J) Joe (P) Peter (C) Clark

Algorithms.
1. Implement the Perkovic adjustment set algorithm. 
    - (B) Other packages do estimation better. Try to make Tetrad more consistent with other packages.
    - (B) Long-term goal, try to find stuff that's _good_ to put in Tetrad.
1. Double-check the code in Tetrad for KCI against causal-learn.
    - (B) Good.
1. Code up Biwei’s general score for Tetrad.
    - (B) Good.
1. Include the IGES algorithm in Tetrad.
    - (B) Bryan may do this. I could just put a parameter in FGES to go to IGES.
1. Include instance-specific GES. (Talk to Greg about this.)
1. Make a faster version of LiNGAM. (The one in Tetrad can only go up to about ten variables.) I guess DirectLiNGAM.
    - (B) Vote for DirectLiNGAM.
1. Fix LING and put in causal-cmd. (This is the linear/NG cyclic algorithm.)
1. Try again to put TwoStep in Tetrad??? 
    - (J) Still might be too much linear algebra for Java, though I could look at it again
1. Fix ION and IOD (?) algorithm and put it in the interface. (This is an overlapping datasets algorithm using conditional independence testing.)
    - (P) The one that assumes all PAGs are compatible maybe not be worth doing.
    - (C) Uninformative, pretty useless.
1. Include the PCP algorithm in Tetrad.
    - (B) No.
    - (B) No. Bootstrapping may already be sufficient.
1. Recode DM Search and add it to the interface. (This algorithm finds latent structure between inputs and outputs.)
    - (B) No. Legacy code problems and probably no one ever using the algorithm.
    - (J) Might be able to recode it from scratch following the article.
1. Fix the linear unmixing algorithm and add it to the interface (an algorithm that decomposes linear mixtures in their component distributions).
    - (B) It Seems to be someone else's problem than Joe's. (C) Practical algorithm. Madelyn should have code.'
    - (J) I checked, and we still have that branch in GitHub...

1. Add GIN.


Interface.
1. Output images in PDF format.
1. Add a plot matrix display (i.e., a matrix of histograms and scatterplots, as in R).
1. Add a gadget to check ground truth as a knowledge file.
1. Put the functionality back in the GUI, allowing you to run multiple datasets using the same search box. (...estimator...etc.)
1. Improve the generalized SEM PM interface to make it more intuitive.
1. Add a display of adjustment sets to the interface.
1. Add Conditional Gaussian PM, IM, and Estimator. (Some work was done on this, you need to survey and complete it.) Als, with conditional gaussian PM, allow simulations of mixed data with specific variable definitions (i.e., continuous or discrete with pre-set numbers of categories).
    * We still have Kong's old branch, which could be used as a starting point, though the work needed to be completed.
1. Code up a gadget that lets you type in a specific list of conditional independence facts for use in search, perhaps closed under specific graphoid axioms.
1. Bayes time series parameterization.
1. Add IM for times series with latent variables.
1. Convert Tetrad GUI over to using Java FX.
1. After a bootstrapping operation, add an option to swap between bootstrapped output visualizations modes: {preserved, highest, majority}.
1. Put algorithm comparison into the interface.


Documentation.
1. Update the data reader documentation and causal command documentation.
1. Move the Tetrad manual to a friendlier format, like causal-learns.

Other.
1. Think about updating our discrete scores according to the presentation Clark found (in the #random channel).
1. Generally, improve parallelization throughout the codebase.
1. Extract a Tetrad library for more general use elsewhere.
1. Do operations pipelines in a way accessible to the command line, like CFCI, with an initial graph from BOSS output.
    - (J) Should do for the next release. I need to think it through, so the interface is intuitive.
1. Coordinate with causal-learn (Python). For overlapping codes, there should be no discrepancy.
1. Implement a better way to download and run the Tetrad GUI on a Mac.
1. Collect usage statistics for Tetrad, causal-cmd.