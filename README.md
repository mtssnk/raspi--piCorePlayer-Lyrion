# Touchscreen Music Player (piCorePlayer + Lyrion)

A self-contained music player built on a Raspberry Pi 3B+ with the official 7" touchscreen v2. It stores its own music library on a USB drive, runs its own music server.
Only tested with Bluetooth.
Controlled via Raspi touchscreen, or other local network devices in browser.

**Built and tested on:**

| Part             | Model                                                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Computer         | **Raspberry Pi 3 Model B+** (1 GB RAM, built-in Wi-Fi and Bluetooth)                                                             |
| Screen           | **Raspberry Pi Touch Display 2, 7-inch** (720×1280, portrait), connected by DSI ribbon cable and powered from the Pi's GPIO pins |
| Operating system | **piCorePlayer 11.1.x, 64-bit**, with Lyrion Music Server and Jivelite-vis                                                       |

Other Pi models or displays may work, but would need the steps in the [Installation guide](docs/INSTALL.md) checking (see [Known limitations](#known-limitations)). The full parts list is under [Hardware](#hardware).

---

## Software layers at a glance

The player is a stack of software, each layer building on the one below it:

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │ 5. Controls     Jivelite-vis on the touchscreen                      │
 │                 Lyrion web UI / Material Skin in a phone or browser  │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 4. Player       Squeezelite: plays the stream from Lyrion            │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 3. Music server Lyrion Music Server: library, playlists, artwork     │
 │                 Samba: shares the music folder on the network        │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 2. Drivers and  VC4 graphics, Goodix touch, USB drive mount          │
 │    services     BlueZ (Bluetooth) + BlueALSA (Bluetooth audio)       │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 1. OS           piCorePlayer 11.1.x, 64-bit (Linux, runs from RAM)   │
 ├──────────────────────────────────────────────────────────────────────┤
 │ 0. Hardware     Pi 3B+, Touch Display 2, USB drive, Bluetooth chip   │
 └──────────────────────────────────────────────────────────────────────┘
   Added by this project, across the layers: a watchdog script that keeps
   Bluetooth and the player running, and a custom Jivelite startup script
   that waits for the touchscreen.
```

Everything runs on the Pi itself. For what each piece does, see [Software components](#software-components); for how audio flows between them, see [How it fits together](#how-it-fits-together).

---

## Documentation

| Document | For | Covers |
| --- | --- | --- |
| **[Part 1 – Using the music player](#part-1--using-the-music-player)** (below) | The everyday listener | Switching on and off, playing music, fixing common problems. No technical knowledge needed. |
| **[Part 2 – Technical overview](#part-2--technical-overview)** (below) | Anyone technical | How it fits together, hardware, software, quick reference, limitations |
| **[Installation guide](docs/INSTALL.md)** | Whoever builds it (a person or an AI assistant) | Rebuilding from a blank SD card, every setting and script, and why |
| **[Maintenance guide](docs/MAINTENANCE.md)** | Whoever looks after it | Moving networks, changing the Bluetooth device, debugging, adding music, remote access, backups, troubleshooting |

### Placeholders

Throughout the technical documents, replace these placeholders with your own values:

| Placeholder | Meaning                                             | Example                       |
| ----------- | --------------------------------------------------- | ----------------------------- |
| `<pi-ip>`   | The Pi's IP address on your network                 | `192.168.1.50`                |
| `<bt-mac>`  | The Bluetooth address of your speaker or headphones | `AA:BB:CC:DD:EE:FF`           |
| `<mount>`   | The mount point name you gave the USB drive         | `music` (giving `/mnt/music`) |

---

## Part 1 – Using the music player

### Switching it on

1. Switch the music player on at the plug.
2. Wait about **2 minutes**. The screen shows some text first, then the music menu.
3. Switch your **Bluetooth speaker or headphones on**. You can do this before or after switching on the player; the order doesn't matter.
4. The speaker connects by itself, usually within a minute. Many speakers play a short tone when they connect.

### How the speaker connects

You never need to connect the speaker yourself. Every 30 seconds, the player checks whether its speaker is connected, and if it isn't, it tries to connect it. It keeps doing this for as long as it's switched on. So:

- If the speaker is **off**, the player just keeps trying. Switch the speaker on at any time and it connects within about 30 seconds.
- If the speaker **switches off or goes out of range**, it reconnects within about 30 seconds of coming back. Press play again if the music had stopped.
- If a **phone or laptop is connected to the speaker**, the speaker won't accept the player as well. Disconnect it on the phone and the player takes the speaker back within about 30 seconds.

For the technical details, see [How the audio device reconnects](docs/INSTALL.md#how-the-audio-device-reconnects-polling).

### Playing music

- Tap through the menus on the screen to find an artist, album or song, then tap it to play.
- Tap the **music note** at the top right of the screen to see what's playing, with the album artwork.
- Use the volume control on the screen. If it's still too quiet, turn up the speaker itself.
- Make sure the player called **piCorePlayer** is selected. If music seems to play but you hear nothing, go to **Choose Player** and pick **piCorePlayer**.

### Switching it off

Please **don't just pull the plug**. The player keeps its music library on a memory card, and switching off at the wrong moment can damage it.

1. On the screen, go to **Settings → piCorePlayer → Shutdown**.
2. Wait until the screen goes dark and the small green light on the Pi stops flashing (about 30 seconds).
3. Now switch off at the plug.

### If something isn't working

Try these in order.

| Problem                                                           | What to do                                                                                                                                                                                                      |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **No sound**                                                      | Check the speaker is on and its volume is up. Then check your phone or laptop isn't connected to the speaker. If it is, disconnect it there, and the music player takes the speaker back within about a minute. |
| **The speaker keeps connecting to my phone instead**              | On your phone, go to its Bluetooth settings, tap the speaker and choose **Forget This Device**. Do the same on any tablet or laptop that has used the speaker.                                                  |
| **The screen doesn't respond to touch, or shows a mouse pointer** | Shut down as above if you can. If not, switch off at the plug, wait 10 seconds, and switch on again. Give it 2 minutes.                                                                                         |
| **Anything else**                                                 | Switch off at the plug, wait 10 seconds, switch back on, and wait 2 minutes. This fixes almost everything. If it doesn't, contact the person who looks after the device.                                        |

### Adding music or changing the speaker

Ask the person who looks after the device (see the [Maintenance guide](docs/MAINTENANCE.md)).

---

## Part 2 – Technical overview

### Contents

1. [How it fits together](#how-it-fits-together)
2. [Hardware](#hardware)
3. [Software components](#software-components)
4. [Quick reference](#quick-reference)
5. [Known limitations](#known-limitations)
6. [To do](#to-do)
7. [Credits](#credits)

For building and maintaining the player, see the [Installation guide](docs/INSTALL.md) and the [Maintenance guide](docs/MAINTENANCE.md).

### How it fits together

```
 USB drive (/mnt/<mount>)
        │  music files
        ▼
 Lyrion Music Server ──────────────► Phone / computer browser
 (library, playlists, artwork)        (Lyrion web UI, Material Skin)
        │  stream
        ▼
 Squeezelite player "piCorePlayer"  ◄── Jivelite on the touchscreen (controls it)
        │  audio  (-o bluealsa:DEV=<bt-mac>,PROFILE=a2dp)
        ▼
 BlueALSA ──► Bluetooth (bluetoothd) ──► Bluetooth speaker / headphones

 Watchdog script: keeps Bluetooth on, reconnects the audio device, restarts the player
 Custom Jivelite startup script: waits for the touchscreen so touch always works
```

The Pi is both the music server and the player. Nothing else on the network is needed apart from a device to manage it now and then.

### Hardware

| Item             | Details                                                                                                                                                                                                                          |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Computer         | Raspberry Pi 3B+ (1 GB RAM, built-in Wi-Fi and Bluetooth on one shared chip)                                                                                                                                                     |
| Display          | Raspberry Pi Touch Display 2, 7" (720×1280, used in **portrait**)                                                                                                                                                                |
| Display cable    | The **15-way to 15-way** ribbon cable (same width at both ends), plugged into the Pi's **DISPLAY** (DSI) connector, metal contacts facing the USB/Ethernet ports. The narrower "Standard–Mini" cable in the box is for the Pi 5. |
| Display power    | The GPIO power lead: small plug into **J1** on the display; **red to pin 2 (5V), black to pin 6 (GND)** on the Pi                                                                                                                |
| Storage (system) | microSD card, 8 GB or larger, with piCorePlayer                                                                                                                                                                                  |
| Storage (music)  | USB drive formatted **exFAT or FAT32**. A low-profile "nano" stick fits inside most cases.                                                                                                                                       |
| Power supply     | Official Raspberry Pi 5V 2.5A supply recommended. The Pi also powers the screen.                                                                                                                                                 |
| Audio            | Any Bluetooth audio device that supports A2DP (speakers, headphones, earbuds)                                                                                                                                                    |

> ⚠️ Connecting the display power lead the wrong way round can damage the display. Always check red = pin 2, black = pin 6, with the Pi switched off.

### Software components

| Component                                                | What it does                                                                                                                                                                                                                         |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **piCorePlayer (pCP) 11.1.x, 64-bit**                    | The operating system. A small Linux built on piCore that **runs from RAM**. Changes made over SSH are lost on reboot unless saved with `pcp bu` (see [Saving changes](#saving-changes-pcp-bu)). Has its own web interface for setup. |
| **Lyrion Music Server** (formerly Logitech Media Server) | The music server. Scans the USB drive, builds the library database, serves artwork, and streams music to players. Web UI on port 9000. Writes its database to the SD card.                                                           |
| **Material Skin** (Lyrion plugin)                        | A modern, phone-friendly web interface for Lyrion: `http://<pi-ip>:9000/material`.                                                                                                                                                   |
| **Squeezelite**                                          | The audio player. Receives the stream from Lyrion and sends audio to an output device. The main player is called **piCorePlayer**.                                                                                                   |
| **Jivelite-vis**                                         | The touchscreen interface. The "vis" fork of Jivelite is required for the Touch Display 2 and adds visualisers.                                                                                                                      |
| **VC4 graphics driver**                                  | The modern Pi display driver. Required by the Touch Display 2.                                                                                                                                                                       |
| **Goodix touch driver** (`goodix_ts`)                    | Driver for the display's touch controller.                                                                                                                                                                                           |
| **BlueZ** (`bluetoothd`, `bluetoothctl`)                 | The Linux Bluetooth system: pairing, connecting, powering the controller.                                                                                                                                                            |
| **BlueALSA** (`bluealsad`)                               | Bridges Bluetooth audio to ALSA so Squeezelite can play to a Bluetooth device.                                                                                                                                                       |
| **pCP BT Speaker Daemon**                                | pCP's own Bluetooth manager. **Replaced by a do-nothing placeholder** in this build (see [why](docs/INSTALL.md#3-pcps-bluetooth-daemon-is-replaced-by-a-placeholder)).                                                                              |
| **pCP BT Pairing agent** (`pcp-bt-agent`)                | Handles pairing requests.                                                                                                                                                                                                            |
| **Samba** (`smbd`)                                       | Shares the music folder on the network, so music can be copied from a computer.                                                                                                                                                      |
| **Watchdog script** (`sq-watchdog.sh`)                   | Custom script for this project. Keeps Bluetooth and the player running and reconnects the audio device.                                                                                                                              |
| **Custom Jivelite startup script**                       | Custom script for this project. Makes sure the touchscreen is detected before Jivelite starts.                                                                                                                                       |

### Quick reference

| What                         | Where                                                                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| pCP web interface            | `http://<pi-ip>`                                                                                                             |
| Lyrion web interface         | `http://<pi-ip>:9000`                                                                                                        |
| Lyrion classic settings page | `http://<pi-ip>:9000/Default/settings/index.html`                                                                            |
| Material Skin                | `http://<pi-ip>:9000/material`                                                                                               |
| SSH                          | `ssh tc@<pi-ip>` (user `tc`; the default password is in the piCorePlayer documentation, so **change it**, or use an SSH key) |
| Samba share (Mac)            | Finder → **Cmd+K** → `smb://<pi-ip>`                                                                                         |
| Default hostname             | `pCP` (try `pCP.local`)                                                                                                      |
| Music folder                 | `/mnt/<mount>`                                                                                                               |
| Save changes                 | `pcp bu`                                                                                                                     |
| Reboot / shut down           | `pcp br` / `pcp sd` (or the pCP Main Page, or the touchscreen: Settings → piCorePlayer)                                      |

> 💡 **Always check your prompt.** `tc@pCP:~$` means you're on the Pi. Your own username means you're on your own computer. Several commands in this guide run on your computer, so check which machine you're on before running one.

#### Saving changes (`pcp bu`)

pCP loads a clean system into RAM at every boot. Anything changed in `/home/tc` or `/usr/local/etc` (for example `pcp.cfg`, `pcp-bt.conf`, Jivelite settings, the watchdog) **must be saved with `pcp bu`**, or it's lost at the next reboot. Saving through the pCP web interface backs up automatically.

Files directly on the SD card's partitions (`/mnt/mmcblk0p1/config.txt`, `/mnt/mmcblk0p2/tce/...`) are written straight to the card and don't need `pcp bu`.

### Known limitations

- **One audio device at a time.** The player follows the single MAC address in its output setting.
- **No device buttons, no auto-play on connect.** These came from pCP's daemon, which is replaced.
- **Other devices can grab the audio device first.** The Pi takes it back only when they let go. Forget the device on phones and laptops.
- **Portrait only.** Landscape rotation didn't work with this display and Jivelite-vis.
- **No screen blanking.** The Blank Screen screensaver leaves the screen unable to wake by touch. Backlight-only blanking hasn't been tested.
- **Custom files sit outside pCP's updates.** After updating pCP or Jivelite-vis, re-check the custom Jivelite script, the placeholder daemon and the watchdog.
- **Pulling the plug** risks corrupting Lyrion's database on the SD card. Keep a recent full card image.
- **Tested on a Raspberry Pi 3B+ with piCorePlayer 11.1.x.** Other models need at least the touch controller address checking (see [Custom Jivelite startup](docs/INSTALL.md#5-custom-jivelite-startup-touchscreen-detection)).

### To do

- Explore assigning the player a static IP or other stable local address, using an approach supported by the local network.
- Explore a memorable, locally accessible URL or hostname for the player, without relying on a particular router or exposing it to the internet.

### Credits

This project is configuration and small scripts on top of other people's work:

- [piCorePlayer](https://www.picoreplayer.org/): the operating system and web interface
- [Lyrion Music Server](https://lyrion.org/): the music server
- [Material Skin](https://github.com/CDrummond/lms-material): the web and phone interface
- [Jivelite-vis](https://github.com/blaisedias/jivelite): the touchscreen interface fork
- [Squeezelite](https://github.com/ralph-irving/squeezelite), [BlueZ](http://www.bluez.org/) and [BlueALSA](https://github.com/arkq/bluez-alsa)

Raspberry Pi is a trademark of Raspberry Pi Ltd.
