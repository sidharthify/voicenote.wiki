voicenote is a soundboard for Linux and Windows. Whatever you play on it goes out to whoever's on the other end of your call, game or Discord server, while you hear it in your own headphones too.

Every sound is a pad on the board. You can add them with the file dialog, by dropping files onto the window, from a link, or by typing something for it to say. Each clip gets its loudness measured once when you add it (EBU R128), so a quiet clip and a really loud one end up at about the same level and you don't blow anyone's ears out.

## How it works on Linux
voicenote adds a mic called "voicenote" to PipeWire. Your real mic gets linked straight into it inside the PipeWire graph, so your voice never actually passes through the app and doesn't pick up any extra latency, the sounds just get mixed in on top of it. All you have to do is pick voicenote as the input in your voice app (or set it as your default input) and add some sounds.

## How it works on Windows
Windows won't let an app add a mic without a signed driver, so voicenote adds itself to the mic you already have. Keep that mic picked in Discord or your game and your sounds go out with your voice, there's nothing to switch to. It needs a one-time setup, which [voicenote on Windows](https://github.com/sidharthify/voicenote/wiki/voicenote-on-Windows) covers.

## Continue here
The next page covers what you need and how to install it.

**Continue: [Installing voicenote](https://github.com/sidharthify/voicenote/wiki/Installing-voicenote)**
