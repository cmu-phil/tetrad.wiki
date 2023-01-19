In recent Mac OS's, there are some security blocks put up that prevent Java jars from behaving as expected, and file saving and loading is restricted to the user directory (/usr/[your username]). Hopefully these can be solved in the future, but for now there is one important workaround that solves the issues entirely:

* Do not open Tetrad by double clicking the jar or right clicking and selecting Open With...!!!!!

* Instead open a Terminal window and, after installing Java and downloading the Tetrad launch jar, cd (change directory) to the directory the [name of Tetrad launch file]-launch.jar is in, and type:

java -jar [name of Tetrad launch file]-launch.jar

E.g.:

java -jar tetrad-gui-7.1.3-1-launch.jar