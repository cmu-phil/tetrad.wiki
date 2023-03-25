Java has been developed for a long time, and many options are available, but let's cut through the chatter, shall we? We believe this is correct as of 3/25/2023; if it needs to be updated, please [make an issue](https://github.com/cmu-phil/tetrad/issues) to complain.

## First, please check the version if you already have Java. It needs to be _greater than version 1.8_.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or Linux (we assume you know how) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```

* If Java is installed, this will print out the Java version you are using.
* For the Tetrad interface, you're good if you have a version of at least 9! The Tetrad interface will function properly!
* If you're doing computationally heavy work, please consider a _much more recent_ version. Pick the _most recent stable_ version.

If you have version 1.8 or below:

* Please install a more recent version! Preferably the _most recent stable_ version.
* Some functionality in Tetrad, such as data loading, **will not work correctly** for version 1.8 due to changes in the Java language since version 1.8.

## If you need to install Java, find a recent version of Java with a version number _greater than 1.8_ and install it.

There are various ways to install Java 9 or above on your machine; you may already have a preference. We list several here.

# _If you are new to Java, consider installing Java from the Oracle website_. 

Website: [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

* You must make an account, which you will immediately forget. Ugh.
* You will need to agree to a license. Ugh.
* You must select a JVM matching your platform and chip type.
* The "DMG" install is probably most straightforward if you install it on a Mac. This is a standard Mac installer; you're probably used to it.
* Follow the instructions on that page to install Java.
* This install method is easy except for making the account and agreeing to the license.
* Google gives confusing advice and may link you to version 1.8. You can use the above URL instead or choose a version in Google greater than 1.8.

### Another truly excellent option is the Amazon Corretto JVM, which implements the OpenJDK JVM.

Website: [https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html)

* This does not require an account, nor does it require that you agree to a license. YAY!
* We have tested this JVM on Mac, Windows, and Linux, and it works well cross-platform.
* Follow the instructions on that page to install Java.
* The install instructions may require non-novice steps but are straightforward for experts.
* Google gives confusing advice and may link you to version 1.8. Use the above URL instead, or choose a version in Google greater than 1.8.

### If you use _brew_ on a Mac, you may install Java through brew.

* If you're doing this, we assume you are an expert user and know how to look up how to do this.
* Google is your friend here; make sure you install a version greater than 1.8, but brew will not screw this up for you.

### If you use _anaconda_ on a Mac, you may install Java through anaconda.

* If you're doing this, we assume you are an expert user and know how to look up how to do this.
* Google is your friend here; make sure you install a version greater than 1.8, but anaconda will not screw this up for you.

### Note For Windows

The above methods (Oracle and Corretto) are excellent and have already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using them, there are articles about how to do it online, so google away! Please ensure you don't install 1.8; there was a time when only 1.8 was available for Windows, but that has long passed.

### Note For Linux

If you're installing Java on Linux and don't want to use the Oracle or Corretto options above, you are already in expert mode, so google a way to do that for your Linux version if you don't know how. Again, please don't install version 1.8. On Linux, installing 1.8 would be challenging anyway.

### Other options are available

Maybe you already prefer something else! For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like. If you have an AMD chip, pick a JVM option for AMD, as you will immediately get a performance boost.

### If you're a Java programmer setting Tetrad up in IntelliJ, it can download and install various JVMs from a dropdown menu. 😎 

This is sinful but easy. Have fun. Here's a [Wiki page for that](https://github.com/cmu-phil/tetrad/wiki/Setting-up-Tetrad-in-IntelliJ-IDEA).

And if you're writing code using (or for!) Tetrad in either [Java](https://github.com/cmu-phil/tetrad) or [Python](https://github.com/cmu-phil/py-tetrad) (or R, which we're working toward!), we love you. We don't know you, but we love you. Please contribute if you are doing amazing work, or publish and send us links to your papers. Please keep us abreast of how Tetrad could be improved for your applications; we will do what we can.

