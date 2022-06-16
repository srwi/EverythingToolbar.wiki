**Warning: Installing EverythingToolbar per user is known to not always work. Currently I am not sure why this happens. Whenever this is the case it will show up in the toolbars context menu but can't be enabled.** 

# Installation

## Extract program files from installer

`msiexec /a "C:\full\path\to\EverythingToolbar-x.x.x.msi" /qb TARGETDIR="C:\full\target\dir\path"`

_Note:_ `msiexec` requires full paths.

## Create install/uninstall scripts

In the same directory as `EverythingToolbar.dll` create these two files:

### `install.bat`

```batch
@echo off

set version=x.x.x.0
set dll_path=%~dp0

echo Installing EverythingToolbar %version% to %dll_path%...

set base_key="HKEY_CURRENT_USER\Software\Classes\CLSID\{9D39B79C-E03C-4757-B1B6-ECCE843748F3}"
reg.exe add "%base_key%" /ve /t "REG_SZ" /d "Everything Toolbar" /f
reg.exe add "%base_key%\Implemented Categories" /f
reg.exe add "%base_key%\Implemented Categories\{00021492-0000-0000-c000-000000000046}" /f
reg.exe add "%base_key%\Implemented Categories\{62C8FE65-4EBB-45e7-B440-6E39B2CDBF29}" /f
reg.exe add "%base_key%\InprocServer32" /ve /t "REG_SZ" /d "mscoree.dll" /f
reg.exe add "%base_key%\InprocServer32" /v "ThreadingModel" /t "REG_SZ" /d "Both" /f
reg.exe add "%base_key%\InprocServer32" /v "Class" /t "REG_SZ" /d "CSDeskBand.Deskband" /f
reg.exe add "%base_key%\InprocServer32" /v "Assembly" /t "REG_SZ" /d "EverythingToolbar, Version=%version%, Culture=neutral, PublicKeyToken=3b7d0980372ca18d" /f
reg.exe add "%base_key%\InprocServer32" /v "RuntimeVersion" /t "REG_SZ" /d "v4.0.30319" /f
reg.exe add "%base_key%\InprocServer32" /v "CodeBase" /t "REG_SZ" /d "file:///%dll_path%EverythingToolbar.dll" /f
reg.exe add "%base_key%\InprocServer32\%version%" /v "Class" /t "REG_SZ" /d "CSDeskBand.Deskband" /f
reg.exe add "%base_key%\InprocServer32\%version%" /v "Assembly" /t "REG_SZ" /d "EverythingToolbar, Version=%version%, Culture=neutral, PublicKeyToken=3b7d0980372ca18d" /f
reg.exe add "%base_key%\InprocServer32\%version%" /v "RuntimeVersion" /t "REG_SZ" /d "v4.0.30319" /f
reg.exe add "%base_key%\InprocServer32\%version%" /v "CodeBase" /t "REG_SZ" /d "file:///%dll_path%EverythingToolbar.dll" /f
reg.exe add "%base_key%\ProgId" /ve /t "REG_SZ" /d "CSDeskBand.Deskband" /f

echo Please open the taskbar context menu twice for EverythingToolbar to show up!

pause
```

At the top of this file replace the version number with whatever version of EverythingToolbar you want to install. Please add trailing zeros so that the version number consists of four numbers (e.g. `0.7.4` → `0.7.4.0`).

### `uninstall.bat`

```batch
@echo off

reg.exe delete "HKEY_CURRENT_USER\Software\Classes\CLSID\{9D39B79C-E03C-4757-B1B6-ECCE843748F3}" /f
taskkill /F /IM explorer.exe & start explorer

pause
```

## Install

* Copy the whole folder to the desired installation directory
* Run `install.bat`
* Open the toolbars context menu twice for EverythingToolbar to show up

## Uninstall

* Run `uninstall.bat`
* Delete program files