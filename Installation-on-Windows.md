# Installing Steadfast2 on Windows:

1. Install [Visual C++ Studio 2015- x64 or x86](https://www.microsoft.com/en-us/download/confirmation.aspx?id=48145)
2. Download Steadfast5´s Windows launcher [here](https://github.com/IceCruelStuff/Steadfast5/releases/download/v1.1/source_installer.cmd).
3. Run the Windows Installer. This should download Steadfast5's source and the latest PHP binary.
4. Run the `start.cmd` file located in your server folder. Your server should start up.
5. After you complete setup wizard, download the PocketMine-DevTools plugin for Steadfast5 [here](https://github.com/IceCruelStuff/DevTools_v1.10.0/releases/download/v1.10.0/DevTools.phar). Put this plugin in your plugins folder.
6. After you loaded DevTools plugin, type `makeserver` in your server console to create a packaged Steadfast5 installation. [NOTE: read this first](https://github.com/Steadfast5/Steadfast5/wiki/Notes).
7. Type `stop` to safely stop the server, then close the window
8. Navigate to the plugins directory, then to the DevTools directory and copy the packaged installation file that is there into the root directory (where Steadfast5 was installed). Name the file `Steadfast5.phar`.
9. Run the `start.cmd` file again.
10. Have fun with Steadfast5!