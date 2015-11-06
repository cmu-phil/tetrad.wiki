The class PerformanceTests contains some basic tests of various algorithms that allow their performance to be tested. The number of variables can be increased to whatever you want, as with the number of samples. In most cases, the density of the graph can be controlled as well.

There are two ways to run the performance tests. The first way is to adjust the parameters the way you want them in the main method of 

edu.cmu.tetrad.performance.PerformanceTests 

and run the main method with no parameters. This is convenient if you're running it in an IDE like IntelliJ and is very easy to do. At the command line, first run the Maven lifecycle->package goal to generate an executable jar and then issue this command:

java -cp target/tetrad-5.2.2-SNAPSHOT-ejar.jar edu.cmu.tetrad.performance.PerformanceTests

You will have to adjust the version of the jar. Results will be placed into a folder called "performance" in the Tetrad directory. The second way is to supply parameters at the command line. An examination of the PerformanceTests code will show how to do this; here's an example:

java -cp target/tetrad-5.2.2-SNAPSHOT-ejar.jar edu.cmu.tetrad.performance.PerformanceTests PC 1000 1.0 500 0.001

This command is long, but you can just copy and paste it and modify the parameters to your liking. This command runs the PC algorithm with 1000 variables, 1.0 edges per node, 500 samples, and alpha = 0.001, for the Fisher Z independence test and places results in a directory called "performance" inside the tetrad directory.


