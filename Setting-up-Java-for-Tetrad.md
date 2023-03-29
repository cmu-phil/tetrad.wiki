First, click [here if you're already an **expert** at installing Java and want some tips](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Java-for-Tetrad--For-Experts).

If you've got to this sentence, we'll assume you are **not an expert**!

If you're already an expert at setting up Java, [see some tips here](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Java-for-Tetrad--For-Experts). 

For this page, we will assume you're new to it.

Some background:

* The abbreviation "JDK" stands for "Java Development Kit" and includes a JRE ("Java Runtime Environment"). Installing a JDK ("Java Development Kit") will install Java on your machine.
* Java JDKs are offered by various companies--Oracle, Amazon ("Corretto"), Eclipse ("Tumerin"), etc. For more options, see [see the expert tips](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Java-for-Tetrad--For-Experts). 
* Version number for Java may include different integers separated by periods, indicating subversions--e.g., 9.1, 9.1.2, etc.; the "major version" is the first number in this period-separated list--for these examples, "9".
* Major versions for Java range from 8 (also called "1.8") up. The current major version is 17 for most companies, though more recent major versions are also available. 
* You could have a Mac operating system, a Windows operating system, or a Linux operating system; the installation instructions will depend on your operating system.

There is currently a software conflict for major version 8 (= 1.8) for data loading in Tetrad, so to load data in Tetrad (in the interface, say), a higher major version of Java will need to be installed--major version 9 or higher.

You may already have a JDK installed on your machine from one of these companies with a major version of 9 or higher, in which case you only need to do a further installation if you want to update your Java.

So...

## First, check the version to see if you already have Java with a version greater than or equal to 9

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or [Linux](https://www.makeuseof.com/how-to-open-terminal-in-linux/#:~:text=Use%20Keyboard%20Shortcuts%20to%20Open,use%20on%20your%20Linux%20desktop.) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```
If a Java JDK is installed, this will print out possibly the company whose JDK it is (e.g., "Redhat," "Windows," "Amazon," "Eclipse," etc.) or the name of the JDK type if that's available (for instance, "Corretto" or "Tumerin," possibly "OpenJDK"), and print the version number of the JDK (for example, "1.8", "8.2", "10.5.3", etc.).

If you have version 1.8 (= version 8), you must install a newer version to run Tetrad (version 9 or higher) to get Tetrad data loading to work. (If you don't care about data loading, it doesn't matter.) You can install the latest version with long-term support (LTS) to get the most recent updates, no matter which version you use.

If you already have a version with a version number greater than or equal to 9 (e.g., 9.2, 11.5, 17.32), you do not need to install a new version of Java, though you can if you like. If you're worried that the latest bug fixes have been done, you can install the latest version with long-term support.

You may close the terminal window using the usual method for closing windows on your machine.

## If not, or if this is your first time doing this, we suggest installing a JDK from Oracle.

Oracle's JDK has been a standard for many years, so we recommend an Oracle JDK installation with the latest version number and long-term support (LTS).

You should only select the ARM chip type if your machine has an ARM (AMD, aarch64, Apple M1) chip. This is unnecessary, but if you have an ARM chip, this will give a performance boost. You must check your machine specs for this. If you choose the ARM option and you don't have an ARM chip on your machine, Java will not work.

You must go to the Java Downloads page for Oracle to do the Java installation. When you go there, remember to follow these instructions:

1. Please do not click the "Java for Consumers" button, as it does not pertain to setting up Java for Tetrad.
1. Click on the major version of the JDK you'd like to download ("Java 20" or "Java 17", for example)
1. Click on the name of your operating system type (Linux, Mac, Windows)
1. Finally,
    * For Mac, select the "x64 DMG Installer" option.
        * If you have an ARM processor, you may optionally select the "Arm 64 DMG Installer" option instead.
        * Click on the corresponding file name to download it.
        * After downloading, double-click on the file (where you've downloaded it to) and follow the instructions in the window that comes up
    * For Windows, select the "x64 MSI Installer" option. 
        * You may optionally prefer the "x64 Installer" option if you prefer installing using ".exe" files; both should work
        * Click on the corresponding file name to download it
        * After downloading, double-click on the file (where you've downloaded it to) and follow the instructions in the window that comes up
    * For Linux--if you're installing on Linux, we recommend that you look at our [expert installation page](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Java-for-Tetrad--For-Experts)

To go to the Oracle Java Downloads site, click this link:

* [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)
