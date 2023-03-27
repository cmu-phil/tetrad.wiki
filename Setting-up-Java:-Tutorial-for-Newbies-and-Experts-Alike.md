This tutorial shows how to install a version of Java on your machine that will work for running Tetrad. We still need to check this advice on a recent Windows machine, so if you know how to adjust this page to help Windows users, please [let us know](https://github.com/cmu-phil/tetrad/issues). We will update this page as more information becomes evident.

Date of last edit: 2023/03/27

Please note:

* There is a version conflict for Java version 1.8 (= version 8) for data loading in the Tetrad interface, so for Tetrad, a higher version of Java will need to be installed, 9 or higher.
* On the Oracle page, a button, "Java for Consumers." This is the wrong button to click on; this installs Java _for Java Applets_, and Tetrad is not a Java applet. 
* There was a question about whether installing a JDK instead of a JRE was OK. Installing a JDK is fine; it includes the JRE for any currently published version, even for Windows. (This was not the case several years ago).
* Java will automatically use the version installed with the highest version number, so if you install a higher version than you already have, Java will use it. If you want to use an earlier version, you will need to google for your platform how to set the JAVA_HOME environment variable for it, or else google how on your platform to delete old versions of the JDK.

So...

## Check the version if you already have Java.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or Linux (we assume you know how) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```

If Java is installed, this will print out the Java version you are using. If you have version 1.8, you must install a newer version to run Tetrad (version 9 or higher). You should install the latest version with long-term support (LTS) to get the most recent updates, no matter which version you use.

## If you're a newbie, do an Oracle Java JDK install 

If you need to install a Java JDK and haven't done this before, we recommend an Oracle build with the latest recommended version number for long-term support (LTS). Any version starting with version 9 is built on top of OpenJDK code.

Please note:

* Don't click the "Java for Consumers" button--this will install Java 1.8 for Java Applets, and Tetrad is not a Java Applet.
* Don't click the "Early Access" button--this will install unstable versions of the Java JDK.
* Choose the latest version with long-term support (LTS).
* The 'DMG' install for Mac and ".exe" or ".mdi" for Windows will give you an install wizard; download the file and double-click on it
* Select your platform first (Mac, Windows, Linux) on the download website.
* Select the ARM chip type only if your machine has an ARM (AMD, aarch64, Apple M1) chip. You'll need to check your machine specs for this.

To install an Oracle version, go to this website and follow the instructions for the latest version with long-term support (LTS), currently version 17 or version 20; ignore the "Java for Consumers" button:

[https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

## ...If you're an expert... 😎

If you're already an expert, myriad options exist for installing Java JDKs with various characteristics. The only advice you may need is to install version 9 or higher to get the Tetrad data loader to work. If you don't like the following advice, send us [better, succinct advice](https://github.com/cmu-phil/tetrad/issues), and we'll include it on this page!

Some notes:

* If you're _building Tetrad jars for other people to use_, it helps to conform to OpenJDK standards. [Microsoft's OpenJDK build](https://learn.microsoft.com/en-us/java/openjdk) enforces this. Their website may be difficult for newbies, but it is easily accessible to those more experienced with installations.
* You may prefer some other build of OpenJDK, such as [Redhat's](https://developers.redhat.com/products/openjdk/downloads) or [IBM's](https://developer.ibm.com/components/open-jdk/), or [Amazon's](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc).
* If you use [_brew_](https://brew.sh/) on a Mac, you may install Java through brew
* If you use [_anaconda_](https://www.anaconda.com/) (_conda_) on a Mac, you may install Java through anaconda
* For Windows, [Microsoft's](https://learn.microsoft.com/en-us/java/openjdk), [Oracle's](https://www.oracle.com/java/technologies/downloads) and [Amazon's](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc) are options that we've tested with Tetrad. The installers for them already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using those installers, there are articles about how to do it online, so google away! You must install version 9 or higher.
* For Linux, if you're installing Java on Linux and don't want to use the Oracle or Corretto options above, you are already in ultra-expert mode, so google for a way to do that for your Linux distro if you don't know how.

Many other options are available!

* For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like
* If you're a Java programmer setting Tetrad up in IntelliJ IDEA, it can download and install various JDKs from a dropdown menu, including many options other than the ones listed here. However, as above, we recommend the Microsoft OpenJDK build for most purposes for jars that everyone can use, regardless of which build of OpenJDK they use, so long as the version number is 9 or higher.
