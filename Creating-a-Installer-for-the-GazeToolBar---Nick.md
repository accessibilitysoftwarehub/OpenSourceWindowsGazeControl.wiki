# Creating a Installer for the GazeToolBar

[Wiki Images](https://imgur.com/a/swNXo)

1. From Git checkout the install branch.
2. Merge in any changes from the master branch.
3. Right click on the GazetoolBar and Optikey project and click build to update any changes that came from master, fix any errors.
4. Right Click on the Optikey project and select properties. On the Security tab make sure the settings match the screen shot below.

![](https://i.imgur.com/Nb5NeR4.png)

5. Open the app.manifest file from the GazeToolBar project. Check that the Windows Versions are not Commented, It should match the Screen shot below.

![](https://i.imgur.com/OSihejc.png)

6. Right click on the Gazetoolbar project and select properties. On the Application tab make sure the settings match the screen shot below.

![](https://i.imgur.com/kFASezS.png)

7. Click on the Build tab make sure the settings match the screen shot below.

![](https://i.imgur.com/pvIjNDW.png)

8. Click on the Security tab make sure the settings match the screen shot below.

![](https://i.imgur.com/Nb5NeR4.png)

9. Click on the Publish tab and then select the publish wizard.

![](https://i.imgur.com/unzwhE3.png)

10. Select a folder to place the compiled executables files. Click "Next".

11. Select form a CD-ROM. Click "Next".

12. Select The application will not check for updates. Click "Next".

13. Click "Finish" and visual studio should build the project and show the folder of the compiled executables, you can now distribute these as required.

![](https://i.imgur.com/e1eD4AU.png)



