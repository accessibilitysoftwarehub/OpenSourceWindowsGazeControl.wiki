# **How to add a new variable to save**
Open SettingJSON.cs under the gazetoolbar project
From here you can add/modify/delete variables
[![SettingJSON](https://i.imgur.com/HjfIbhW.png)](https://i.imgur.com/HjfIbhW.png)

Open Program.cs also under the gazetoolbar project
Look for the ReadWriteJson() method
Here you have to add the default value for your variable so it doesn't crash the program due to the null value
[![Program](https://i.imgur.com/WHs75ZX.png)](https://i.imgur.com/WHs75ZX.png)

Open Settings.cs also under the gazetoolbar project
Look for the btnSave_click and the Settings_load methods
Add your variables in these 2 methods appropriately the program will now load,save, and reset your variable fine.
[![SaveClick](https://i.imgur.com/cZiiazp.png)](https://i.imgur.com/cZiiazp.png)
[![SettingsLoad](https://i.imgur.com/t09lUSd.png)](https://i.imgur.com/t09lUSd.png)