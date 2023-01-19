In recent Mac OS's, there are some security blocks put up that prevent Java jars from behaving as expected. Hopefully these can be solved in the future, but for now two bits of advice:

* When opening Tetrad by double clicking, you will get a security warning. You need to close this box and then go to Apple Menu->System Settings->Privacy and Security and click "Open Anyway". In MacOs Ventura, you will need to scroll down to find this button.

* If you need to open a data file and have launched Tetrad this way, you will need to move the data file to the user directory (/user/[your username]) and inside of Tetrad, open it from there. Other directories are not accessible.

Alternatively, you can launch Tetrad from the command line in a terminal. Open Terminal, and cd to the directory where the Tetrad jar is located, and type

java -Xmx[g]G [name of Tetrad launch file].jar

You can use tab complete for the name of the file. "[g]" is the number of gigabytes you wish to allocate for RAM. Then you will not have these security issues.

If more security issues come up, I'll come back and add more details to this page. -JR