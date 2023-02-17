This is a bug fix release; Fixing some issues reported in 7.2.0 since release.

1. FGES would pop up an irrelevant message if you tried to run it in the interface; fixing this.
1. (Coding.) The external graph API required setting two different methods; switched to just setting the algorithm, which can be set as setExternalGraph(SingleGraphAlg(externalGraph)).
1. Added exception for GRaSP and BOSS knowledge in case a permutation satisfying knowledge cannot be found.
1. Fixing initial knowledge sort order for GRaSP and BOSS.
1. Debugged ability in causal-command to specify an external graph, in version 1.6.0 and above.
