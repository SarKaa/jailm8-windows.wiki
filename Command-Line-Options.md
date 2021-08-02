# CLI interface
In version 0.9.8.9, jailm8 allows you to run specific actions from command prompt, allowing you to run specific commands without needing to open the actual app.

# Usage
```Usage: "jailm8.exe <option> <sub-options>"```

OPTIONS:

```android``` - boot android with project sandcastle

```linux``` - boot linux with project sandcastle

```iproxy``` - forward any network ports from your idevice to your computer

```name``` - show device name

```id``` - show connected devices UDID

```info``` - print/dump a long list of device details

```help``` - show this text

```clean``` - delete all resources

```pair <suboption>``` - idevicepair utility

```provision <suboption>``` - ideviceprovision utility

```installer <suboption>``` - ideviceinstaller utility

```diagnostics``` - idevicediagnostics utility

```date``` - show device date

```futurerestore``` - futurerestore utility

```irecovery <suboption>``` - recovery utilities

```support``` - discord support server

```version``` - prints jailm8 version

```update``` - update downloaded resources

```stats``` - prints some useful stats jailm8 collects during startup

```amds64``` - install, remove or repair Apple Mobile Device Support

```prefs``` - show saved prefs

# Suboptions
Some commands support sending suboptions, the ones with ```<suboptions>``` written in them above. Some, namely amds64 and clean, allow you to bypass the confirmation screen when asking to start the Apple mobile device support installer or to delete resources respectively. After version 0.9.9.4, jailm8 supports sending up to 7 suboptions (and one main option).

For a list of full suboptions, use the suboption `help`

# Examples
To start jailm8 normlly:
```jailm8.exe```

To start the idevicepair in built terminal:
```jailm8.exe pair```

To list paired devices (by forwarding one suboption) :
```jailm8.exe pair list```

To proxy port 22 on your iDevice to port 2222 on your computer :
```jailm8.exe iproxy 2222 22```

To delete resources:
```jailm8.exe clean```

To delete resources without asking for confirmation:
```jailm8 clean y```
