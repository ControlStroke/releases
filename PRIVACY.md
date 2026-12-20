# Privacy Policy

Last updated: December 20, 2026

Control Stroke is a local-first Windows desktop application that controls The Handy over Bluetooth and other compatible devices through Intiface Central.

This policy explains what data Control Stroke handles and what data is not collected by the app.

## Summary

- The free desktop app does not require an account.
- The app does not include telemetry.
- The app does not upload scripts, videos, screen capture, device data, or logs to Control Stroke servers.
- Patreon login is optional and is used only to verify Pro access.
- The installed app contacts GitHub to check for updates.

## Local Data

Control Stroke may process or store data locally on your computer:

- Intiface WebSocket URL and connection settings;
- local app preferences;
- selected `.funscript` or compatible JSON files;
- optional local video references;
- saved local script entries;
- local troubleshooting logs shown inside the app;
- the taste profile and recorded sessions of the AI improviser;
- a random install identifier, the Pro license and an encrypted sign-in token, if you log in with Patreon.

This data is intended to stay on your computer unless you choose to share it.

## Screen Capture

Screen Sync processes screen information locally to derive motion signals. Control Stroke does not upload screen capture data to Control Stroke servers.

Your operating system or runtime may ask for screen capture permission. You control that permission through your local system settings.

## Device Control

Control Stroke talks to The Handy directly over Bluetooth, or to Intiface Central over a WebSocket connection whose address you set (by default, on the same computer).

Control Stroke does not collect device telemetry or send device usage history to Control Stroke servers.

## Updates

The installed app checks this repository for a new version shortly after it starts and every 6 hours while it runs, and downloads the installer from GitHub. GitHub receives the usual request data, such as your IP address. Control Stroke adds no account or usage data to these requests.

## Patreon Login

Pro access uses Patreon as the payment and membership provider. If you log in:

- Patreon handles your account login and payment. Control Stroke does not receive your password or card details;
- our server, which runs on Cloudflare, stores your Patreon user and member identifiers, tier, membership and trial status, billing period and the dates of checks;
- it also stores hashed session tokens and a hashed install identifier. A session expires after 90 days without use;
- records of Patreon membership notifications are deleted after 30 days, and rate-limit records after 2 days;
- the membership record is kept so that you can restore access. To have it deleted, message us on [Patreon](https://www.patreon.com/ControlStroke);
- the desktop app receives a Control Stroke license, not Patreon access tokens.

Do not send Patreon secrets, access tokens, payment details, or private account data through GitHub Issues.

## GitHub Issues

If you report a bug publicly on GitHub, the information you post is public. Do not include private files, sensitive screenshots, explicit media, personal data, or secret tokens.

## Third-Party Services

Control Stroke may link to or integrate with:

- GitHub, for downloads, app updates, release notes, and public issue reports;
- Patreon, for Pro access and project updates;
- Cloudflare, for checking Pro membership;
- Intiface Central and the Buttplug ecosystem, for local compatible device control.

Each third-party service is governed by its own terms and privacy policy.

## Adult Users

Control Stroke is intended for adult users only. Public support requests and GitHub Issues must stay non-explicit and software-focused.

## Changes

This policy may be updated as the product, entitlement backend, or release process changes. The current version will be published in this repository.

## Contact

For private requests, message us on [Patreon](https://www.patreon.com/ControlStroke). Use GitHub Issues for non-sensitive product questions and bug reports:

https://github.com/ControlStroke/releases/issues
