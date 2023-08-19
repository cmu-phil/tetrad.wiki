Opinions by (B) Bryan (J) Joe (P) Peter (C) Clark

Algorithms.
1. Implement the Perkovic adjustment set algorithm. 
    - (B) Other packages do estimation better. Try to make Tetrad more consistent with other packages.
    - (B) Long-term goal, try to find stuff that's _good_ to put in Tetrad.
1. Code up Biwei’s general score for Tetrad.
    - (B) Good.
1. Include the IGES algorithm in Tetrad.
    - (B) Bryan may do this. I could just put a parameter in FGES to go to IGES.
1. Include instance-specific GES. (Talk to Greg about this.)
1. Try again to put TwoStep in Tetrad??? 
    - (J) Still might be too much linear algebra for Java, though I could look at it again
1. Include the PCP algorithm in Tetrad.
    - (B) No.
    - (B) No. Bootstrapping may already be sufficient.
1. Recode DM Search and add it to the interface. (This algorithm finds latent structure between inputs and outputs.)
    - (B) No. Legacy code problems and probably no one ever using the algorithm.
    - (J) Might be able to recode it from scratch following the article.
1. Fix the linear unmixing algorithm and add it to the interface (an algorithm that decomposes linear mixtures in their component distributions).
    - (B) It Seems to be someone else's problem than Joe's. (C) Practical algorithm. Madelyn should have code.'
    - (J) I checked, and we still have that branch in GitHub...
1. Add GIN
    - (J) Causal-learn already has GIN; can we improve over that?

Interface.
1. Output images in PDF format. (Ruben)
1. Add a gadget to check ground truth as a knowledge file. (Lizzie)
1. Put the functionality back in the GUI, allowing you to run multiple datasets using the same search box. (...estimator...etc.) (Peter)
1. Add a display of adjustment sets to the interface. (Peter)
1. Add Conditional Gaussian PM, IM, and Estimator. (Clark)
1. Code up a gadget that lets you type in a specific list of conditional independence facts for use in search, perhaps closed under specific graphoid axioms.
1. Put algorithm comparison into the interface (Clark)
1. Bayes time series parameterization (Clark)
1. Add IM for times series with latent variables (Clark)
1. Figure out how to put elapsed time into the interface. (Joe)

Documentation.
1. Update the data reader documentation and causal command documentation.
1. Move the Tetrad manual to ReadTheDocs.

Other.
1. Think about updating our discrete scores according to the presentation Clark found (in the #random channel).
1. Generally, improve parallelization throughout the codebase.
1. Do operations pipelines in a way accessible to the command line, like CFCI, with an initial graph from BOSS output.
    - (J) Should do for the next release. I need to think it through so the interface is intuitive.
1. Plates interface for sessions.
1. Implement a better way to download and run the Tetrad GUI on a Mac.
1. Collect usage statistics for Tetrad, causal-cmd.