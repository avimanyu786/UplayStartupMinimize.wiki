Welcome to the UplayStartupMinimize wiki!

These scripts basically help you to launch Uplay on startup and minimize it to system tray after 30 seconds(changeable):

1. Make sure "Minimize Uplay to system tray when the application window is closed" is enabled in Uplay's settings.

2. Copy the 3 files in this directory to Uplay installation directory(default is "C:\Program Files (x86)\Ubisoft\Ubisoft Game Launcher\")

3. Create a shortcut to "Uplay.vbs".

4. Press Windows key+R

5. Enter "shell:startup" without the quotes in the Run dialog box.

6. Once you are shown the startup directory, move the same shortcut to the same location.

7. You're done! Restart and see it work.

P.S: 

This method works only if Uplay is on display as a foreground running application after startup. To change the time to take for minimizing it, you can edit the "Uplay.bat" file where time is set in milliseconds. Choose a suitable duration which Uplay takes to auto-login, initialize and finally bring up the client window.


In cases when Uplay updates itself after starting up, requiring more time, make sure it doesn't get closed as "ALT+F4" in "UplayToSystemTray.vbs" would still get invoked which would make Uplay exit itself out. To avoid this, just minimize it manually to the taskbar while it updates.

