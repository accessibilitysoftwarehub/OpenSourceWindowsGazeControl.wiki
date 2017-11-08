# Creating a Installer for the GazeToolBar

1. From Git checkout the install branch.
2. Merge in any changes from the master branch.
3. In the GazeToolbar project properties -> security, make sure "Click Once security settings" are *not* enabled
4. In the GazeToolbar app.manifest change uiAccess=False to uiAccess=True
5. Build the GazeToolbar project.
6. Open the "Developer command prompt for VS2015" and navigate to your local repo -> GazeToolbar -> Bin -> Debug
7. Run the command "signtool.exe sign /t http://timestamp.verisign.com/scripts/timstamp.dll /f "<<cert-name>>.p12" /p <<cert_password>>  /d GazeToolBar.exe GazeToolBar.exe
8. Download & install [Click Team Install creator 2](https://www.clickteam.com/install-creator-2).
9. [Download and open this file with Install Creator](https://drive.google.com/file/d/14oGM8BPHyNV40V0J6cOFFuEOcU1WOjG8/view?usp=sharing)
10. Change the source directory to the location of your local repo -> GazeToolbar -> Bin -> Debug
11. In the build tab, click build





