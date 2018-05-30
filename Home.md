# Welcome to UplayStartupMinimize Wiki!

## [UplayStartupMinimize (USM)](https://avimanyu786.github.io/UplayStartupMinimize/)

To launch Ubisoft game client Uplay on startup and minimize it to system tray(similar to Steam and Origin) as soon as it auto-logins and initializes via Ubisoft servers.

This program assumes you have Uplay installed at: "C:\Program Files (x86)\Ubisoft\Ubisoft Game Launcher"

Latest Installer: [Download](https://github.com/avimanyu786/UplayStartupMinimize/releases/download/v3.0/UplayStartupMinimize_v3.0_Final_Installer.exe)

Latest Standalone Release: https://github.com/avimanyu786/UplayStartupMinimize/releases/latest

All Releases: https://github.com/avimanyu786/UplayStartupMinimize/releases

Source code available at: https://github.com/avimanyu786/UplayStartupMinimize

This script basically helps you to launch Uplay on startup and minimize it to system tray as soon as it auto-logins and initializes. v3.0 is based on a workaround suggested at: https://bit.ly/2LJUvCK and is the final version of UplayStartupMinimize. It will always terminate itself once its done its work on startup and is not required to be kept running as a background process.

   *In case you have an earlier version installed, please uninstall it before proceeding with the installation.

   1. Make sure of the following settings:

    a. "Minimize Uplay to system tray when the application window is closed" should be kept enabled in Uplay's settings.

    b. "Launch Uplay when Windows starts" should be kept disabled as we prefer to use this installer for the same instead.

   2. Now proceed and restart your PC after installation to see it work.

The software that was used to create the USM Installer is called "Inno Setup Compiler" which is also Open Source on GitHub that adds USM to Windows' user startup via:

Name: "{userstartup}\UplayStartupMinimize"; Filename: "{app}\USM.vbs"; WorkingDir: "{app}"

UplayStartupMinimize is free software and is completely the work of Avimanyu Bandyopadhyay <avimanyu786@gmail.com>.