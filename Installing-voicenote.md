This section of the wiki covers what voicenote needs, how to install each build, and the two tools it can download for you.

## Requirements
- On Linux you need PipeWire 1.0 or newer.
- Global hotkeys on Wayland need the GlobalShortcuts portal, which KDE Plasma and GNOME 48 or newer have. Some wlroots compositors don't, and there's not much I can do about that.
- The tray icon on Linux needs a StatusNotifierItem host. KDE has one, GNOME needs the AppIndicator extension. Without one, closing the window just quits voicenote, so it never ends up running where you can't see it.
- There's no macOS build yet.

## AppImage
Grab the AppImage from the [Releases](https://github.com/sidharthify/voicenote/releases/latest) page, make it executable and run it:

```sh
chmod +x voicenote-x86_64.AppImage
./voicenote-x86_64.AppImage
```

It's built on Ubuntu 24.04, so it needs a distro with glibc 2.39 or newer, which lines up with the ones that ship PipeWire 1.0 anyway. It uses your system's PipeWire and Wayland libraries instead of bundling its own, since those have to match what's actually running.

## Flatpak
Grab the Flatpak from the [Releases](https://github.com/sidharthify/voicenote/releases/latest) page and install it, which pulls the runtime from Flathub the first time:

```sh
flatpak install --user voicenote-x86_64.flatpak
flatpak run io.github.sidharthify.voicenote
```

It comes with yt-dlp, and it can download Piper like the other builds. It doesn't update on its own either (it's not on Flathub yet), so grab the new one when there's a release.

## NixOS / Nix
Run it straight from the flake:

```sh
nix run github:sidharthify/voicenote
```

On NixOS, add the flake as an input and put `inputs.voicenote.packages.x86_64-linux.default` in your packages, which also installs the desktop entry and the icon.

The Nix package brings yt-dlp, ffmpeg and Piper along, so it never asks to download anything.

## Windows
Grab one of these from the [Releases](https://github.com/sidharthify/voicenote/releases/latest) page:
- `voicenote-setup-x86_64.exe` installs it for just your user (no admin needed) with a Start menu entry and an uninstaller.
- `voicenote-portable-x86_64.exe` is the whole app in one file, you can just run it from anywhere.

The exe isn't signed, so SmartScreen will probably warn you the first time. Click **More info** and then **Run anyway**.

## yt-dlp and Piper
Links need yt-dlp and text to speech needs Piper and a voice. Neither comes with voicenote, so the first time it opens it shows what each one is for, how big it is and where it comes from, with a download button for each. You can close that and get them later from the same places you'd use them.

| | Windows | Linux |
|---|---|---|
| yt-dlp | 24 MB | 41 MB |
| Piper | 22 MB | 26 MB |
| Voice | 63 MB | 63 MB |

They're the official builds from GitHub, kept in voicenote's own data folder (`tools` and `voices`), and deleting those folders removes them. If you already have `yt-dlp` or `piper` on your PATH, voicenote uses yours. Its own yt-dlp updates itself once it's a week old, because sites change and old versions stop working.

The standalone Piper builds are from 2023, and newer Piper needs Python. The downloads are for x86_64 only.

On Windows, if Piper says it needs the Visual C++ runtime, install [this one from Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## Continue here
On Windows there's a mic setup to do first, so read [voicenote on Windows](https://github.com/sidharthify/voicenote/wiki/voicenote-on-Windows) before the next page.

**Continue: [Using voicenote](https://github.com/sidharthify/voicenote/wiki/Using-voicenote)**
