Fixed since 7.4.0

1. Added a parameter to BOSS to allow optional inclusion of the BES step.
1. Added a method in Paths to calculate the maximal cliques in a graph using the Brom-Kerbosch algorithm.
1. Cleaned up PC, CPC, and PC-Max parameters in the search package. 
1. For PC, setting 'maxP' as defaulting to false, 'stable' to false, and 'prevent cycles' to false.
1. Changed 'agressivelyPreventCycles' to 'meekPreventCycles' throughout the code.
1. Added PC Heuristic Type (was FAS Heuristic Type) to PC, CPC.