This tutorial shows how to install a version of Java on your machine that will work for running Tetrad. We still need to check this advice on a recent Windows machine, so if you know how to adjust this page to help Windows users, please [let us know](https://github.com/cmu-phil/tetrad/issues). We will update this page as more information becomes evident.

Date of last edit: 2023/03/27

Please note:

* There is a version conflict for Java version 1.8 (= version 8) for data loading in the Tetrad interface, so for Tetrad, a later version of Java will need to be installed, 9 or higher. 
* On the Oracle page, a button, "Java for Consumers." This is the wrong button to click on; this installs Java _for Java Applets_, and Tetrad is not a Java applet. 
* Oracle no longer offers JDK 1.8 on their download page, though Corretto, e.g., does; in any case, it needs to be avoided for Tetrad, as data loading will not work. (It is possible that data loading will be revised in Tetrad to work under 1.8, preventing this issue.) 
* There was a question about whether installing a JDK instead of a JRE was OK. Installing a JDK is fine; it includes the JRE for any currently published version, even for Windows. (This was not the case several years ago).
* Java will automatically use the version installed with the highest version number, so if you install a later version than you already have, Java will use it.

So...

## Check the version if you already have Java.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or Linux (we assume you know how) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```

If Java is installed, this will print out the Java version you are using. If you have version 1.8, you must install a newer version to run Tetrad (version 9 or later). You should install the latest version with long-term support (LTS) to get the most recent updates, no matter which version you use.

## If you need to install Java, find and install an appropriate version.

You could install various versions of the Java JDK. We give two options that work well on Mac, Windows, and Linux and are relatively easy to install:

* Oracle
* Corretto

## Oracle Java JDK Install 

This is the more traditional way to install a Java JDK. The Oracle build for versions 9+ is OpenJDK with some extra functionality added and robust support if you are willing to pay.

Please note:

* You need a version greater than 1.8 (version 9 or later) for data loading in the Tetrad interface.
* The 'DMG' install for Mac and ".exe" or ".mdi" for Windows will give you an install wizard; download the file and double-click on it
* Select your platform first (Mac, Windows, Linux) on the download website.
* Select the ARM chip type only if your machine has an ARM (AMD, aarch64, Apple M1) chip.

To install an Oracle version, go to this website and follow the instructions for the latest version with long-term support (LTS), currently version 17 or version 20; ignore the "Java for Consumers" button:

[https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

## Corretto Install 

Corretto is [Amazon's build of OpenJDK](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc). Like Oracle's, Amazon's build includes some extra functionality; if you're building Tetrad and want to make sure you're compatible with the OpenJDK standards, try the Microsoft version, below.

Please note:

* You need a version greater than 1.8 (version 9 or later) for data loading in the Tetrad interface.
* The '.pkg' install for Mac or ".mdi" for Windows will give you an install wizard; download the file and double-click on it
* You may need to scroll down the list to find your platform (Mac, Windows, Linux) and chip type. 
* Select the ARM chip type only if your machine has an ARM (AMD, aarch64, Apple M1) chip.

To install Corretto go to this website and follow the instructions for the latest version with long-term support (LTS), currently version 17:

[https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html)

## ...If you're an expert... 😎

If you're already an expert, many options exist for installing Java JDKs. The only advice you may need is to install a version greater than 1.8 (version 9 or higher) to get the Tetrad data loader to work.

Some notes:

* If you're _building_ Tetrad jars, it helps to conform to OpenJDK standards. [Microsoft's OpenJDK build](https://learn.microsoft.com/en-us/java/openjdk) lets you do this. Their website is a bit more difficult for novices but easily accessible to those more experienced with command-line installations.
* You may prefer some other build of OpenJDK, such as [Redhat's](https://developers.redhat.com/products/openjdk/overview?sc_cid=7013a0000034drGAAQ&gclid=Cj0KCQjw2v-gBhC1ARIsAOQdKY0sQkvWZL7rjz4kvVU3QEwcaS83_9IgC8Pr296vjbTosKGNG_30gPgaAioYEALw_wcB&gclsrc=aw.ds) or [IBM's](https://developer.ibm.com/components/open-jdk/).
* If you use [_brew_](https://brew.sh/) on a Mac, you may install Java through brew
* If you use [_anaconda_](https://www.anaconda.com/) (_conda_) on a Mac, you may install Java through anaconda
* For Windows, the above methods (Oracle and Corretto) are excellent and have already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using them, there are articles about how to do it online, so google away! You must install a version over 1.8; we will check (see above).
* For Linux, if you're installing Java on Linux and don't want to use the Oracle or Corretto options above, you are already in ultra-expert mode, so google a way to do that for your Linux version if you don't know how.

Many other options are available!

* For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like
* If you're a Java programmer setting Tetrad up in IntelliJ IDEA, it can download and install various JDKs from a dropdown menu, including many options other than the ones listed here
