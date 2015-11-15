This version is mainly about the conversion of Tetrad from an Ant-based project (of 15 years) to an open-source Maven-based project. There are many code-level changes; the interested party is encouraged to look at the code and issues in the issue tracker that are marked for this release. These should stabilize soon. 

No major new features have been added.

We plan to release this version (i.e. stop publishing snapshots) on November 30, 2015.

Some specific (code-level) changes are as follows:

- In accordance with Maven tradition, version numbers will change from the format a.b.c-d to a.b.c going forward, with snapshots. We will start this with the version 5.3.0. All interim builds will be "snapshot" builds, as with the Maven model.

- Javadocs will now be generated as part of the lifecycle site goal. Most of the formatting errors for these have been fixed, though warnings are still issued due to missing or incomplete @param tags.

- (Almost) every class now has a class-level doc.

- (Almost) all classes that should not have been part of the public build have been removed. These mostly included dead code, but there were a few classes that were experimental. There are still a few experimental classes in the build; hopefully these will be removed soon and put in forks.

- The PerformanceTests class has been cleaned up for general use.

- Since the publication model has been changed to a Maven model, this affects how the Tetrad application is built and launched. For release versions, Java Web Start scripts will be written (by hand) and jars signed; for snapshot versions, it will be assumed that the user will be able to launch an executable jar on their machine.

A few bugs have been fixed.

- FOFC was not scaling well with sample size; this has been fixed.

- EM Bayes Estimator was also hanging, this time for models with latents in them (the case it should handle). The root cause of this was fixed.

- The Graph Properties dialog was not returning with dense graphs, due to a problem with checking cycles. The method for checking cycles was changed, and this is fixed. Unfortunately, for the moment, an example cycle is not printed; this will have to be added later (using a faster method).
