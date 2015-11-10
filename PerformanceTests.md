The class PerformanceTests contains some basic tests of various algorithms that allow one to test their performance. You can increase the number of variables to whatever you want, along with the number of samples. In most cases, the density of the graph can be controlled as well.

To run the performance tests, at the command line, first run the Maven lifecycle->package goal to generate an executable jar and then issue this command:

java -cp target/tetrad-5.2.2-SNAPSHOT-ejar.jar edu.cmu.tetrad.performance.PerformanceTests

You will have to adjust the version of the jar. The program will place results into a folder called "performance" in the Tetrad directory. The second way is to supply parameters at the command line. An examination of the PerformanceTests code will show how to do this; here's an example:

java -cp target/tetrad-5.2.2-SNAPSHOT-ejar.jar edu.cmu.tetrad.performance.PerformanceTests PC 1000 1.0 500 0.001

You can copy and paste this command and modify the parameters to your liking. This command runs the PC algorithm with 1000 variables, 1.0 edges per node, 500 samples, and alpha = 0.001, for the Fisher Z independence test and places results in a directory called "performance" inside the tetrad directory.

You can also run performance tests can also in IntelliJ IDEA by adjusting the program parameters of PerformanceTests.

