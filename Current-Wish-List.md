We decided to do these issues!

Python and R.
    - (B) Maybe put some effort into making the Python and R workflows easier so it's not a deal-breaker.
    - (B) Get documentation updated so that someone who wants to run Tetrad algorithms in Python can do so. (Temporary solution.)
    - (J) See if JavaBridge is less buggy now.
1. IN PROGRESS: We made a Python project, [py-tetrad](https://github.com/cmu-phil/py-tetrad), that shows how to use JPype to incorporate arbitrary Tetrad code into a Python workflow.
1. IN PROGRESS: In some cases, we need to adjust Tetrad to make it easier to call from py-tetrad.
1. IN PROGRESS: We will update our Python algorithm comparison tool, [algocompy](https://github.com/cmu-phil/algocompy), to allow comparisons of algorithms cross-platform.
1. We need to think of how to incorporate Tetrad into R, as an update to the old [r-causal](https://github.com/bd2kccd/r-causal)

---

(B) Bryan (J) Joe (P) Peter (C) Clark

Underway currently.
1. BOSS, a revision of GRaSP that scales better, and some related algorithms.
    - Bryan and Joe are currently working on this.
1. Alternative possibly more accurate FCI-like LV algorithms (like GRaSP-FCI).
    - Bryan, and Joe currently working on this.
1. Score-based LV algorithm.
    - Bryan is working on this.
1. Figure out how to put elapsed time into the interface. (Currently, you need to look at the console output for it.)
1. Fix BPC--DONE!
    * (J) If the (legacy) code needs to be refactored to be comprehensible, that is a large project.

Algorithms.
1. Implement Perkovic adjustment set algorithm. 
    - (B) Other packages do estimation better. Maybe try to make Tetrad more consistent with other packages?
    - (B) Long-term goal, maybe, try to find stuff that's _good_ to put in Tetrad maybe?
1. Double-check the code in Tetrad for KCI against causal-learn.
    - (B) Good.
1. Code up Biwei’s general score for Tetrad.
    - (B) Good.
1. Include the IGES algorithm in Tetrad.
    - (B) Bryan may do this. Could just put a parameter in FGES to go IGES.
1. Include instance-specific GES. (Talk to Greg about this.)
1. Make a faster version of LiNGAM. (The one in Tetrad can only go up to about 10 variables.) I guess DirectLiNGAM.
    - (B) Vote for DirectLiNGAM.
1. Fix LING and put in causal-cmd. (This is the linear/NG cyclic algorithm.)
1. Try again to put TwoStep in Tetrad??? 
    - (J) Still might be too much linear algebra for Java, though could look at it again
1. Fix ION, IOD (?) algorithm and put it in the interface. (This is an overlapping datasets algorithm using conditional independence testing.)
    - (P) The one that assumes all PAGs are compatible, maybe not worth doing.
    - (C) Uninformative, pretty useless.
1. Include the PCP algorithm in Tetrad.
    - (B) No.
    - (B) No. Bootstrapping may already be sufficient.
1. Recode DM Search and add it to the interface. (This is an algorithm for finding latent structure between inputs and outputs.)
    - (B) No. Legacy code problems and probably no one ever using the algorithm.
    - (J) Might be able to recode it from scratch following the article.
1. Fix the linear unmixing algorithm and add it to the interface (that is, an algorithm that decomposes linear mixtures in their component distributions).
    - (B) Seems to be someone else's problem than Joe's to solve. (C) Valuable algorithm. Madelyn should have code.'
    - (J) I checked, we do have that branch still in GitHub...

1. Add GIN.


Interface.
1. Output images in PDF format.
1. Add a plot matrix display (i.e., a matrix of histograms and scatterplots, as in R).
1. Add a gadget to check ground truth in the form of a knowledge file.
1. Put the functionality back in the GUI that allows you to run multiple datasets using the same search box. (...estimator...etc.)
1. Improve the generalized SEM PM interface to make it more intuitive.
1. Add a display of adjustment sets to the interface.
1. Add Conditional Gaussian PM, IM, and Estimator. (Some work was done on this, need to survey and complete it.) Als, with conditional gaussian PM, allow simulations of mixed data with specific variable definitions (i.e., continuous, or discrete with pre-set numbers of categories).
    * We do still have Kong's old branch still, could be used as a starting point, though the work was very unfinished.
1. Code up a gadget that lets you type in a specific list of conditional independence facts for use in search, perhaps closed under specific graphoid axioms.
1. Bayes time series parameterization.
1. Add IM for times series with latent variables.
1. Convert Tetrad GUI over to using Java FX.
1. Add an option to swap between bootstrapped output visualizations modes: {preserved, highest, majority} after a bootstrapping operation has been done.
1. Put algorithm comparison into the interface.


Documentation.
1. Update the data reader documentation and causal command documentation.
1. Move the Tetrad manual to a nicer format, perhaps like causal-learn’s.

Other.
1. Think about updating our discrete scores according to the presentation Clark found (in the #random channel).
1. Generally, improve parallelization throughout the codebase.
1. Extract a Tetrad library for more general use elsewhere.
1. Do pipelines of operations in a way that's accessible to the command line, like CFCI with an initial graph from BOSS output.
    - (J) Should do for the next release. Need to think it through so the interface is intuitive.
1. Coordinate with causal-learn (Python). For overlapping codes, there should be no discrepancy.
1. Implement a better way to download and run the Tetrad GUI on a Mac.
1. Collect usage statistics for Tetrad, causal-cmd.