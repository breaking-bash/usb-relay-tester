# USB relay tester

Switch and time USB relay boards on Ubuntu, in a window or from the terminal.

| On | Timer | Several relays |
|---|---|---|
| ![The window with a relay turned on](pictures/on.png) | ![A timer counting down](pictures/timer.png) | ![The menu with several relays, each with its own switch](pictures/several-relays.png) |

## What it does

- Turns relays on and off, and checks that the board confirms it
- Timers with your own times: on then off, wait then on, or repeat
- Short pulses, and a test that switches a relay several times and counts the confirmations
- Several relays and several boards at once, with your own names for the relays
- Shows the details of the board: model, ID, version and USB port
- The command `relayctl` for the terminal and scripts

## Which boards work

Boards that call themselves `USBRelay1` to `USBRelay8`, with the USB ID `16c0:05df`. To check yours, plug it in and run:

```bash
lsusb -d 16c0:05df
```

If this prints a line, the board is probably supported. Other devices use the same USB ID, so the name matters too. Boards with a serial chip, such as the CH340, do not work with this app.

## Install

Download the file for your computer from the [latest release](../../releases/latest):

| Computer | File |
|---|---|
| PC with 64-bit Ubuntu | `usb-relay-tester_0.4.3_amd64.deb` |
| Raspberry Pi with 64-bit Ubuntu | `usb-relay-tester_0.4.3_arm64.deb` |

Not sure? `dpkg --print-architecture` prints `amd64` or `arm64`.

Then open a terminal in the download folder and run the line for your file:

```bash
sudo dpkg -i usb-relay-tester_0.4.3_amd64.deb
```

```bash
sudo dpkg -i usb-relay-tester_0.4.3_arm64.deb
```

The app needs no other packages. The window needs a desktop with X11, or Wayland with XWayland, which Ubuntu Desktop has.

## Use

Open **USB relay tester** from the applications menu, or use the terminal:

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

## Safety

- Closing the window or pressing Ctrl+C ends a timer and turns its relay off. After a crash or a power cut a relay can stay on. Do not use this app where a relay in the wrong position could hurt someone or cause damage.
- The board reports the state it was told to take. It cannot measure whether the metal contact really moved.
- Never switch more than the rating printed on the relay. Mains voltage can kill: leave that wiring to a qualified person.

## Tested with

- A one-relay board (`USBRelay1`) on a Raspberry Pi 5 with Ubuntu 24.04
- Boards with several relays, several boards at once, and the PC version: so far only with simulated boards

If you have such a board, please [tell me how it works](../../issues). Include the output of `relayctl info`.

## Remove

```bash
sudo dpkg -r usb-relay-tester
```

Your relay names and settings stay in `~/.config/relayctl`.

## Licence

Copyright 2026 nsivasamy. All rights reserved. You may install and use the app free of charge, privately and at work. Please share the link to this page, not the files. See [LICENSE.txt](LICENSE.txt).

The source code is not published here.
