Updates since 7.6.3

1. Added elapsed wall time of algorithm run to the Stats List editor if a GeneralAlgorithmRunner is a parent of it.
1. Updated the manual so that in the Search box in the interface all algorithms, tests, and scores have documentation.
1. Added a method to MarkovCheck to print out a Markov check result as a string for use in Causal Command.
1. Resolved all JavaDoc warnings.
1. Made the handling of threads more uniform, using a ForkJoinPool for everything. (This may need to be optimized.) A new ForkJoinPool is now created for each algorithm run, allowing all threads for that pool to be stopped by calling shutdownNow() on the pool.
1. Replaced special handling of the single-thread case where possible with a new ForkJoinPool with 1 thread.
1. As a result, fixed a long-standing bug in the interface where clicking the stop button would not stop all threads associated with a multi-threaded algorithm.