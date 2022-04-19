STUFF WE ALREADY KNOW STILL NEEDS TO BE DONE IN TETRAD

LOW HANGING FRUIT:
1. Find a way to pass a score into the IMaGES algorithms so we can get rid of IMaGES continuous and IMaGES discrete.
1. Output PNG files in PDF format.
1. Finish cleaning up CStaR and putting it into the interface.
1. Think about updating our discrete scores according to the presentation Clark found (in the #random channel).
1. Coordinate with causal-learn (Python). For overlapping code, there should be no discrepancy.
1. Double check code in Tetrad for KCI.

NEW ALGORITHMS/FEATURES:
1. Clean up and simplify the API for handling time series data (partially done).
1. Code up Biwei’s general score for Tetrad.
1. Code up a gadget that lets you type in a specific list of conditional independence facts for use in search, perhaps closed under specific graphoid axioms.
1. Add a plot matrix display (i.e., a matrix of histograms and scatterplots, as in R).
1. Fix LING and put it in the interface. (This is the linear/NG cyclic algorithm.)
1. Fix ION algorithm and put it in the interface. (This is an overlapping datasets algorithm using conditional independence testing.)
1. Fix DM Search and add it to the interface. (This is an algorithm for finding latent structure between inputs and outputs.)
1. Fix the linear unmixing algorithm and add it to the interface (that is, an algorithm that decomposes linear mixtures in their component distributions).
1. Make a tool to help users check causal Markov and faithfulness conditions for a model.
1. Generally, improve parallelization throughout the codebase.
1. Add a gadget to check ground truth in the form of a knowledge file.
1. Add Conditional Gaussian PM, IM, estimator. (Some work was done on this, need to survey and complete it.)
1. With conditional gaussian PM, allow simulations of mixed data with specific variable definitions (i.e., continuous, or discrete with pre-set numbers of categories).
1. Add a display of adjustment sets to the interface.
1. Add new specific types of general simulations. (Not sure the types here, just that the general simulator can in some cases not be maximally helpful AHEM!).
1. Move the Tetrad manual to a nicer format, perhaps like causal-learn’s.
1. Make a faster version of LiNGAM. (The one in Tetrad can only go up to about 10 variables.)
1. Add IM for times series with latent variables.
1. Convert Tetrad GUI over to using Java FX. (This is important; the interface now uses Swing, which has been outdated for least two decades now.)
1. Bayes time series parameterization.
1. Improve the generalized SEM PM to make it more intuitive.
1. Include the PCP algorithm in Tetrad.
1. Include the IGES algorithm in Tetrad.

