<table><tr>
<td><img src="./Rapr/icon.ico" alt="logo" width="96"></td>
<td>
<h1>Driver Store Explorer (RAPR)</h1>
🌏: <a href="/README.md"><b>English</b></a> | <a href="/README_ES.md">Español</a> | <a href="/README_FR.md">Français</a> | <a href="/README_TR.md">Türkçe</a> | <a href="/README_KO.md">한국어</a> | <a href="/README_ZH-CN.md">简体中文</a> | <a href="/README_ZH-TW.md">繁體中文</a> | <a href="/README_JA.md">日本語</a> | <a href="/README_AR.md">العربية</a>
</td>
</tr></table>

---

[![Build Status](https://ci.appveyor.com/api/projects/status/kqtvhfq23am2gq26/branch/master?svg=true)](https://ci.appveyor.com/project/lostindark/driverstoreexplorer/branch/master)
[![Build Status](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml/badge.svg)](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml)

## ⚠️ Warning
**Driver Store Explorer modifies the Windows driver store. Improper use can cause system malfunction, prevent Windows from booting, or result in loss of device functionality. Know the risks before proceeding. Always back up your drivers before deleting anything.**

---

## What is Driver Store Explorer?

Driver Store Explorer (RAPR) is a powerful tool for viewing, managing, and cleaning up the Windows [DriverStore](https://learn.microsoft.com/windows-hardware/drivers/install/driver-store). It is intended for advanced users and administrators. If you are not familiar with Windows internals, use of this tool is discouraged.

---


## Features

### Core Operations
* **Browse & List**: View all third-party driver packages with detailed metadata (size, version, date etc.)
* **Add/Install**: Install new driver packages with optional automatic device installation
* **Remove/Delete**: Delete single or multiple drivers with force deletion for in-use drivers  
	_Note: The exact implications of removing or deleting drivers depend on system state and usage. Exercise caution, as removal may affect device functionality or require reinstallation of drivers for certain hardware._
* **Export**: Backup selected or all drivers to organized folder structures
* **Smart Cleanup**: Automatically identify and select old/unused driver versions

### Advanced Capabilities
* **Multiple APIs**: Native Windows API, DISM, or PnPUtil backend support with auto-detection
* **Online & Offline**: Work with local machine or offline Windows image driver stores
* **Device Association**: View connected devices and their presence status
* **Batch Operations**: Multi-select for bulk operations with progress tracking
* **Real-time Search**: Live filtering and CSV export for analysis

### User Interface
* **Multi-language**: 20+ languages with RTL support
* **Customizable**: Sortable columns, grouping, and flexible layout
* **Visual Feedback**: Color coding, selection highlighting, and detailed logging

---

## Understanding Driver Status and Removal Options

- **Old drivers:** Drivers are considered as "old" when newer versions exist on the system. Removing these can help free up space and reduce clutter, but may impact compatibility with certain devices or configurations. Consider backing up drivers before removal. The "Select Old Driver(s)" can automatically identify old drivers, though results may vary.
- **Unused drivers:** "Select Unused Driver(s)" selects drivers without an associated device, not drivers proven safe to delete. Essential antivirus, network service, printer, and other software drivers may also be selected. Both the button and context menu show a warning before changing the selection; Cancel is the default. This warning is enabled by default and can be turned off with **Options > Warn Before Selecting Unused Drivers**. A yellow status reminder remains alongside operation results while any of these drivers are checked; errors remain red without hiding the reminder. Successful driver-package exports clear the reminder for the backed-up drivers; CSV exports and failed backups do not. Review the selected drivers and back them up before deletion.
- **Boot critical drivers:** Windows may need these drivers to start. "Select Old Driver(s)" and "Select Unused Driver(s)" skip them unless you turn on **Options > Include Boot Critical in Old and Unused Drivers**.
- **Selecting while searching:** When the search box filters the list, "Select All", "Invert Selection" and "Select" only change the drivers you can see. "Select Old Driver(s)" and "Select Unused Driver(s)" look at the whole driver store, so they clear the search first and everything they select stays visible.
- **Grayed Device Names:** Drivers shown with device names in gray are associated with devices that are not currently connected (such as cameras, phones, or external drives). If you remove these drivers, you will need to reinstall them if you reconnect the device in the future.
- **Offline Cleanup:** Automatic old/unused driver selection is disabled for offline stores because device usage cannot be established reliably. Drivers can still be selected manually for removal.
- **Force Deletion:** Use this option if you need to delete a driver that is currently in use. Note: This option may not work for print drivers.
---

## Screenshot
![Screenshot of DriverStoreExplorer](https://github.com/user-attachments/assets/2d7df896-494d-4bcd-b064-5f05696cd0d3)

---

## Installation

### Requirements
- Windows 7 or newer
- .NET Framework 4.7.2 or newer
- Administrator privileges

### Option 1: Download Pre-built Binary (Recommended)
1. Go to the [latest release page](https://github.com/lostindark/DriverStoreExplorer/releases/latest)
2. Download the latest ZIP archive
3. Extract the files to a folder of your choice
4. Run `Rapr.exe`

### Option 2: Install via Winget (Recommended)
```powershell
winget install lostindark.DriverStoreExplorer
```
After installation, launch the tool by running:
```powershell
rapr
```

### Option 3: Install via Scoop
```powershell
scoop bucket add extras
scoop install driverstoreexplorer
```
After installation, launch the tool by running:
```powershell
rapr
```

### Option 4: Build from Source
1. Clone or download this repository
2. Open `Rapr.sln` in Visual Studio 2022
3. Build the solution (Build → Build Solution or Ctrl+Shift+B)
4. Run the executable from the output directory

---

## Project History
Originally hosted at [https://driverstoreexplorer.codeplex.com/](https://web.archive.org/web/20190417132137/https://archive.codeplex.com/?p=driverstoreexplorer).

## Credits
- [ObjectListView](https://github.com/lostindark/ObjectListView)
- [Managed DismApi Wrapper](https://github.com/jeffkl/ManagedDism)
- [FlexibleMessageBox](https://www.codeproject.com/Articles/601900/FlexibleMessageBox-A-Flexible-Replacement-for-the)
- [Resource Embedder](https://github.com/0xced/resource-embedder)
- [PortableSettingsProvider](https://github.com/bluegrams/SettingsProviders)
- [Strong Namer](https://github.com/dsplaisted/strongnamer)

## Sponsors
Free code signing on Windows provided by [SignPath.io], certificate by [SignPath Foundation].

[SignPath.io]: https://signpath.io
[SignPath Foundation]: https://signpath.org
