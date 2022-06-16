**Warning: Installing EverythingToolbar per user is known to not always work. Currently I am not sure why this happens. Whenever this is the case it will show up in the toolbars context menu but can't be enabled.** 

# Installation

## Extract program files from installer

`msiexec /a "C:\full\path\to\EverythingToolbar-x.x.x.msi" /qb TARGETDIR="C:\full\target\dir\path"`

_Note:_ `msiexec` requires full paths.

## Add installation/removal scripts

* Download the
[installation/removal scripts](https://github.com/stnkl/EverythingToolbar/files/8919288/EverythingToolbar_install_uninstall.zip) and extract the two files `install.bat` and `uninstall.bat` into the same folder containing `EverythingToolbar.dll`.
* Edit `install.bat` and replace the version number (line 3) with the version of EverythingToolbar you want to install. Please add trailing zeros so that the version number consists of four numbers (e.g. `0.7.4` → `0.7.4.0`).

## Install

* Copy the whole folder to the desired installation directory
* Run `install.bat`
* Open the toolbars context menu twice for EverythingToolbar to show up

## Uninstall

* Run `uninstall.bat`
* Delete program files