This tutorial shows how to install a version of Java on your machine that will work with Tetrad. I still need to get a Windows machine, so if these details need to be fixed for Windows, please [let us know](https://github.com/cmu-phil/tetrad/issues). I'll get one soon. (Sorry, I've been a Mac person for decades now.) -JR

Last we checked, there was a version conflict for Oracle version 1.8 for data loading in the Tetrad interface, so for Oracle, you'll need a more recent version if you want to run our Tetrad interface. For Corretto, any version from 1.8 on works fine. We will sort this out. This is a problem since Google and Oracle present version 1.8 as the standard option. (Corretto does not.)

The best JDK to install in either case is the latest JDK version with long-term support (LTS). This will include all of the most up-to-date fixes.

There was a question as to whether installing a JDK instead of a JRE was OK. Installing a JDK is fine; it includes the JRE for any recent version, even for Windows.

## Check the version if you already have Java.

Open a [Terminal window on Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac#:~:text=Terminal%20for%20me-,Open%20Terminal,%2C%20then%20double%2Dclick%20Terminal.) or Linux (we assume you know how) or a [Command prompt on Windows](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
```
java -version
```

If Java is installed, this will print out the Java version you are using. If you have an Oracle install (it will tell you), you will need a version greater than 1.8 (version 8) for the Tetrad interface, especially on Windows. But we still need to check the very latest 1.8 build. (We will.)

## If you need to install Java, find and install an appropriate version.

You could install various versions of the Java JDK; for the Tetrad interface, you only need to find one with a recent version number greater than 1.8, whichever one you use. We have two options that work well on Mac, Windows and Linux.

* Oracle
* Corretto

## Oracle Java JDK Install

This is the more traditional way to install a Java JDK. Go to this website and follow the instructions:

[https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)

Some notes:

* You must make an account and agree to a license
* Downloading and installing a JDK instead of a JRE is fine; the JDK includes the JRE so that the program will run fine with it
* You must select a JDK matching your platform and chip type
* The "DMG" install is probably most straightforward if you install it on a Mac
* We believe currently that you need an Oracle version _greater than 1.8_ for data loading in the Tetrad interface, though we will check that for the very latest 1.8 build soon

## Corretto Java JDK Install

This is our _preferred JDK_; it implements the free and open OpenJDK. Go to this website and follow the instructions: 

[https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html)

Some Notes:

* You do not need to make an account or agree to a license
* You must select a JDK matching your platform and chip type
* There are many options, but the 'PKG' install for Mac (or .mdi for Windows) generally does the trick--these should give you the usual install wizard, so they should make for easy installs
* JDK 1.8 appears to work for Corretto for data loading in the Tetrad interface, though we will double-check that on a Windows machine soon

## If you're an expert...

If you're already an expert 😎, there are many options for installing Java JDKs, and the only advice you may need is to install a version greater than 1.8 to get data loading to work in the interface for Oracle.

Some notes:

* If you use _brew_ on a Mac, you may install Java through brew
* If you use _anaconda_ (_conda_) on a Mac, you may install Java through anaconda
* For Windows, the above methods (Oracle and Corretto) are excellent and have already set all the environment variables for you, so you don't have to worry about it. Still, if you want to refrain from using them, there are articles about how to do it online, so google away! For Oracle, you may need to install a version greater than 1.8; we will check (see above).
* For Linux, if you're installing Java on Linux and don't want to use the Oracle or Corretto options above, you are already in expert mode, so google a way to do that for your Linux version if you don't know how.

Other options are available!

* For instance, there are high-performance options like [GraalVM](https://www.graalvm.org/) or [Zulu](https://www.azul.com/downloads/?package=jdk#zulu) that you may like. 
* If you have an AMD chip, pick a JDK option for AMD ("aarch64"), as you will immediately get a performance boost
* If you're a Java programmer setting Tetrad up in IntelliJ IDEA, it can download and install various JDKs from a dropdown menu
