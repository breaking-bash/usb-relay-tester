# USB relay tester privacy policy

Last updated: 29 December 2026
Publisher: nsivasamy

USB relay tester switches USB relay boards. It has no accounts, no advertising and no usage tracking, and the publisher does not receive your data.

## What stays on your computer

- The names you give your relays, the contact rating you type in, your timer settings and the colours you choose. They are kept in one file in your user folder.
- The activity list. It is kept only while the app is open.

## Control from a phone (Windows app, optional)

This is off until you turn it on. The app then starts Cloudflare's program `cloudflared`, which makes a temporary web link.

- Everything between the phone and your computer passes through Cloudflare: relay names, states, board details, activity, your commands and the password. Cloudflare can technically read it, and sees the IP addresses of your computer and the phone. [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/) applies.
- The phone's browser gets one cookie that keeps it signed in.
- The link and the password are new each time. The link closes when you turn it off or close the app.
- The publisher gets neither the link nor the password.

## Microsoft

The Windows app shows its window with Microsoft Edge WebView2, a part of Windows. Microsoft may collect diagnostic data about it, depending on your Windows settings. [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement) applies.

## Deleting your data

Turn phone control off, and remove the app. The Microsoft Store version's settings are removed with it. For the other versions, also delete the folder `%APPDATA%\UsbRelayTester` on Windows or `~/.config/relayctl` on Ubuntu.

## Changes and contact

Changes are published on this page with a new date. Questions: spikynavin@gmail.com
