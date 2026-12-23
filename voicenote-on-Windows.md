This section of the wiki explains what voicenote changes on a Windows PC and where it behaves differently from the Linux build.

> [!NOTE]
> The Windows build is brand new, so if something's off please [open an issue](https://github.com/sidharthify/voicenote/issues).

## Setting up the mic
Windows won't let an app add a mic without a signed driver, so voicenote adds itself to the mic you already have. Keep that mic picked in Discord or your game and your sounds go out with your voice, there's nothing to switch to.

The first time you open it, press **Set up mic**. It asks for admin rights once and your audio stops for a second or two while Windows picks it up. This is what it changes:
- It puts a small audio plugin in `Program Files\voicenote` and adds it to every mic that's plugged in, next to whatever effects your driver already has there. For a new mic, voicenote asks again.
- It turns on a Windows setting (`DisableProtectedAudioDG`) that lets audio plugins load without Microsoft's signature. Equalizer APO needs the same one. It applies to the whole PC, so other unsigned audio plugins can load too, and some protected playback may refuse to run.
- **Remove** in settings, `voicenote mic-remove` or the uninstaller puts all of that back.

## Differences from Linux
- Your voice gets no extra delay, since it never leaves the mic. The two pitch effects add about 20 ms, like they do on Linux.
- Sounds and effects reach every app that uses the mic, and only while voicenote is running. Apps that open the mic in exclusive mode skip Windows' effects, so they only get your voice.
- Some anti-cheats may not like an unsigned plugin in the audio service. I haven't tested any.
- If a driver update resets your mic, voicenote notices and shows **Set up mic** again.
- Hotkeys and push-to-talk just work without asking for anything, and instant replay records whatever your default output is playing.
- The command line talks to the running copy over a named pipe instead of D-Bus, but the commands are the same.
- The board, your settings and everything voicenote saves live in `%APPDATA%\voicenote`.

## Continue here
The next page is for building voicenote yourself or changing it.

**Continue: [Building and project structure](https://github.com/sidharthify/voicenote/wiki/Building-and-project-structure)**
