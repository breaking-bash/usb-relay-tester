# USB relay tester

Switch and time USB relay boards on Windows and Ubuntu.

| On | Timer | Several relays |
|---|---|---|
| ![The window with a relay turned on](pictures/on.png) | ![A timer counting down](pictures/timer.png) | ![The menu with several relays, each with its own switch](pictures/several-relays.png) |

## What it does

- Turns relays on and off, and checks that the board confirms it
- Timers with your own times: on then off, wait then on, or repeat
- Short pulses, and a test that switches a relay several times and counts the confirmations
- Several relays and several boards at once, with your own names for the relays
- Shows the details of the board: model, ID, version and USB port
- Ubuntu: the command `relayctl` for the terminal and scripts
- Windows: control from a phone through a temporary web link with a password

## Which boards work

Boards that call themselves `USBRelay1` to `USBRelay8`, with the USB ID `16c0:05df`. They need no driver. On Windows, plug the board in and open the app: it shows a supported board by itself. On Ubuntu you can check with:

```bash
lsusb -d 16c0:05df
```

If this prints a line, the board is probably supported. Other devices use the same USB ID, so the name matters too. Boards with a serial chip, such as the CH340, do not work with this app.

## Install

Download the file for your computer from the [latest release](../../releases/latest):

| Computer | File |
|---|---|
| PC with 64-bit Windows 10 or 11 | `usb-relay-tester-0.3.1-windows-setup.exe` |
| PC with 64-bit Ubuntu | `usb-relay-tester_0.4.3_amd64.deb` |
| Raspberry Pi with 64-bit Ubuntu | `usb-relay-tester_0.4.3_arm64.deb` |

The Windows and Ubuntu apps have their own version numbers.

### Windows

Open the downloaded file and follow the steps. It installs for your user only and needs no administrator password.

Windows may show "Windows protected your PC", because the installer is not signed with a paid certificate. If you downloaded it from this page, choose **More info**, then **Run anyway**.

The window uses Microsoft Edge WebView2, which is part of Windows 11. If it is missing on Windows 10, the app tells you; it is free from Microsoft.

### Ubuntu

For Ubuntu 22.04 and newer; 26.04 is not tested yet. Run these commands once; new versions then come with your normal Ubuntu updates:

```bash
sudo wget -O /etc/apt/sources.list.d/usb-relay-tester.sources https://breaking-bash.github.io/usb-relay-tester/usb-relay-tester.sources
```

```bash
sudo apt update
```

```bash
sudo apt install usb-relay-tester
```

Or install a downloaded file, without automatic updates. Not sure which file? `dpkg --print-architecture` prints `amd64` or `arm64`.

Open a terminal in the download folder and run the line for your file:

```bash
sudo dpkg -i usb-relay-tester_0.4.3_amd64.deb
```

```bash
sudo dpkg -i usb-relay-tester_0.4.3_arm64.deb
```

The app needs no other packages. The window needs a desktop with X11, or Wayland with XWayland, which Ubuntu Desktop has.

## Use

Open **USB relay tester** from the Start menu or the applications menu.

On Ubuntu you can also use the terminal:

```bash
relayctl list                    # all connected relays
relayctl on                      # turn on
relayctl off                     # turn off
relayctl timer 1h30m             # on now, off after 1 hour 30 minutes
relayctl repeat 10s 5s           # 10 s on, 5 s off, until Ctrl+C
relayctl name "Water pump"       # give the relay a name
relayctl timer "Water pump" 5m   # with several relays, say which one
```

`relayctl help` shows all commands, and `man relayctl` explains them.

### Control from a phone (Windows)

Open **Internet** in the app and turn it on. The app shows a web link, a QR code and a password. The link goes through Cloudflare, and both are new each time. It is off until you turn it on.

Anyone who has the link and the password can switch your relays, so share them only with people you trust. The PC must stay on with the app open.

## Safety

- Closing the window, or pressing Ctrl+C in the terminal, ends a timer and turns its relay off. After a crash or a power cut a relay can stay on. Do not use this app where a relay in the wrong position could hurt someone or cause damage.
- The board reports the state it was told to take. It cannot measure whether the metal contact really moved.
- Never switch more than the rating printed on the relay. Mains voltage can kill: leave that wiring to a qualified person.

## Tested with

- A one-relay board (`USBRelay1`) on Windows 11, and on a Raspberry Pi 5 with Ubuntu 24.04
- Boards with several relays, several boards at once, and the Ubuntu version for PCs: so far only with simulated boards
- Windows 10, and control from a phone over the internet in this version: not tested yet

If you have such a board, please [tell me how it works](../../issues). Include the board's name, and on Ubuntu the output of `relayctl info`.

## Remove

Windows: **Settings > Apps > Installed apps > USB relay tester > Uninstall**. Ubuntu:

```bash
sudo apt remove usb-relay-tester
```

If you added the package source, remove it too:

```bash
sudo rm -f /etc/apt/sources.list.d/usb-relay-tester.sources
```

Your relay names and settings stay in `%APPDATA%\UsbRelayTester` on Windows and `~/.config/relayctl` on Ubuntu.

## Licence

Copyright 2026 nsivasamy. All rights reserved. You may install and use the app free of charge, privately and at work. Please share the link to this page, not the files. See [LICENSE.txt](LICENSE.txt).

The source code is not published here.
