# Privacy Policy

Last updated: December 30, 2026

Control Stroke is a local-first application for Windows and Android that controls The Handy over Bluetooth. It can also connect through Intiface Central, which is meant for other compatible devices. We have not tested that connection on real hardware yet.

This policy explains what data Control Stroke handles and what data is not collected by the app. It also covers the feedback form on our website.

## Summary

- The trial and the free player do not require an account.
- The app does not track how you use it.
- When the 7-day trial starts, the app sends our server a coded ID of your computer or phone. See "Free Trial" below.
- The app does not upload scripts, videos, captured picture or sound, device data, or logs to Control Stroke servers.
- Patreon login is optional and is used only to verify Pro access.
- The installed Windows app contacts GitHub to check for updates. The Android app does not.

## Local Data

Control Stroke may process or store data locally on your computer or phone:

- Intiface WebSocket URL and connection settings;
- local app preferences;
- selected `.funscript` or compatible JSON files;
- optional local video references;
- saved local script entries;
- local troubleshooting logs shown inside the app;
- the taste profile and recorded sessions of the AI improviser;
- the start date of the free trial;
- a random install identifier, the Pro license and an encrypted sign-in token, if you log in with Patreon.

This data is intended to stay on your computer unless you choose to share it.

## Screen Capture

Screen Sync processes the picture of the window or screen you choose, and the sound your computer plays, locally to derive motion signals. Control Stroke does not upload captured picture or sound.

On Android, Screen Sync captures the whole screen of the phone and does not capture its sound. A notification is shown while capture is on.

Your operating system or runtime may ask for screen capture permission. You control that permission through your local system settings.

## Device Control

Control Stroke talks to The Handy directly over Bluetooth, or to Intiface Central over a WebSocket connection whose address you set (by default, on the same computer).

Control Stroke does not collect device telemetry or send device usage history to Control Stroke servers.

## Updates

The installed Windows app checks this repository for a new version shortly after it starts and every 6 hours while it runs, and downloads the installer from GitHub. GitHub receives the usual request data, such as your IP address. Control Stroke adds no account or usage data to these requests.

## Free Trial

On Android, the 7-day trial starts when you first connect a device. The app then sends our server, which runs on Cloudflare:

- a hash (SHA-256) made from the Android ID of your phone;
- a random number of this trial start;
- the app version;
- how long ago the trial started on the phone.

The app sends the same data again when it is opened and every few minutes while it is open, also after the trial has ended. The server answers with the date of the first trial start on this phone, so reinstalling the app continues the old trial instead of starting a new one. This is our legitimate interest in preventing misuse of the trial. Without an internet connection the trial works for one day until the date is confirmed. The server hashes the code and the number again and stores them with the number of starts and the dates of the first and last start. The record contains no name, account, IP address or other device data and is deleted 12 months after the last start. To limit abuse, the server also keeps a hash of your IP address, separately from this record, for up to 2 days. To object or to have it deleted, message us on [Patreon](https://www.patreon.com/ControlStroke).

On Windows, the 7-day trial starts when you first connect a device. The app then sends our server, which runs on Cloudflare:

- a code made from the Windows machine identifier with a one-way function. The identifier itself is not sent;
- a random number of this trial start;
- the app version.

We use this only to count how many computers start the trial and how often it is started again, which is our legitimate interest in preventing misuse of the trial. It does not change your access. The server hashes the code and the number again and stores them with the number of starts and the dates of the first and last start. The record contains no name, account, IP address or device data and is deleted 12 months after the last start. To limit abuse, the server also keeps a hash of your IP address, separately from this record, for up to 2 days. To object or to have it deleted, message us on [Patreon](https://www.patreon.com/ControlStroke).

## Patreon Login

Pro access uses Patreon as the payment and membership provider. If you log in:

- Patreon handles your account login and payment. Control Stroke does not receive your password or card details;
- our server, which runs on Cloudflare, stores your Patreon user and member identifiers, tier, membership and trial status, billing period and the dates of checks;
- it also stores hashed session tokens and a hashed install identifier. A session expires after 90 days without use;
- records of Patreon membership notifications are deleted after 30 days, and rate-limit records after 2 days;
- the membership record is kept so that you can restore access. To have it deleted, message us on [Patreon](https://www.patreon.com/ControlStroke);
- the app receives a Control Stroke license, not Patreon access tokens.

Do not send Patreon secrets, access tokens, payment details, or private account data through GitHub Issues.

## Website Feedback Form

You can write to us through the [feedback form](https://controlstroke.github.io/feedback.html) without an account. When you send it, our server, which runs on Cloudflare, stores:

- your message and whether it is about a problem, an idea or something else;
- your email address, if you enter one;
- the date and time.

We use this to fix problems, improve the app and reply to you if you left an email, which is our legitimate interest in supporting the people who use it. Messages are not public and are deleted after 12 months. To limit abuse, the server also keeps a hash of your IP address, separately from the message, for up to 2 days. To have a message deleted earlier, ask us through the same form or on [Patreon](https://www.patreon.com/ControlStroke).

Please leave out passwords, payment details and explicit content.

## Server Logs

When the app or the feedback form contacts our server, Cloudflare keeps a technical log of the request for up to 7 days. It can include the address requested, the time, your IP address, your approximate location and network provider, and details of your browser or app. It does not include the text of your message. We use these logs to find faults and stop abuse, which is our legitimate interest in keeping the service working.

## GitHub Issues

If you report a bug publicly on GitHub, the information you post is public. Do not include private files, sensitive screenshots, explicit media, personal data, or secret tokens.

## Third-Party Services

Control Stroke may link to or integrate with:

- GitHub, for downloads, app updates, release notes, and public issue reports;
- Patreon, for Pro access and project updates;
- Cloudflare, for checking Pro membership, counting trial starts and receiving website feedback;
- Intiface Central and the Buttplug ecosystem, for local compatible device control.

Each third-party service is governed by its own terms and privacy policy.

## Adult Users

Control Stroke is intended for adult users only. Public support requests and GitHub Issues must stay non-explicit and software-focused.

## Changes

This policy may be updated as the product, entitlement backend, or release process changes. The current version will be published in this repository.

## Contact

For private requests, use the [feedback form](https://controlstroke.github.io/feedback.html) or message us on [Patreon](https://www.patreon.com/ControlStroke). Use GitHub Issues for non-sensitive product questions and bug reports:

https://github.com/ControlStroke/releases/issues
