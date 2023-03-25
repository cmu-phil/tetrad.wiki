Java has been developed for a long time, and many options are available, but let's cut through the chatter, shall we? We believe this is correct as of 3/25/2023; if it needs to be updated, please [make an issue](https://github.com/cmu-phil/tetrad/issues) to complain.

## Check the version if you already have Java.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or Linux (we assume you know how) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```

If Java is installed, this will print out the Java version you are using. For the Tetrad interface, you're good if you have a version of at least 9. For computationally heavy work, please install the most recent stable version; see notes below.

## If you need to install Java, find a recent version of Java with a version number _greater than 1.8_ and install it.

You could install various versions of the Java JVM; for the Tetrad interface, all you need is to find one with a recent version number, greater than 1.8, whichever one you use. We give here two options but feel free to explore.

* Oracle
* Corretto

## Oracle Java JVM Install

Go to this website and follow the instructions:

Website: [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

Some notes:

* You must make an account and agree to a license
* You will need to agree to a license.
* You must select a JVM matching your platform and chip type.
* The "DMG" install is probably most straightforward if you install it on a Mac. This is a standard Mac installer; you're probably used to it.
* Follow the instructions on that page to install Java.
* This install method is easy except for making the account and agreeing to the license.
* Google gives confusing advice and may link you to version 1.8. You can use the above URL instead or choose a version in Google greater than 1.8.

## Corretto Java JVM Install

The Corretto JVM does not require that you make and account or sign a license; you may prefer this. The install instructions may not be obvious if you're not used to installing software.

Go to this website and follow the instructions: 

[https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html)

## If you're already an expert, we give here several notes to help you choose a JVM to install, especially if you're interested in high performance.

* If you use _brew_ on a Mac, you may install Java through brew.
* If you use _anaconda_ on a Mac, you may install Java through anaconda.

### Note For Windows

The above methods (Oracle and Corretto) are excellent and have already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using them, there are articles about how to do it online, so google away! Please ensure you don't install 1.8; there was a time when only 1.8 was available for Windows, but that has long passed.

### Note For Linux

If you're installing Java on Linux and don't want to use the Oracle or Corretto options above, you are already in expert mode, so google a way to do that for your Linux version if you don't know how. Again, please don't install version 1.8. On Linux, installing 1.8 would be challenging anyway.

### Other options are available

Maybe you already prefer something else! For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like. If you have an AMD chip ("aarch64"), pick a JVM option for AMD ("aarch64"), as you will immediately get a performance boost.

### If you're a Java programmer setting Tetrad up in IntelliJ, it can download and install various JVMs from a dropdown menu. 😎 

This is sinful but easy. Have fun. Here's a [Wiki page for that](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Tetrad-in-IntelliJ-IDEA).


