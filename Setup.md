# Setup

KenshiPatcher is a standalone Windows tool.  
No installation required -> just run the executable.

---

## Requirements

Before running KenshiPatcher, make sure you have installed:

- **Kenshi**
- **[Microsoft Visual C++ 2015–2022 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)**\* \**
- **[Microsoft .NET 9.0 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)**\*

\*  - (Most users already have these installed. If KenshiPatcher fails to start, install it and try again.)  
\** - Unfortunately Microsoft loves to use many alternative names. As long as the version number starts with `14.` you should be fine.

---

## Steam Workshop Install

If you installed KenshiPatcher from Steam Workshop, you can find it here:

```
Steam\steamapps\workshop\content\233860\3585091348\
```

Inside that folder, run:

```
KenshiPatcher.exe
```

(I recommend creating a desktop shortcut to this).

---

## Manual / Nexus Install

If you downloaded KenshiPatcher manually, extract it anywhere and run:

```
KenshiPatcher.exe
```

KenshiPatcher will automatically detect your Kenshi installation —> any folder works.

## Running on Linux

You can run KenshiPatcher on Linux via Proton.

Currently Steam does not install the Microsoft .NET 9.0 Desktop Runtime into the Kenshi prefix, so you have to do this manually.

Using Proton directly is a bit fiddly, so these steps use [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) for convenience.

1. Set an explicit compatibility tool in Steam, so you know the prefix version
	1. in Steam, right-click on Kenshi, enable `Properties...|Compatibility|Force the use of a specific Steam Play compatibility tool`
	2. select a Proton version *equal or later* the current latest UMU-Proton  
	(as of this guide, UMU-Proton-10.0-4 is current, so select this version or e.g. Proton 11.0 or Proton Hotfix, etc.;  
	*generally* a lower Proton version will also work out, but it does invite trouble)
2. execute once:
	```bash
	WINEPREFIX=<path to Steam Library>/steamapps/compatdata/233860/pfx umu-run winetricks dotnetdesktop9
	```
	The Kenshi Proton prefix now provides the required .NET Desktop Runtime.  
	(as of this guide, Steam automatically preinstalls the Visual C++ 2015–2022 Redistributable; should this change in the future, you can install it manually in the same way:
	```bash
	WINEPREFIX=<path to Steam Library>/steamapps/compatdata/233860/pfx umu-run winetricks vcrun2022
	```
	see also the [list of all winetricks verbs](https://github.com/Winetricks/winetricks/blob/master/files/verbs/all.txt))
3. create a script file lest you have to memorise the command to run KenshiPatcher:
	```bash
	#!/bin/bash
	GAMEID=233860 PROTONPATH=<path to the Proton version you selected in step 1> WINEPREFIX=<path to Steam library>/steamapps/compatdata/233860/pfx umu-run <path to patcher>/KenshiPatcher.exe
	```
4. run your script; at the first start you have to manually select your Kenshi and workshop folders, on subsequent starts it will remember them

From now on you can start KenshiPatcher by repeating step 4 and it should work just like on Windows.
