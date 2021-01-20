# App commands
| Number in menu  | command | info |
| --- | --- | ---|
| 13. | support | Join my discord server for more support, or if you just wanna talk about jb |
| 14. | exit | guess |
| 15. | menu | Shows app menu |
| 16. | help | shows help text |
| 17. | color | shows available colour schemes for jailm8 |
| 18. | update | updates downloaded resources from this repo |
| 19. | clean | deletes downloaded resources |
|  | version | prints current jailm8 version, latest jailm8 version and connected device's ios version if connected |
|  | restart | restart's jailm8, this isn't that important a command so I didn't add a menu entry for this |
|  | stats | prints a list of useful stats from the app itself, like how many resources have been saved |
|  | amds64 | triggers the Apple Mobile Device Support installer manually |
|  | startup | allows you to set a command to be automatically run when starting jailm8 |
|  | prefs | prints saved prefs (if any) |

# menu
This will check if you have the menu downloaded, and clear the screen. Then it will show you the menu.
the menu resource is a clear indicator if you haven't run jailm8 before, so if your machine is offline, and you don't have the menu resource, jailm8 will lock you out, until you are connected to the internet.

# colour
First things first, I'm British, so I spell colour the right way, but because most people outside of the UK spell it wrong, I thought I'd make the command color. 
This gives you a choice of some colour schemes/presets, you just type the number and it will restart jailm8 with the new colour scheme.

# update
This will delete and re-download all the resources you have already downloaded. This command is mostly for libimobiledevice and the menu, because the project sandcastle files aren't due to change much.

# version
This will output the current version, latest version (if you are connected to internet), and iOS version (if libimobiledevice is downloaded and a device is connected)

# stats
This will output a load of stats jailm8 has collected while startup (when starting up, jailm8 saves some details, like if internet is connected, or what the working directory is). It will also tell you the udid of connected devices (if any / if libimobiledevice is downloaded)

# Apple Mobile Device Support 64
The libimobiledevice tools require usbmuxd functions, which is provided by an apple program called Apple Mobile Device Support 64. This is normally installed by iTunes, but if you don't have it, or have the wrong version, jailm8 will automatically ask you if you want to install it. If you want, you can install it manually, by running the command ```amds64```. This command can also be used to repair or remove Apple Mobile Device Support.

# startup
When you run this command, you can set another command to be run when jailm8 is started. This is saved in resources, so it will be deleted when running the clean command. If there is already a startup command configured, jailm8 will ask if you if you want to reset it.

# Control C
Normally in cli apps, control c will quit the app. This happens in jailm8 too, but it also kills all child processes. It is recommended to use the ```exit``` command (```14``` in the menu) to exit properly. Control C will kill all processes Jailm8 has created, and this might lead to unwanted behaviour. This is only a feature for troubleshooting purposes, so only exit with control c if you are sure.