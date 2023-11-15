Updates since 7.6.2

--NONE--

Updates for 7.6.1 (hotfix):

1. Fixed a bug introduced in 7.6.0 where, for tiered knowledge, too many edges were forbidden per tier.
1. Fixed an issue in a snapshot build (not 7.6.0) where you couldn't make a Tiers and Edges editor if you put a knowledge box on the workbench and double-clicked it.
1. Adding an instruction in the Markov Checker editor that the contents of the table can be copied and pasted into Excel.
1. Fixed a backward compatibility issue with 7.5.0 for knowledge.
1. Stamping CPDAG algorithms with both the score used to generate them (where applicable) and standard BIC.
1. Changed the name of PC-LiNGAM to BOSS-LiNGAM.
1. Fixed problem with BOSS, GRaSP, etc. code hanging with constant columns.
1. [Code] Added code to py-tetrad to run the Markov Checker, which required moving the enum ConditioningSetType to a higher level.
