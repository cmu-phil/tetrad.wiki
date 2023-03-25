This new page will contain instructions for setting up Java on various platforms for using Tetrad.

## First, if you have Java, please check the version. It needs to be greater than version 1.8 (version 8)

Open a Terminal window on a Mac or a Command window on Windows and type:
```
java -version
```
This will print out the Java version you are using.

If you have a version of at least 9, you're good!

If you have version 1.8 or below, please install a more recent version; some functionality in Tetrad, such as data loading, will not work properly in these versions due to changes in the Java JVM since version 1.8.

## If you need to install Java, find a recent version of Java with a version number greater than 1.8 (i.e., 8) and install it.

There are various ways to install Java 9 or above on your machine. 

* If you are new to Java, consider installing Java from the _Oracle website_. You will need to make an account there and agree to a license, and you will need to select a JVM that matches your platform and possibly chip type. Here is the Oracle website to download a recent version (not version 8 or 1.8).
    * https://www.oracle.com/java/technologies/downloads/
    * Follow the instructions on that page to install Java.
* Another excellent option is the Amazon Corretto JVM:
    * https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/downloads-list.html
        - This does not require an account, nor does it require that you agree to a license.
        - We have tested this JVM on Mac, Windows, and Linux, and it works well cross-platform.
    * Follow the instructions on that page to install Java.
        - The install instructions may require non-novice steps.
* If you use anaconda on a Mac, you may install Java through anaconda.
    * If you're doing this, we assume you are an expert user and know how to look up how to do this.






