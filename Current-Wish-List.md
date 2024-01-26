## Extracted to-do list 2023-1-25, to finish by 2023-3-31:

1. Add support for the BIF format http://simd.albacete.org/supplements/FastCHC.html
    1. Aim to load the discrete BNs in BIF format on this page: https://www.bnlearn.com/bnrepository/
    1. Aim to save Bayes IMs in this same format
1. Fix the issue with the Processing button not following the monitor when the app is moved from one monitor to another
    1. This works on Windows, which was the original worry
    1. The comment was that another dialog doesn't behave this way.
1. Add Markov Checker function to rpy-tetrad
1. Add Markov Checker function to Causal-Command (Kevin)
1. Put algorithm comparison into the interface
1. Dynamic table for Bayes estimator
1. Making knowledge a parent of the random graph generator
1. Pip-install for py-tetrad
1. Put elapsed time into the interface
1. Make a legal PDAG/CPDAG method
1. Output images in PDF format

## All requested items--If I'm leaving something out, let me know...

1. Requested by end-users (top priority):
    1. Add support for the BIF format http://simd.albacete.org/supplements/FastCHC.html
        1. I've been using the ALARM network BIF; I could start by trying to load and save in that format.
    1. Fix the issue with the Processing button not following the monitor when the app is moved from one monitor to another
        1. May be fixed now, need to test
    1. Add methods to rpy-tetrad, py-tetrad, and Causal Command to allow Markov Checker to be run on <graph, data> pairs
1.  Requested by Peter:
    1. Make a gadget to compare search results in a table.
    1. Add adjustment set gadget
    1. Put functionality back in the interface to allow you to run multiple algorithm results.
        1. JR - Hmm... the algorithm comparison tool does this. Also, you can do it in py-tetrad and rpy-tetrad.
        1. Now, Clark's suggestion of putting the algorithm comparison tool in the interface makes a lot of sense. Machines are bigger now; I think we can allocate more RAM by default. It seems there are now two votes for that.
1. Requested by Bryan @Bryan, do you still want to do these things? In Tetrad or in Python?
    1. IGES
    1. Plates interface
    1. Operation pipelines in the interface
1. Requested by Clark:
    1. Unmixing algorithm
        1. Madelyn sent the code
        1. Look at Strobl
        1. Also, Xinghua–uses UMAP to demix the data into cell types
    1. Add knowledge of unobserved confounding.
    1. Allow/disallow bidirected edges between tiers
    1. Biwei’s general score
    1. Two Step
        1. We may still not have the necessary linear algebra functions to do this in Java. This is Matlab code.
    1. PCP
        1. I got some downvotes for this. Let me ask Peter.
    1. DM
    1. GIN
        1. This is already in causal-learn; do we need it in Tetrad as well?
    1. Conditional Gaussian PM, IM
    1. Put algorithm comparison into the interface
        1. This may be something I could do now (I couldn't easily before)
    1. Bayes time series parametrization
    1. IM for time series with latent variables
    1. Usage statistics
1. Requested by Joe
    1. Dynamic table for Bayes estimator
        1. Would like to do this one. Would be very useful.
    1. New tests/scores for “more general” cases
    1. Make knowledge a parent of the random graph generator
        1. Low-hanging fruit
    1. Pip-install for py-tetrad
        1. Should do
    1. Put elapsed time into the interface
        1. Started to do this before; there may be support for it already
    1. Make a legal PDAG/CPDAG method
        1. Need to do this for the Markov checker paper
    1. Input a specific list of conditional independence facts closed under selected graphoid axioms
    1. Update the data reader documentation and causal command documentation.
    1. Move the Tetrad manual to ReadTheDocs
    1. Apple signing of jars
        1. Not sure about this anymore; no one complains currently... need some votes for it
1. Requested by Ruben
    1. Output images in PDF format
        1. Could be easy, don't know.
