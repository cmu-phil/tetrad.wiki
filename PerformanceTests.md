The class PerformanceTests contains some basic tests of various algorithms that allow their performance to be tested. The number of variables can be increased to whatever you want, as with the number of samples. In most cases, the density of the graph can be controlled as well.

To run a test, first run the Maven lifecycle->package command, which will generate an executable jar. Then issue a command like this, at the command line, from the Tetrad directory:

java -cp target/tetrad-5.2.2-SNAPSHOT-ejar.jar edu.cmu.tetrad.performance.PerformanceTests PC 1000 1.0 500 0.001

This command is long, but you can just copy and paste it and modify the parameters to your liking. You will have to adjust the version of the jar. This command runs the PC algorithm with 1000 variables, 1.0 edges per node, 500 samples, and alpha = 0.001, for the Fisher Z independence test.



