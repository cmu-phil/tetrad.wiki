We show here how to install a version of Java on your machine that will work for running [Tetrad](https://github.com/cmu-phil/tetrad).

Date of last edit: 2023/03/29

Some considerations:

* The abbreviation "JDK" stands for "Java Development Kit" and includes a JRE ("Java Runtime Environment"). Installing a JDK ("Java Development Kit") will install Java on your machine.
* Versions for Java range from version 8 (also called "1.8") up. The current version is typically 17, though more recent versions are also available. Version numbers may include different integers separated by periods, indicating subversions--e.g., 9.1, 9.1.2, etc.
* There is a software conflict for Java version 1.8 (= version 8) for data loading in the Tetrad, so to load data in Tetrad (in the interface, say), a higher version of Java will need to be installed-9 or higher.
* Java JDKs are offered by various companies--Oracle, Amazon ("Corretto"), Eclipse ("Tumerin"), etc. For a variety of options, see the "Expert" section below. You may already have a JDK installed on your machine from one of these companies of version 9 or higher. If not, you can install a version from the Oracle company; we will give instructions.
* You may have a Mac computer, a Windows computer, or a Linux computer, and the installation instructions will depend on which type of machine you have.
* If you're installing Java on a recent Mac, it will automatically use the JDK with the highest version number on your machine unless instructed to use a different version by [setting JAVA_HOME](https://www.baeldung.com/java-home-on-windows-7-8-10-mac-os-x-linux#:~:text=On%20the%20Desktop%2C%20right%2Dclick,Variable%20value%20and%20click%20OK.) to the JDK "home" directory for a different path.

So...

## Check the version if you already have Java.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or [Linux](https://www.makeuseof.com/how-to-open-terminal-in-linux/#:~:text=Use%20Keyboard%20Shortcuts%20to%20Open,use%20on%20your%20Linux%20desktop.) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```
If a Java JDK is installed, this will print out possibly the company whose JDK it is (e.g., "Redhat", "Windows", "Amazon", "Eclipse", etc.), or the name of the JDK type if that's available (for instance, "Corretto" or "Tumerin", possibly "OpenJDK"), and print the version number of the JDK (for instance, "1.8", "8.2", "10.5.3", etc.).

If you have version 1.8 (= version 8), you must install a newer version to run Tetrad (version 9 or higher) to get Tetrad data loading to work. (If you don't care about data loading, it doesn't matter.) You can install the latest version with long-term support (LTS) to get the most recent updates, no matter which version you use.

If you already have a version with a version number greater than or equal to 9 (e.g., 9.2, 11.5, 17.32), you do not need to install a new version of Java, though you can if you like.

You may close the terminal window using the usual method for closing windows on your machine.

## We suggest installing a JDK from Oracle if you need to and haven't done this before.

We recommend an Oracle JDK installation with the latest version number with long-term support (LTS).

Just so you know, you should select the ARM chip type only if your machine has an ARM (AMD, aarch64, Apple M1) chip. This is unnecessary, but if you have an ARM chip, this will give a performance boost. You must check your machine specs for this if you still need to learn. If you choose the ARM option and you don't have an ARM chip on your machine, Java will not work

When you click to the Oracle Java Downloads page (link below), remember to follow these instructions:

* _Do not_ click the "Java for Consumers" or "Early Access" buttons
* First, click on the Java 17 option
* Second, click on your platform (Linux, Mac, Windows)
* Finally,
    * For Mac, click on a file with the name ending in ".dmg" to download it. 
        * Make sure the file name contains the word "ARM" only if you have an ARM chip type
        * Double-click on it and follow the instructions
    * For Windows, click on a file with the name ending in ".exe" to download it. 
        * Double-click on it and follow the instructions
    * For Linux, pick an installation method that matches your distro
        * Make sure the file name contains the word "ARM" only if you have an ARM chip type

Now, click on this link to go to the Oracle Java Downloads page and follow the instructions there:

* [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

## ...If you're already an expert... 😎

If you're already an expert at this, myriad options exist for installing Java JDKs with various characteristics. Your group may already be using a particular one, so ask. The only advice you may need is to install version 9 or higher if you want the Tetrad data loader to work. If you don't like the advice below, send us [better, succinct advice](https://github.com/cmu-phil/tetrad/issues), and we'll include it on this page!

Some notes:

* If you're _building Tetrad jars for arbitrary people to use_, it may help to conform to OpenJDK standards with nothing extra. [Microsoft's OpenJDK build](https://learn.microsoft.com/en-us/java/openjdk) enforces this. Their website may be difficult for newbies, but it is easily accessible to those more experienced with installations
* You may prefer some other build of OpenJDK, such as [Redhat's](https://developers.redhat.com/products/openjdk/download) or [IBM's](https://developer.ibm.com/components/open-jdk/), or [Oracle's](https://www.oracle.com/java/technologies/downloads/), or [Amazon's Corretto](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc), or [Eclipse's Temurin](https://adoptium.net/temurin/releases/)
* If you use [_brew_](https://brew.sh/) on a Mac, you may install Java through brew
* If you use [_anaconda_](https://www.anaconda.com/) (_conda_) on a Mac, you may install Java through anaconda
* For Windows, [Microsoft's](https://learn.microsoft.com/en-us/java/openjdk), [Oracle's](https://www.oracle.com/java/technologies/downloads) and [Amazon's](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc) are options that we've tested with Tetrad. The installers for them already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using those installers, there are articles about how to do it online, so google away!
* If you're installing Java on Linux and don't want to use the options above, you are already in ultra-expert mode, so google for a way to do that for your Linux distro if you don't know how

Many other options are available!

* For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like
* If you're a Java programmer setting Tetrad up in IntelliJ IDEA, it can download and install various JDKs from a dropdown menu, including many options other than the ones listed here. However, as above, we recommend the Microsoft OpenJDK build if you want to create jars that everyone can use, regardless of which build of OpenJDK they use (9+).
