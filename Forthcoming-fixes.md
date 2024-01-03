Updates since 7.6.1

1. Sped up m/separation/dseparation.
1. Added a tool to let users check violations of knowledge for a graph.
1. Removed BIC stamping for discrete searches, which was causing confusing messages that discrete searches were "expecting continuous data."
1. Added a parameter to chi-square to specify minimum edge count per conditional table, as a fraction of the number of cells in the table. Appropriately set, this allows defined p-values (i.e., not NaN) for the ChiSquare test to approximate a Uniform distribution under the null.