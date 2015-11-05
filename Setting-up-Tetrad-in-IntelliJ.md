If these instructions don't work for you, please let us know. (Just open an issue at https://github.com/cmu-phil/tetrad/issues.)

1. Google, download and install the latest IntelliJ IDEA CE (free).

2. Fork the Tetrad repository and clone it to your desktop. Figure out where it went. On a Mac, it went to your Documents folder.

3. Open up IntelliJ.

4. Select File->New->Project from Existing Sources...

5. Select the *folder* for the Tetrad project you just cloned to your desktop.

6. Click OK until the project is set up. If it asks you to add git root, say yes.

7. Click Maven Projects on the right margin.

8. Double click Tetrad->Lifecycle->compile. This may take a while. It has to download all of the dependent jars etc.

9. Select Edit Configurations from the drop-down near the top margin.

10. Click + -> Application

11. File in Name as "Tetrad"

12. For Main Class click the three dots to the right and type Tetrad. Then select Tetrad. Click OK.

13. For VM Options, type "-Xmx8g" or however much memory you have. (That was 8G.)

14. Select module "tetrad."

15. Click OK.

16. Click the little green triangle to the right of the dropdown. The GUI should launch.

Oh and...

- Make sure the language level is set to 1.7 at least, preferably 1.8. Look in File->Project Structure and File->Project Structure->Modules->Sources.