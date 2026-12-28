# Desktop Icon Manager

**A small native Linux app for changing the icon of any application in your menu and dock, including Chrome web apps, without hand-editing `.desktop` files.**

On Linux, the icon an application shows in the app grid, the dock and the alt-tab switcher comes from a line in its `.desktop` file. Changing it by hand means finding the right file among a hundred or more, knowing that a dock ignores an icon given as a file path, rasterising the image into the icon theme at several sizes, and refreshing the icon cache. Chrome web apps (PWAs) add one more trap: if the launcher's `StartupWMClass` doesn't match the window Chrome opens, the dock can't connect the two and shows the wrong icon or a second, generic one. Desktop Icon Manager does all of this from one window: pick the app, pick an image, save.

Source code: [github.com/chrisnock-personal/desktop-icon-manager](https://github.com/chrisnock-personal/desktop-icon-manager)

![Desktop Icon Manager showing the ten Chrome web apps as a grid of cards, with Apple Music open in the edit panel](images/01-hero.png)

*The ten Chrome web apps on a Fedora 44 laptop, with Apple Music open in the edit panel: its icon, its `Icon=` value, and the Chrome web app settings that tie its windows to the dock.*

---

## At a glance

| | |
|---|---|
| **Every app in one place** | Reads every `.desktop` entry in the user and system application folders and shows them as a grid of icon cards or a compact list, previewing each icon the way the desktop finds it, with a search over names and icon values and filters for web apps and unsaved changes |
| **Change an icon properly** | Choose a PNG, JPG, SVG, ICO, BMP or WebP image: it is installed into the icon theme at every standard size and `Icon=` is set to a theme name, so docks and launchers pick it up |
| **Chrome web app fixes** | Spots Chrome PWA entries, shows their app ID, and sets `StartupWMClass` in one click so the dock matches the window to its launcher |
| **Safe edits** | Nothing is written until you press Save (or Ctrl+S); Save changes only the `Icon=` and `StartupWMClass=` lines; Discard reloads the entry from disk |

It is a single native binary (Rust and egui), with no GTK or Qt needed to run it, and has light and dark themes that follow the desktop's colour scheme.

---

## Every application in one place

The app reads every `.desktop` file in `~/.local/share/applications`, `/usr/share/applications` and `/usr/local/share/applications`. When the same file exists in more than one, your own copy wins, as it does in the desktop itself. By default each application is a card with its icon and name, a **PWA** badge for Chrome web apps and an orange dot when it has unsaved changes.

![The grid view: 174 applications from three folders as icon cards](images/02-all-apps.png)

*174 entries on a Fedora 44 GNOME laptop, 145 of them with a preview of their icon.*

An `Icon=` value is usually a name, not a file, and the desktop looks it up in the icon theme. The preview does the same: it searches your own icon folders first, then the active theme (Adwaita here) and the themes it inherits from, then hicolor and the pixmaps folders, and it renders SVG as well as PNG, JPEG, ICO, BMP and WebP. GNOME Settings panels and other symbolic icons, which are plain single-colour shapes, are drawn on a coloured tile so they stay visible in both themes. An entry gets a tile with its initial when there is nothing to show: on this laptop, 13 entries have no `Icon=` line at all, two web apps point at icon files that no longer exist, and a few KDE apps use icons that exist only in KDE's Breeze theme, which GNOME doesn't use either.

The search box matches both names and icon values, so "settings" finds 28 entries, most of them GNOME Settings panels whose names don't contain the word but whose icons are `org.gnome.Settings-…`. The filter buttons beside it narrow the view to **Web apps** (10 on this machine) or to entries with **Unsaved** changes, each with its count. The **List** view shows the same entries as compact rows with each one's `Icon=` value under its name, and the sun and moon button switches between the light and dark themes.

![The list view in the dark theme, searching for "settings": 28 of 174 entries, with Displays open in the edit panel](images/03-list-dark.png)

*The list view in the dark theme. Displays is a system entry in `/usr/share/applications`; the edit panel shows where its file lives.*

Opening an entry shows a large preview of its icon, its `Icon=` value, which you can also edit by hand, and the path of its `.desktop` file.

---

## Change an icon so the dock uses it too

**Choose image…** opens the desktop's own file picker, filtered to images.

![The system file picker open on the icons folder, previewing AppleMusic.png](images/04-file-picker.png)

The tool then does what you would otherwise do by hand:

1. Copies the original into your icons folder (`~/Pictures/Icons` unless you choose another).
2. Rasterises it to 16, 32, 48, 64, 128, 256 and 512 pixels (padding a non-square image to a square) and installs each into `~/.local/share/icons/hicolor/<size>/apps/` (an SVG goes into `scalable/` as it is), first removing whatever an earlier upload of the same name left there.
3. Writes a fallback into `~/.local/share/pixmaps`.
4. Runs `gtk-update-icon-cache` so the change shows straight away.
5. Sets `Icon=` to the bare theme name (`applemusic`), not a file path.

The theme name comes from the image's file name. If another app's icon already uses that name, because you uploaded `firefox.png` for a web app say, the tool adds `-custom`, so Firefox keeps its own icon. An image it can't read is reported as an error, and nothing is installed.

The last step is what makes the difference. A file manager will show an icon given as a path, but docks and panels look icons up by theme name for pinned and running apps, and can quietly ignore a path. Before the upload, Apple Music's entry pointed at `/home/chris/Pictures/Icons/AppleMusic.png`; after saving, its file had exactly one line changed, to `Icon=applemusic`.

<p>
  <img src="images/05-app-grid.png" width="370" alt="GNOME's app grid showing SIP Endpoint with its new blue phone icon">
  <img src="images/06-dock.png" width="192" alt="The GNOME dock showing the same app, running, with the new icon">
</p>

*A Chrome web app given a new icon: in the GNOME app grid, and running in the dock.*

---

## Chrome web apps that match their windows

Chrome names each installed web app's launcher after its app ID (`com.google.Chrome.flextop.chrome-<appid>-Default.desktop`), and the tool recognises them from that name or from an `Icon=` of the form `chrome-<appid>-Default`. For these entries the edit panel adds a **Chrome web app** section with the detected app ID and the `StartupWMClass=` value.

`StartupWMClass` is how the dock ties a window to its launcher. If it doesn't match the window, the dock can show the running app with a generic icon, or as a second icon next to the pinned one. **Fill from app ID** sets it to `chrome-<appid>-Default`.

![Google Chat's entry after Fill from app ID: StartupWMClass changed to chrome-pommaclcbfghclhalboakcipcmmndhcj-Default, waiting to be saved](images/07-pwa-autofill.png)

*On this machine six of the ten web apps had Chrome's `crx_<appid>` form. Google Chat's became `chrome-pommaclcbfghclhalboakcipcmmndhcj-Default`; its card gets an orange dot and the Unsaved count goes to 1 until it's saved.*

---

## Nothing changes until you save

Edits stay in the app until you press **Save changes** or Ctrl+S. Saving rewrites only the `Icon=` and `StartupWMClass=` lines of the `[Desktop Entry]` section (adding them if they are missing) and leaves every other line and section as it was. **Discard** reloads the entry from disk, and the refresh button in the header rescans every folder without losing edits you haven't saved yet.

Saving is safe against a crash or a full disk: the new file is written beside the old one, with the same permissions, and swapped in only when it is complete, so a launcher can't be left empty. System entries in `/usr/share/applications` belong to root and can't be changed in place, so saving one writes your edited copy to `~/.local/share/applications` under the same name, where it takes priority over the system one and survives package updates.

![Google Chat after saving: a tick on its card, "Saved" in the panel, Save and Discard greyed out again](images/08-saved.png)

Entries in `/usr/share/applications` belong to root, so saving one fails with a clear error. The fix is the desktop's own: copy the file into `~/.local/share/applications`, where your copy takes precedence, and edit that.

---

## Where your icons live

The status bar shows where chosen icons are kept and which application folders were read. Type a new folder and press Enter, or browse to one; it must be an absolute path and is created if it doesn't exist.

![The status bar: the icon folder /home/chris/Pictures/Icons and the three application folders](images/09-icons-dir.png)

---

## How it runs

A single binary for Linux x86-64, built with Rust and [egui](https://github.com/emilk/egui), that runs on X11 or Wayland (through XWayland) with OpenGL 2.1 or later. Each [release](https://github.com/chrisnock-personal/desktop-icon-manager/releases) has a prebuilt binary, which needs glibc 2.35 or later (Ubuntu 22.04, Debian 12 and newer), with a script that installs it with its icon and a menu entry. To build from source, a build script installs the few system libraries it needs with apt, dnf/yum, zypper, pacman or xbps, builds it, and optionally installs it to `~/.local/bin` with its own icon and a menu entry. Build and usage details are in the [project README](https://github.com/chrisnock-personal/desktop-icon-manager).

---

## Status

Version 1.1.1: a small, single-purpose tool. Its 36 unit tests cover reading malformed `Icon=` values without crashing, the icon theme lookup (theme order, inherited themes, your own icons overriding the theme, sizes and the pixmaps fallback), installing an uploaded image (every size, SVG, a JPEG named `.png`, unreadable files, re-uploads and names taken by other apps), saving entries without adding empty or duplicate keys, atomic saves, local copies of system entries, keeping unsaved edits across a refresh, and which launchers count as Chrome web apps (only those with a complete `chrome-<appid>-Default` ID, so a plain Chrome launcher is left alone).

Uploaded icons are named after the application, not the image file, so two apps given an `icon.png` don't share one, and the live preview waits for you to stop typing and skips files over 8 MB. A launcher that is a symbolic link is now edited where it really lives, not replaced by a copy. These fixes, from 24 November to 14 December, are on the main branch and will be in the next release. The file pickers run on their own thread, so the window keeps answering the desktop while one is open.

GitHub Actions builds and tests every change, and builds and publishes each tagged version as a release. The app screenshots on this page are from the current build, with its redesigned interface, run on Fedora 44 against a real laptop's application entries; the file picker, app grid and dock shots are from the author's GNOME desktop.
