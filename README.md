# Voxa: free voice dictation for Windows and Linux

**Hold a key. Speak. Let go.** Clean text lands wherever your cursor is.
Use it for essays, code, and talking to your AI. You speak about 3x faster than you type.

## [⬇ Download for Windows](../../releases/latest)

Click the link, then download **Voxa-Windows.zip** under *Assets*.

## Features

Hold to talk · Hands-free (double-tap to lock) · Auto clean-up · Backtrack ("2, actually 3") · Smart lists · Voice commands ("new line", "press enter") · Command Mode ("Hey Voxa, make this formal") · Styles · Dictionary · Snippets · Any language · Mic picker · Usage bar

## Setup (2 minutes)

1. **Unzip** the download and open `Voxa.exe`.
   If Windows shows a blue warning, click **More info**, then **Run anyway**. It shows because the app isn't code-signed.
2. **Paste a free Groq key** into Settings. Get one at [console.groq.com/keys](https://console.groq.com/keys).
3. **Pick your talk key.** Click the Talk key box and press the key you want. That key stops typing while it's bound, so choose one you never use.
4. **Hold the key, speak, release.** Your text pastes at the blinking cursor in any app.

Closing the window keeps Voxa running in the system tray. Right-click the tray icon to quit.

## Ubuntu / Linux

Works on X11 and Wayland (Ubuntu 22.04+). Voxa reads the talk key straight from the keyboard and types Ctrl+V through a virtual keyboard, so it needs access to both, one time:

```
sudo apt install python3 pipewire-bin          # usually already installed
sudo usermod -aG input $USER                   # read the talk key
echo 'KERNEL=="uinput", GROUP="input", MODE="0660", OPTIONS+="static_node=uinput"' | sudo tee /etc/udev/rules.d/60-voxa-uinput.rules
sudo udevadm control --reload && sudo udevadm trigger /dev/uinput
```

Log out and back in, then run `npm install && npm start` (or `npm run dist:linux` for an AppImage).

Differences from Windows:
- The talk key still reaches the focused app (Linux has no safe way to swallow it), so pick a modifier combo like the default Left Ctrl + Left Alt, or a key you never use.
- Paste sends Shift+Insert, so it works in terminals too. Voxa sets both the clipboard and the highlighted-text selection, so it doesn't matter which one a terminal pastes from.
- Command Mode works on the text you have highlighted. You don't need to copy it.

$USER being in the `input` group lets every program you run read your keystrokes. Undo it with `sudo gpasswd -d $USER input`.

## Privacy

Voxa runs on your PC. Audio is sent to Groq only to be transcribed, using your own key.

## Build it yourself

```
npm install
npm start          # run
npm run dist       # build (run on Windows)
npm run dist:linux # build an AppImage (run on Linux)
```
