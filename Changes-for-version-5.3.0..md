This version is mainly about the conversion of Tetrad from an Ant-based project (of 15 years) to an open-source Maven-based project.  

We plan to release this version on November 30, 2015.

There are many code-level changes; the interested party is encouraged to look at the issues in the issue tracker that we have marked for this release. The most important of these is that we have converted the repository into a multi-module format, with the module lib-tetrad being the "model" code and the module tetrad being the "view" code, both referred to by tetrad-parent.

Due to problems introduced in recent refactorings, LiNG and LiNGAM are being taken out of the interface until they can be reimplemented, hopefully soon.

New features:

DMSearch -- searches for endogenous latent structure, on the assumption that input/output variables are known, and the true causal structure is simply connected. For more details see: "What Is Going on Inside the Arrows? Discovering the Hidden Springs in Causal Models" by Alexander Murray-Watters & Clark Glymour, Philosophy of Science, 2015.

Misclassifications -- displays a confusion matrix of edge types for two graphs with the same nodes. In the Comparisons box.

Bug fixes:

- FOFC was not scaling well with sample size.

- EM Bayes Estimator was also hanging, this time for models with latents in them (the case it should handle).

- The Graph Properties dialog was not returning with dense graphs, due to a problem with checking cycles. We changed the method for this.

- One of the matrix libraries we were using, Matrix Toolkits for Java, was incompatible with 64 bit Windows; instances of this have been removed.

- Tetrad Command was throwing an exception when running the PC algorithm.

- We have fixed a problem several people noticed with loading multiple data sets, where only the first data sets would be loaded multiple times.
