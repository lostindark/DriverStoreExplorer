<table><tr>
<td><img src="./Rapr/icon.ico" alt="logo" width="96"></td>
<td>
<h1>Driver Store Explorer (RAPR)</h1>
🌏: <a href="/README.md">English</a> | <a href="/README_ES.md">Español</a> | <a href="/README_FR.md">Français</a> | <a href="/README_TR.md">Türkçe</a> | <a href="/README_KO.md">한국어</a> | <a href="/README_ZH-CN.md"><b>简体中文</b></a> | <a href="/README_ZH-TW.md">繁體中文</a> | <a href="/README_JA.md">日本語</a> | <a href="/README_AR.md">العربية</a>
</td>
</tr></table>

---

[![Build Status](https://ci.appveyor.com/api/projects/status/kqtvhfq23am2gq26/branch/master?svg=true)](https://ci.appveyor.com/project/lostindark/driverstoreexplorer/branch/master)
[![Build Status](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml/badge.svg)](https://github.com/lostindark/DriverStoreExplorer/actions/workflows/ci.yml)

## ⚠️ 警告
**Driver Store Explorer 会修改 Windows 驱动程序存储。不当使用可能导致系统故障、Windows 无法启动或设备功能丢失。请在操作前充分了解风险。在删除任何驱动程序之前，请务必进行备份。**

---

## 什么是 Driver Store Explorer？

Driver Store Explorer (RAPR) 是一款功能强大的工具，用于查看、管理和清理 Windows [驱动程序存储](https://learn.microsoft.com/zh-cn/windows-hardware/drivers/install/driver-store)。它面向高级用户和系统管理员。如果您不熟悉 Windows 内部机制，不建议使用此工具。

---


## 功能

### 核心操作
* **浏览和列表**：查看所有第三方驱动程序包的详细元数据（大小、版本、日期等）
* **添加/安装**：安装新驱动程序包，支持可选的自动设备安装
* **移除/删除**：删除单个或多个驱动程序，支持对正在使用的驱动程序进行强制删除
	_注意：移除或删除驱动程序的确切影响取决于系统状态和使用情况。请谨慎操作，因为移除可能影响设备功能或需要为某些硬件重新安装驱动程序。_
* **导出**：将选定或所有驱动程序备份到有组织的文件夹结构中
* **智能清理**：自动识别并选择旧的/未使用的驱动程序版本

### 高级功能
* **多种 API**：支持原生 Windows API、DISM 或 PnPUtil 后端，具备自动检测功能
* **在线和离线**：支持本地计算机或离线 Windows 映像驱动程序存储
* **设备关联**：查看已连接设备及其存在状态
* **批量操作**：支持多选批量操作，附带进度跟踪
* **实时搜索**：实时筛选和 CSV 导出，便于分析

### 用户界面
* **多语言**：支持 20 多种语言，包括从右到左的文字
* **可自定义**：可排序的列、分组和灵活的布局
* **视觉反馈**：颜色编码、选择高亮和详细日志记录

---

## 了解驱动程序状态和移除选项

- **旧驱动程序：** 当系统中存在更新版本时，驱动程序被视为"旧"驱动程序。移除这些驱动程序可以帮助释放空间并减少杂乱，但可能会影响与某些设备或配置的兼容性。建议在移除前备份驱动程序。"选取旧的驱动"功能可以自动识别旧驱动程序，但结果可能有所不同。
- **未使用的驱动程序：** "选择未使用的驱动"会选择没有关联设备的驱动程序，而不是已确认可以安全删除的驱动程序。杀毒软件、网络服务、打印机及其他软件所需的重要驱动程序也可能被选中。按钮和右键菜单在更改选择前都会显示警告，默认选项为"取消"。此警告默认启用，可在 **选项 > 选择未使用的驱动前显示警告** 中关闭。只要仍有这类驱动程序被勾选，状态栏就会保留黄色提醒；出错时显示为红色，但不会隐藏该提醒。成功导出驱动程序包后，已备份驱动程序的提醒会消失；导出 CSV 或备份失败则不会。删除前请检查所选驱动程序并进行备份。
- **启动关键驱动程序：** Windows 启动时可能需要这些驱动程序。除非开启 **选项 > 在旧驱动程序和未使用的驱动程序中包含启动关键驱动程序**，否则"选取旧的驱动"和"选择未使用的驱动"会跳过它们。
- **搜索时的选择：** 当搜索框筛选列表时，"全选"、"反选"和"选择"只会更改当前可见的驱动程序。"选取旧的驱动"和"选择未使用的驱动"会检查整个驱动程序存储，因此会先清除搜索，让选中的驱动程序全部保持可见。
- **灰色设备名称：** 设备名称显示为灰色的驱动程序与当前未连接的设备（如相机、手机或外置驱动器）相关联。如果移除这些驱动程序，将来重新连接设备时需要重新安装。
- **离线清理：** 由于无法可靠判断设备的使用情况，离线存储中禁用了旧驱动程序和未使用驱动程序的自动选择。您仍可以手动选择要移除的驱动程序。
- **强制删除：** 如果需要删除正在使用的驱动程序，请使用此选项。注意：此选项可能不适用于打印驱动程序。
---

## 截图
![Screenshot of DriverStoreExplorer](https://github.com/user-attachments/assets/2d7df896-494d-4bcd-b064-5f05696cd0d3)

---

## 安装

### 系统要求
- Windows 7 或更高版本
- .NET Framework 4.7.2 或更高版本
- 管理员权限

### 方式一：下载预编译版本（推荐）
1. 前往[最新版本页面](https://github.com/lostindark/DriverStoreExplorer/releases/latest)
2. 下载最新的 ZIP 压缩包
3. 将文件解压到您选择的文件夹中
4. 运行 `Rapr.exe`

### 方式二：通过 Winget 安装（推荐）
```powershell
winget install lostindark.DriverStoreExplorer
```
安装后，运行以下命令启动工具：
```powershell
rapr
```

### 方式三：通过 Scoop 安装
```powershell
scoop bucket add extras
scoop install driverstoreexplorer
```
安装后，运行以下命令启动工具：
```powershell
rapr
```

### 方式四：从源代码构建
1. 克隆或下载此仓库
2. 在 Visual Studio 2022 中打开 `Rapr.sln`
3. 构建解决方案（生成 → 生成解决方案 或 Ctrl+Shift+B）
4. 从输出目录运行可执行文件

---

## 项目历史
最初托管于 [https://driverstoreexplorer.codeplex.com/](https://web.archive.org/web/20190417132137/https://archive.codeplex.com/?p=driverstoreexplorer)。

## 致谢
- [ObjectListView](https://github.com/lostindark/ObjectListView)
- [Managed DismApi Wrapper](https://github.com/jeffkl/ManagedDism)
- [FlexibleMessageBox](https://www.codeproject.com/Articles/601900/FlexibleMessageBox-A-Flexible-Replacement-for-the)
- [Resource Embedder](https://github.com/0xced/resource-embedder)
- [PortableSettingsProvider](https://github.com/bluegrams/SettingsProviders)
- [Strong Namer](https://github.com/dsplaisted/strongnamer)

## 赞助商
Windows 上的免费代码签名由 [SignPath.io] 提供，证书由 [SignPath Foundation] 提供。

[SignPath.io]: https://signpath.io
[SignPath Foundation]: https://signpath.org
