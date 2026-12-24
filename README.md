# Control Stroke

**An AI improviser for The Handy that runs entirely on your PC.**

Control Stroke drives your device live: a small local model improvises motion while you steer it with sliders — speed, intensity, stroke range, improvisation, drift and twitches. It learns what you like from 👍/👎 and from how you adjust it, and that taste profile never leaves your computer.

It connects to The Handy directly over Bluetooth (firmware 4 or newer), with no cloud and no connection key. Other linear devices work through Intiface Central. It also plays funscripts, has manual patterns, and Screen Sync follows the motion of any video on your screen.

18+ only. Use only with compatible devices you own and control. Keep device firmware, Intiface Central, and operating system permissions up to date.

![AI Improviser in demo mode](assets/ai-improviser.png)

Control Stroke is an independent project. It is not affiliated with or endorsed by the maker of The Handy or by Intiface.

## What makes it different

- **Live AI improviser.** No script needed: the model generates endless, non-repeating motion and reacts to slider changes within about a second.
- **Learns your taste, locally.** Likes, dislikes, slider corrections and session length shape what it plays next. Reset or export your profile any time.
- **Scenarios.** Ready-made arcs — tease, waves, build to peak, marathon — that you can take over at any moment.
- **Turn a session into a script.** Record what the improviser played and save it as a `.funscript`.
- **Private by design.** No usage tracking, no cloud processing, no account for the trial or the player.

## Download

Get the installer from [Releases](https://github.com/ControlStroke/releases/releases).

The installer is not code-signed yet, so Windows SmartScreen shows a warning on the first run: choose **More info**, then **Run anyway**. Compare the SHA-256 in the release notes with your file first.

The app then keeps itself up to date: it checks this page for new versions, downloads them in the background and installs them when you restart it.

## Requirements

- Windows 10 or 11, 64-bit.
- The Handy with firmware 4 or newer and a PC with Bluetooth, or
- another linear device connected through [Intiface Central](https://intiface.com/central/).

## First connection

**The Handy over Bluetooth:** turn the device on, close other apps that are connected to it, start Control Stroke and choose Bluetooth.

**Intiface Central:** start its server, then choose Intiface in Control Stroke. The default address is `ws://127.0.0.1:12345`; you can change it in Settings.

## Free and Pro

Everything is open for 7 days from your first device connection, with no account and no card. After that the Funscript player stays free.

| Free | Pro |
|---|---|
| Funscript player | Everything in Free |
| | AI improviser: live sliders, scenarios, taste learning, recording |
| | Screen Sync |
| | Manual mode: ten patterns |
| | Studio: make and edit scripts |

Pro is a [Patreon](https://www.patreon.com/ControlStroke) membership: €7.99 a month; cancel any time. If Pro is not for you, message us on Patreon within 14 days of the first charge and we refund that payment. Log in with Patreon inside the app to unlock it. Pro needs an internet check about every 48 hours; the player works offline.

## Privacy

Control Stroke is local-first:

- no usage tracking; the app contacts GitHub to check for updates;
- when the free trial starts, the app sends our server a coded ID of the computer, so that repeated trials can be counted;
- no cloud upload for scripts;
- no cloud upload for screen capture;
- the improviser model and your taste profile stay on your computer;
- no account required for the trial or the player.

Pro sign-in goes through Patreon. The app receives a Control Stroke licence, never your Patreon password or payment details.

See the full [Privacy Policy](PRIVACY.md).

## Terms

See the [Terms of Service](TERMS.md).

## Troubleshooting

### The app cannot connect to Intiface

- Start Intiface Central first.
- Confirm the WebSocket server is enabled in Intiface Central.
- Check that the app URL matches the Intiface URL, usually `ws://127.0.0.1:12345`.
- Restart Intiface Central and try Connect again.

### The device does not appear

- Pair the device in Windows if needed.
- Confirm Intiface Central can see the device.
- Use Scan in Control Stroke.
- Check device battery, firmware, and Bluetooth permissions.

### Script playback does not start

- Confirm the file is a valid `.funscript` or compatible JSON file.
- Check the app logs for parsing errors.
- Stop other active control modes before starting playback.

### Screen Sync does not start

- Allow screen capture when Windows or the browser runtime asks.
- Stop other active control modes first.
- Raise Smoothing if the motion is jerky.
- Stop and restart Screen Sync after changing the captured window or display.

## Feedback

Use [GitHub Issues](https://github.com/ControlStroke/releases/issues) for bug reports, setup problems, and release feedback.

When reporting a problem, include:

- Windows version;
- Intiface Central version, if you use it;
- Control Stroke release version;
- connection mode and device model;
- relevant log lines from the app.

Do not include private files, sensitive screenshots, or explicit media in public issues.
