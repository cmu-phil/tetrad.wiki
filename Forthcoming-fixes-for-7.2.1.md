This is a bug fix release; Fixing some issues reported in 7.2.0 since release.

1. FGES would pop up an irrelevant message if you tried to run it in the interface; fixed this.
1. (Coding.) The external graph API required setting two different methods; switched to just setting the algorithm, which can be set as setExternalGraph(SingleGraphAlg(externalGraph)).
1. Added exception for GRaSP and BOSS knowledge in case a permutation satisfying knowledge cannot be found.
1. Fixed initial knowledge sort order for GRaSP and BOSS.
1. Fixed a problem with launching snapshot versions from the command line using java -jar.
1. In the interface, displaying a message if knowledge is supplied but the selected algorithm does not use knowledge.
1. CStaR was missing from the manual; fixed.
1. The descriptions for CStaR, GRaSP-FCI, and IMaGES did not appear in the interface; fixed.
1. Removing experimental BOSS-MB from the interface since it's based on an outdated BOSS.
1. FOFC and FTFC were not available for covariance matrices; fixed.
1. Fixed an issue preventing Cov matrix==>SEM Estimator<==SEM PM from succeeding.
1. Found a counterexample to BPC for a very simple problem, so for now removing BPC from the interface until it can be looked at in more detail.