# Changelog

What changed in each version of Evolve Explorer. The newest version is at the top.

## [0.5.0-alpha] - 2026-12-30

This release adds a wallpaper gallery and turns the taskbar widgets into small panels you can use.

### Added

- **Wallpaper gallery** in **Evolve Settings > Wallpapers** and in **System Settings > Personalization > Background**. See your pictures, GIFs and videos as thumbnails, preview one and apply it to all displays or to a single one. Files you add are copied into your library, and the originals stay where they are.
- **Favorites**: mark a wallpaper with the heart, or press **F**.
- **Discover** in the gallery: free live wallpapers from NASA, Wikimedia Commons and the Lumen collection, sorted by topic. Evolve contacts these sites only when you open Discover, or Favorites with wallpapers you have not downloaded.
- **Widget panels** on the taskbar. Point at a widget to see details and controls: play, pause and seek music, use the stopwatch and focus timer, or change the brightness. To keep the simple tooltips, turn off **Evolve Settings > Taskbar > Widgets > Show controls on hover**.

### Changed

- The music player takes its colors from the album cover.
- The sound, network, language and clock panels have a new look and open with one click. The microphone page shows a chart of the last few seconds.
- **Start** has a wider app list and flat, clearer Quick places, and shows how full your drive is in percent.
- **System Settings** can change the picture on the Start button too. The four tiles stay the default.

### Fixed

- The taskbar no longer crashes when a music player closes while its controls are updating.
- The brightness widget sets exactly the value you choose, also after you changed the brightness on the display itself.

## [0.4.0-alpha] - 2026-12-28

This release adds desktops you can switch with Win+Tab, and right-click menus and keyboard shortcuts you can change yourself.

### Added

- **Desktops in Win+Tab**, while Evolve is your Windows desktop. Create a desktop, switch to it, or drag a window onto another one; each shows a live picture of its windows. **Win+Ctrl+D** makes a new one, **Win+Ctrl+Left** and **Right** switch, and **Win+Ctrl+F4** closes one without closing its apps. Desktops last until you sign out or the taskbar restarts.
- **Change the right-click menus** in **Evolve Settings > Menus**: move, hide and add commands, separately for each place. You can reset each menu.
- **Change the keyboard shortcuts** of file windows and the desktop in **Evolve Settings > Menus > Keyboard shortcuts**. It tells you when a shortcut is already taken.
- **Evolve logo** as a picture for the Start button. The four tiles stay the default.

### Changed

- ZIP and other archive files have a folder icon with a zipper, and folders look the same on the desktop, in file windows and on the taskbar.
- Delete and Empty Recycle Bin questions grow with their text. When a text does not fit, a scroll mark shows that there is more.
- The check of a downloaded file keeps its results and buttons in view when the file name is long.
- The questions about running Evolve at sign-in and about changing a Windows setting are worded more clearly.

### Fixed

- In a split window, Delete, Cut, Rename and other file shortcuts always act on the file list you are using. Before, a click on an empty part of the other side's address bar could make them act on the files selected there.

## [0.3.0-alpha] - 2026-12-27

This is the first public release. It brings ready-made looks for the taskbar and window previews you can drag. Setup, updates and error messages now say in plain words what happens. It also fixes the desktop not coming back after an update or after **End task**.

### Added

- **Bar looks** in the taskbar's menu and in **Evolve Settings > Taskbar**: six ready-made taskbars. Rest the pointer on one to preview it, and go back to your own look at any time.
- **Drag a window preview** from the taskbar to move its window to another place or display, or to snap it. Press Escape to leave the window where it is.
- Glass can take its colors from your desktop picture, and can become calmer or solid while a window is maximized. Off by default.
- Taskbar icons respond when you click them, open an app or when an app needs attention. Reduced motion turns this off.
- **Restart Evolve** in the taskbar's menu.

### Changed

- **Setup** asks in plain words and shows the important changes first; **All changes** lists every one of them. It keeps its text size on small screens and scrolls, no longer asks about the clock, and its last page leads to Evolve Explorer.
- The question about a new version now offers **Install now** and **Later**, with a small link to turn update checks off.
- The recovery window says what each of its actions does. Update and preview errors give the reason and what you can do; technical details are in the log.
- The program icon is a plain folder without the Evolve logo, and the Start button shows four tiles.
- The welcome window asks one question: whether Evolve opens your folders. As the Windows desktop Evolve opens them itself, so nothing is asked.
- **Taskbar settings** in the taskbar's menu opens the taskbar page.
- **Glass dock look** is now one of the Bar looks and no longer turns on Music glow. If Music glow is on, it stays on; you can turn it off in **Evolve Settings > Taskbar**.

### Fixed

- After you update Evolve Explorer, your desktop and taskbar start as expected at the next sign-in. An update that was interrupted can be finished from Windows.
- Ending Evolve Explorer in Task Manager brings the desktop and taskbar back, also when it ends twice in quick succession.
- After you close Start, Run or a taskbar pop-up, you can keep typing in the window you were using.
- The dock no longer shows parts of other controls over the music player, the search box or the tray icons when it changes width.
- With Evolve as the Windows desktop, a glass taskbar shows Evolve's own background picture or color instead of the Windows wallpaper. Behind a video it still shows the Windows wallpaper.
- **App and browser control** says that downloaded programs open without a warning while the check is off.

### Removed

- The prayer times widget.
