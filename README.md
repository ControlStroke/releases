<p align="center">
  <img src="assets/control-stroke-icon.png" width="88" alt="Control Stroke icon">
</p>

<h1 align="center">Control Stroke</h1>

<p align="center">
  <b>Live motion for The Handy, made on your own PC.</b><br>
  Move a slider and the stroke changes with it. You don't need a script.
</p>

<p align="center">
  <a href="https://github.com/ControlStroke/releases/releases/latest"><b>Download for Windows</b></a> ·
  <a href="#android-beta"><b>Android (beta)</b></a> ·
  <a href="https://controlstroke.github.io/">Website and demo</a> ·
  <a href="#free-and-pro">Free and Pro</a> ·
  <a href="#install-and-connect">Install and connect</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

<p align="center">
  <img src="assets/ai-improviser.webp" width="804" alt="The AI Improviser tab: the motion curve gets shallower when intensity goes down and deeper when it goes up">
</p>

<p align="center"><sub>Demo mode, no device connected. 18+ only.</sub></p>

Control Stroke connects to The Handy directly over Bluetooth (firmware 4 or newer), with no cloud and no connection key. There is also a connection through [Intiface Central](https://intiface.com/), meant for other linear devices. We haven't tested it on real hardware yet.

## AI Improviser

A small model on your PC makes up the motion as it plays, for as long as you like. You steer it with speed, intensity, stroke range, improvisation, drift and twitches.

- It learns your taste from 👍, 👎 and the way you move the sliders. The profile stays on your computer, and you can export or reset it.
- Scenarios give a session a shape: Tease, Waves, To the peak or Marathon. You can take over at any moment.
- **Climax** surges to a peak, then cools down smoothly.
- Record what it played and save it as a `.funscript`.

## Screen Sync

<img src="assets/screen-sync.png" width="640" alt="The Screen Sync tab following a demo clip, with the detected motion highlighted">

Choose a window or a screen, and the device follows the motion it finds there. Sound from the computer helps set the speed and depth. It works best on continuous scenes with one clear movement. Fast cuts are harder to follow.

The picture and sound are processed on your PC and are not uploaded.

## Funscript player

<img src="assets/funscript.png" width="640" alt="The Funscript tab with a loaded script, its motion curve and playback controls">

Open a script, add the video if you have one, and press play. You can change the playback speed and the stroke range, and keep your scripts in a collection. The player is free and works offline.

## Manual

<img src="assets/manual.png" width="640" alt="The Manual tab with ten motion patterns">

Ten motion patterns: Classic, Pulse, Tease, Surge, Wave, Stutter, Edge, Ladder, Breath and Random.

## Studio

<img src="assets/studio.png" width="640" alt="The Studio tab with motion shape, intensity arc and duration settings">

Make a script from a motion shape, an intensity arc and a length, or create a draft from a video file. Edit it, play it, and save it as `.funscript`.

## Android (beta)

The same app for your phone, with the five main modes: AI Improviser, Screen Sync, Funscript player, Manual and Studio. It needs Android 8.0 or newer, and either The Handy with firmware 4 or newer or another linear device through Intiface Central running on the phone (not tested on real hardware yet).

1. Open the [latest release](https://github.com/ControlStroke/releases/releases/latest) on your phone and download the `.apk` file.
2. Open it. Android asks you to allow installing apps from your browser.
3. Turn the device on, switch it to Bluetooth mode and press **Connect**.

What is different from Windows:

- Screen Sync captures the whole screen and does not use sound. Apps and incognito tabs that block screen capture show black.
- The app does not update itself. Download the new file from the releases page.
- This is a beta: so far it has been tried on one phone and an emulator. Background modes may be limited by your phone's battery settings.

## Free and Pro

Everything is open for 7 days from your first device connection, with no account and no card. After that the Funscript player stays free.

| | Free | Pro |
|---|:---:|:---:|
| Funscript player | ✓ | ✓ |
| AI Improviser, scenarios and recording | | ✓ |
| Screen Sync | | ✓ |
| Manual, ten patterns | | ✓ |
| Studio | | ✓ |

Pro is a [Patreon membership](https://www.patreon.com/ControlStroke) at €7.99 a month. Cancel any time. If it is not for you, message us on Patreon within 14 days of the first charge and we refund that payment.

To unlock Pro, log in with Patreon inside the app. Pro goes online from time to time to check your membership; in between it works without internet.

## Install and connect

You need Windows 10 or 11 (64-bit), and either The Handy with firmware 4 or newer and a PC with Bluetooth, or another linear device connected through Intiface Central (not tested on real hardware yet).

1. **Download** the installer from the [latest release](https://github.com/ControlStroke/releases/releases/latest).
2. **Run it.** The installer is not code-signed yet, so Windows SmartScreen shows a warning. Compare the SHA-256 in the release notes with your file, then choose **More info** and **Run anyway**.
3. **Connect.** Turn the device on (The Handy must be in Bluetooth mode), close other apps that are connected to it, and choose Bluetooth. For Intiface Central, start its server first, then choose Intiface.

After that the app keeps itself up to date: it downloads new versions in the background and installs them when you restart it.

Use Control Stroke only with compatible devices you own and control.

## Privacy

- No usage tracking. Your scripts, captured picture and sound, and taste profile stay on your computer.
- No account for the trial or the player.
- The Windows app contacts GitHub to check for updates. When the trial starts, it sends our server a coded ID of the computer or phone, a random number and the app version, so that repeated trials can be counted and, on a phone, not started again. The Android app sends it again while it is open.
- Pro sign-in goes through Patreon and our server, which the app contacts again to renew your licence. We never receive your Patreon password or card details.

Read the [Privacy Policy](PRIVACY.md) and [Terms of Service](TERMS.md).

## Troubleshooting

Step-by-step guides: [The Handy won’t connect to Windows](https://controlstroke.github.io/guides/the-handy-not-connecting-windows.html) and [The Handy over Bluetooth on a PC](https://controlstroke.github.io/guides/the-handy-bluetooth-pc.html).

<details>
<summary><b>The Handy does not connect over Bluetooth</b></summary>

- Turn it on, switch it to Bluetooth mode and check that the firmware is version 4 or newer.
- Check that Bluetooth is on in Windows and the device is nearby.
- Close Intiface Central and any other app or phone that is connected to it, then press **Connect** again.
</details>

<details>
<summary><b>A script does not play</b></summary>

- Check that the device is connected.
- Check that the file is a valid `.funscript` or compatible JSON file.
</details>

<details>
<summary><b>Screen Sync does not start or feels jerky</b></summary>

- Choose the window or screen in the app's list. If it is missing, refresh the list.
- Keep the captured window open and not minimized: without a picture, the motion pauses.
- Raise **Smoothing** if the motion is jerky.
</details>

<details>
<summary><b>Another device, or The Handy with older firmware</b></summary>

These are meant to connect through [Intiface Central](https://intiface.com/), a separate free program. We haven't tested this route on real hardware yet, so treat it as experimental. The Handy with firmware 4 or newer does not need it.

- In Control Stroke, choose Intiface in Settings, or **Connect through Intiface Central instead** on the connection screen.
- Open Intiface Central and press **Start Server**.
- Check that the address in Control Stroke's Settings matches the one in Intiface, usually `ws://127.0.0.1:12345`.
- If Intiface sees the device but Control Stroke does not, press **Search again**.
</details>

## Feedback

Report bugs and setup problems in [GitHub Issues](https://github.com/ControlStroke/releases/issues). Include your Windows and Control Stroke versions, the device model, how it is connected, the Intiface Central version if you use it, and the relevant log lines.

Issues are public: please leave out private files, sensitive screenshots and explicit media.

---

<sub>The Handy is a trademark of Ohdoki AS. Android is a trademark of Google LLC. Intiface, Patreon and Windows are trademarks of their respective owners. These names are used only to describe compatibility and services. Control Stroke is an independent project and is not affiliated with, sponsored by or endorsed by them.</sub>
