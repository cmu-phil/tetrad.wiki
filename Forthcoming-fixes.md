Fixed since 7.4.0

1. Added a parameter to BOSS to permit optional inclusion of the BES step.
1. Added a method in Paths to calculate the maximal cliques in a graph using the Brom-Kerbosch algorithm.
1. Cleaned up PC, CPC, FAS, PcCommon, and other related classes in the search and algcomparison packages. Their parameters are slightly different now, so please pay attention to the new ones when using them.
1. Removed PcMax and added a parameter in PC to use the Max-P heuristic for orient colliders.
1. For PC, setting 'maxP' as defaulting to false, 'stable' to false, and 'prevent cycles' to false.
1. Changed 'aggressively prevent cycles' to 'meekPreventCycles' throughout the code.
