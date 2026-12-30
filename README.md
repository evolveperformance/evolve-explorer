# Evolve Explorer

A new desktop, taskbar, Start and file explorer for Windows 10 and 11. Free.

![The Evolve desktop: desktop icons, an open file window and the full-width taskbar over a plain dark wallpaper](media/desktop.jpg)

### [Download Evolve Explorer](https://github.com/evolveperformance/evolve-explorer/releases)

Windows 10 or 11, 64-bit, 33 MB. Signed by Evolve Performance.

> [!WARNING]
> **Alpha version.** Expect bugs. Try it in a virtual machine or on a spare Windows account before you use it on your main account.

[What's new](CHANGELOG.md) · [Report a problem or share an idea](https://github.com/evolveperformance/evolve-explorer/issues/new/choose) · [Discord](https://discord.gg/j6qzh5GQTW)

## Three ways to use it

- **Try it.** It runs from the downloaded file. Nothing is installed.
- **Install it as a file explorer.** Windows keeps its desktop, taskbar and Start.
- **Use it as your desktop.** Evolve replaces the desktop, taskbar and Start from your next sign-in.

**You can go back to Windows at any time.** In the Evolve desktop, press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd> and choose **Return to Windows**. [All ways back](#go-back-to-windows)

## A taskbar or a dock

Keep the full-width bar, switch to a floating dock, or pick one of six ready-made looks. Icons can grow under the pointer. Resting on an app shows its open windows, and you can drag a preview to move or snap its window.

![The Evolve desktop with a floating glass dock that shows a playing song, processor and memory use](media/glass-dock.jpg)

![The dock with a grown icon and the preview of an open picture above it](media/dock.jpg)

## Widgets you can use

Point at a widget on the taskbar to open its panel. Play and seek music, or start the stopwatch or a focus timer.

![The taskbar with the open music panel in the colors of the album cover](media/widgets.jpg)

## Several desktops with Win+Tab

Press <kbd>Win</kbd>+<kbd>Tab</kbd> to see your open windows and desktops. Make a new desktop, switch to another one, or drag a window onto it.

![Win+Tab with three open windows, two desktops and the button for a new desktop](media/desktops.jpg)

## Start, with your places next to your apps

Your apps are on the left, and six places you choose are on the right. Type to find apps and settings.

![Start with an app list, six Quick places and a search box](media/start.jpg)

## Two folders in one window

Open tabs, and split the window into up to four parts. ZIP files open like folders, so you can copy out just the file you need.

![A ZIP file open on the left, and one picture copied out of it on the right](media/files.jpg)

## Press Space to look inside a file

See pictures, text, Office files and the first page of a PDF without opening an app. It also works for most files inside a ZIP.

![A picture shown large over the folder it is in](media/quick-preview.jpg)

## Your own right-click menus and shortcuts

Move, hide and add commands in the right-click menus, and change the keyboard shortcuts of file windows and the desktop.

![The menu editor in Evolve Settings with the list of commands and a live preview of the menu](media/menus.jpg)

## Your picture, on the desktop and behind your files

Use a picture, a GIF or a video as the background. The wallpaper gallery shows your files, keeps your favorites and finds free live wallpapers from NASA, Wikimedia Commons and the Lumen collection. File windows, the taskbar and Start can take on matching colors.

![The wallpaper gallery in Evolve Settings with a large preview and thumbnails](media/wallpapers.jpg)

The pictures on this page show Evolve Explorer 0.3.0 to 0.5.0 with their normal dark colors. The dock is an option you can switch on. The wallpaper and the sample pictures are our own and are not included.

## Memory at idle

With no apps open, the Evolve desktop used 48 MB of memory in our test. Windows Explorer used 274 MB.

| Desktop | Version | Memory |
|---------|---------|-------:|
| **Evolve** | 0.2.0-alpha | **48 MB** |
| WinRust | 0.9.0 | 132 MB |
| Windows Explorer | Windows 11 25H2, 26200.6584 | 274 MB |
| Smooth with Explorer | 0.6.0 | 293 MB |

WinRust and Smooth are other desktops for Windows. Smooth needs Windows Explorer, so its number includes it.

<details>
<summary>How we measured</summary>

Windows 11 in a virtual machine with 8 GB of memory, the standard blue still wallpaper, and ten fresh sign-ins per desktop. The table shows the median. We added up the private committed memory of the desktop's own processes and helpers, including the Windows shell components that ran with each product. Shared memory, the Desktop Window Manager, other system processes and other apps are not included, so this is not the memory use of the whole PC.

</details>

## What you get

One Setup file with five programs:

| Program | What it does |
|---------|--------------|
| **Evolve Explorer** | File windows with tabs, search and archives, the desktop, and Open and Save dialogs |
| **Evolve Taskbar** | Taskbar, Start, search, notification icons, Alt+Tab, volume and network panels, clipboard history |
| **System Settings** | Windows settings pages that keep working without Windows Explorer, such as display, sound, network and Windows Update |
| **Evolve Store** | Microsoft's catalog of apps and games, for the time when the Microsoft Store app cannot start. It cannot install paid apps |
| **Evolve CLI** | Command-line tools for text, files, drives and cabinets |

## Install

You need Windows 10 or Windows 11, 64-bit (x64).

1. Open [Releases](https://github.com/evolveperformance/evolve-explorer/releases) and download `Evolve-Explorer-Setup.exe` from the newest version.
2. Run it and choose one of the three options.
3. Read the list of changes. Nothing changes before you confirm it.

Setup is signed by Evolve Performance. Windows may still show a warning, because the program is new. Before you continue, check that the publisher is **Evolve Performance**. If it is not, do not run the file. `SHA256SUMS.txt` in the release lists the checksum of every file.

Setup changes only your own Windows account and needs no administrator permission.

### What each option changes

**Try it without installing**

- Nothing is installed in Windows. Evolve runs from the downloaded file and saves its settings in the folder of that file.
- While it runs, the standard Open, Save and folder dialogs of other programs show Evolve's file picker where that is safe.

**Install Evolve as a file explorer**

- The programs go into `%LOCALAPPDATA%\Evolve\Explorer`.
- Windows gets a Start menu shortcut, an entry under **Settings > Apps > Installed apps**, the folder command **Open in Evolve Explorer**, and Evolve under **Open with** for archive files. Your default apps stay.
- A sign-in entry named **Evolve Explorer Updates** looks for updates once after Windows starts. It goes away when you switch off **Check for updates at startup**.
- While Evolve runs, the standard Open, Save and folder dialogs of other programs show Evolve's file picker where that is safe. You can switch this off in **Evolve Settings > File Explorer > Behavior**.
- Windows Explorer keeps the desktop, the taskbar, Start, your folders and Win+E.

**Use Evolve as my Windows desktop** (selected at first for a new installation)

- Everything from "Install Evolve as a file explorer", except that Windows Explorer no longer keeps the desktop.
- Evolve becomes the sign-in shell of your account. This is one registry value: `Shell` under `HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Winlogon`. From your next sign-in, Evolve provides the desktop, the taskbar and Start.
- From the first Evolve sign-in, folders and Win+E open in Evolve. A second sign-in entry, **EvolveExplorer**, keeps this working.
- Evolve starts your startup programs itself and leaves out the ones you switched off in Task Manager.
- You have to tick a box before Setup does this.

### One optional box in Setup

**Anonymous reports** is not ticked at first, and Setup shows it only for a new installation. See [What Evolve sends](#what-evolve-sends).

## Go back to Windows

Each of these gives the desktop, the taskbar and Start back to Windows Explorer:

- **Now:** press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd> in the Evolve desktop and choose **Return to Windows**.
- **From the next sign-in:** open **Evolve Settings > Desktop > At sign-in** and choose **Use Windows at sign-in**.
- **When Evolve does not start:** Windows Explorer starts instead. If the screen stays empty, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd>, choose **Run new task** and open `Restore Windows Explorer.cmd` in `%LOCALAPPDATA%\Evolve\Explorer`. The same file is in every release. It then signs you out, so save your work first.
- **Remove Evolve:** open **Windows Settings > Apps > Installed apps** and uninstall Evolve Explorer. Your own files stay. Your Evolve settings and its log files also stay, in `%LOCALAPPDATA%\Evolve`. You can delete that folder afterwards. If you used the clock setting, the uninstaller offers to put Windows' time settings back.

## What Evolve sends

There is no account and no advertising. These are the connections Evolve makes itself:

| What | When | What the other side receives |
|------|------|------------------------------|
| **Updates** | Once after each Windows start, on by default. Switch it off in **Evolve Settings > About** | Our servers `updates.evolveperf.com` and `212.132.124.69` receive your IP address and your Evolve version |
| **Anonymous reports** | About once a day, **only if you switch them on** | Evolve and Windows version, basic hardware, which Evolve switches are on, and the models of connected mice, keyboards and headsets, under a random number. No files, file names, user name, PC name or serial numbers. [Everything in detail](docs/REPORTS.md) |
| **Evolve Store** | When you use it | Microsoft's catalog receives your searches, the pages you open, your region and your language. Apps come from Microsoft or from their publisher |
| **Discover in the wallpaper gallery** | Only when you open Discover, or Favorites with wallpapers you have not downloaded | NASA, Wikimedia and GitHub (for the Lumen collection) receive your IP address, the topic or wallpaper you open, and the name and version of Evolve |
| **Calendar and account widgets** | Only if you add the widget and set it up | The service you chose receives your key or link, directly from your PC. Keys and private calendar links are stored encrypted for your Windows account |
| **Claude widget** | Only if you add it | It uses the sign-in that Claude Code saved on this PC to ask Anthropic for your usage |
| **Clock** | Only if you switch it on in System Settings | The time servers `time.cloudflare.com` and `time.nist.gov` receive the time request |

When you open a downloaded program, Evolve shows its publisher and lets the antivirus program on your PC scan it. For this, Windows can ask the publisher's certificate company whether the signature is still valid, and your antivirus program follows its own online settings.

Windows itself and the programs you start make their own connections. This list does not cover them.

## Known limits

- This is an alpha. Most changes were checked by automated tests, not by hand on many different PCs.
- Notifications from modern apps still belong to Windows.
- The desktops in Win+Tab are Evolve's own. They last until you sign out or the taskbar restarts, and Windows' own virtual desktops are not shown.
- After you make a new desktop in Win+Tab and switch back, another window than the one you used last can be active. Click the window you want to use.
- On a new, empty desktop, a window that a program opens by itself in the background can start behind the desktop. Its button is in the taskbar.
- You cannot reach the widget panels on the taskbar with the keyboard alone yet.
- Some apps that belong to Windows cannot start while Evolve is the desktop. Evolve brings its own Calculator, Clock, Photos, Media Player, Camera and Snip, and marks other apps that cannot start.
- A Microsoft Store link that another program hands straight to Windows still goes to the Microsoft Store app and fails while Evolve is the desktop.
- Screen recording and screen sharing programs may fail to capture a whole monitor while Evolve is the desktop.
- Evolve does not ask Microsoft's SmartScreen service about downloaded files. If you set SmartScreen to block, Evolve does not open downloaded programs, as long as its own check is on. If you turn that check off, downloaded programs can start without any warning.
- Some programs keep the Windows Open and Save dialogs, for example programs that run as administrator.
- Windows settings that Evolve does not have yet open the matching Windows tool or a page that says so.

## Problems and ideas

- **Something is broken, or you have an idea:** [open an issue](https://github.com/evolveperformance/evolve-explorer/issues/new/choose). Issues are public, so please leave out private data.
- **Security problem:** report it privately, see [SECURITY.md](SECURITY.md).
- **Anything else:** [Discord](https://discord.gg/j6qzh5GQTW) or <support@evolveperf.com>.

## The code is not open source for now

This repository has no source code. It is the place for the description, the Setup files, and your bug reports and ideas.

The code may be added here later if enough people want it. That is not a promise.

GitHub adds "Source code (zip)" and "Source code (tar.gz)" to every release by itself. Those two files only contain this page, not the program's code.

## Terms

Evolve Explorer is free to use, all rights are reserved, and it comes without a warranty. See [TERMS.md](TERMS.md). The licenses of the components from others that it contains are in `THIRD_PARTY_NOTICES.txt` in every release.
