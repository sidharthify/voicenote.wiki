This section of the wiki goes over what each part of voicenote does.

## Pads
Clicking a pad plays it, and right clicking it opens a panel on the side with its name, its hotkey, its volume and what pressing it again should do. It can restart the sound, layer another copy on top, stop it, or only play while you're holding it down. The two sliders up top are for what others hear and what you hear, and they're separate so you can keep your own headphones quiet without making the sounds any quieter for everyone else. Stop all is always there (Esc does the same thing).

Removing a pad shows an undo line for a few seconds, and Ctrl+Z works too. Everything can be done from the keyboard, the arrows move between pads, Enter or Space plays one, F2 renames it, Delete removes it, Shift+F10 opens its panel, Ctrl+F finds one by name and Ctrl+, opens settings.

## Editing and links
**Edit audio** in a pad's panel opens the clip as a waveform. You drag the start and end handles to keep only the part you want, set a fade in and a fade out, and hit preview to hear just that bit. Saving asks whether you want it as a new pad or in place of the old one, and either way it writes a new file, so the original on your disk never gets touched.

Links go through yt-dlp. Copy a link, press Ctrl+L and it's already filled in. Or paste a YouTube link (or anything else yt-dlp can handle), it downloads the audio with a progress bar, and the editor opens on it before it becomes a pad, because you almost never want the whole video.

## Text to speech
Type a line and voicenote says it into the mic with Piper, or saves it as a pad. The voice is `en_US-lessac-medium` from the Piper project on Hugging Face.

## Hotkeys and push-to-talk
Every pad can have a global hotkey, and so can stop all and saving a replay. On Wayland these go through the GlobalShortcuts portal, so KDE asks you once to allow them, and on X11 voicenote just grabs the keys itself.

If your voice app uses push-to-talk, set the same key in settings and voicenote holds it down for you while a sound plays, otherwise nobody hears anything. It goes down with the first sound and comes back up 150 ms after the last one ends, so the tail doesn't get cut off. It can be a keyboard key or a mouse side button (since that's what most people use), and it goes through the RemoteDesktop portal, which KDE also asks about once.

## Instant replay
voicenote keeps the last 40 seconds of whatever's playing on your desktop (never your mic) in memory. Press **Replay**, or its hotkey, and those 40 seconds get saved as a pad, which is great for clipping something funny someone just said.

## Voice effects
There's a picker next to the mic for pitch up, pitch down, robot, radio and echo. With an effect on, your mic has to go through voicenote to get processed, so it reaches the other side about one PipeWire buffer later (around 20 ms at the usual setting). With no effect it stays linked directly like before.

## Command line
With voicenote running, the same binary controls it, which is handy for scripts or binding a sound to something outside the app:

```sh
voicenote play airhorn
voicenote stop airhorn
voicenote stop-all
voicenote replay
voicenote list
voicenote show
```

These just call the `io.github.sidharthify.voicenote1` interface on the session bus (at `/io/github/sidharthify/voicenote`), which you can poke at directly too. Starting voicenote a second time brings up the window that's already open instead of starting another copy.

On Windows the same commands go over a named pipe instead of D-Bus.

## Files and memory
- Downloads, replays, saved speech and edits go into `~/.local/share/voicenote` until you pick another folder in settings, and each kind gets its own folder in there.
- The board and your settings live in `~/.config/voicenote/board.toml`, and you can edit it by hand if you want to.
- On Windows all of that lives in `%APPDATA%\voicenote`.
- Video files (mp4, m4v, mov, mkv and webm) get their audio saved as a WAV when you add them, and the video itself isn't touched. AC-3 and DTS audio can't be read.
- Clips stay decoded in memory so they play instantly, which costs about 11 MB per minute of audio. If you're very short on memory, starting it with `ICED_BACKEND=tiny-skia` draws without the GPU and saves some more.

## Continue here
The next page is about the Windows build. If you're on Linux and want to build voicenote yourself, skip to [Building and project structure](https://github.com/sidharthify/voicenote/wiki/Building-and-project-structure).

**Continue: [voicenote on Windows](https://github.com/sidharthify/voicenote/wiki/voicenote-on-Windows)**
