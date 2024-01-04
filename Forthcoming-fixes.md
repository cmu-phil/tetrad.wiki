Updates since 7.6.1

1. Sped up m/separation/dseparation.
1. Added a tool to let users check violations of knowledge for a graph.
1. Removed BIC stamping for discrete searches, which was causing confusing messages that discrete searches were "expecting continuous data."
1. Added a parameter to chi-square to specify minimum edge count per conditional table, as a fraction of the number of cells in the table. Appropriately set, this allows defined p-values (i.e., not NaN) for the ChiSquare test to approximate a Uniform distribution under the null.
1. Refactored the Chi-Square test with an eye (see above) toward getting uniformity of p-values under the null.
1. Made G-Square an option in ChiSquareTest and got rid of the previous GSquare class.
1. Adding the isValid parameter to independence results in case an algorithm wants to use this information. A result is invalid if the test cannot determine whether the result is 'dependent' or 'independent.'