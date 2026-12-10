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

Other Pi models or displays may work, but would need the steps in Part 2 checking (see [Known limitations](#known-limitations)). The full parts list is under [Hardware](#hardware).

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

This README has two parts:

- **[Part 1 – Using the music player](#part-1--using-the-music-player)**: for the everyday listener. No technical knowledge needed.
- **[Part 2 – Technical guide](#part-2--technical-guide)**: for whoever looks after the device. It covers how it's built and configured, how to move it to a new network or Bluetooth device, how to debug problems, and how to back it up.

Throughout Part 2, replace these placeholders with your own values:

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

For the technical details, see [How the audio device reconnects](#how-the-audio-device-reconnects-polling).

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

Ask the person who looks after the device (see [Part 2](#part-2--technical-guide)).

---

## Part 2 – Technical guide

### Contents

1. [How it fits together](#how-it-fits-together)
2. [Hardware](#hardware)
3. [Software components](#software-components)
4. [Quick reference](#quick-reference)
5. [How it was built](#how-it-was-built)
6. [Resilience configuration](#resilience-configuration)
7. [Moving to a different Wi-Fi network](#moving-to-a-different-wi-fi-network)
8. [Setting up or changing the Bluetooth device](#setting-up-or-changing-the-bluetooth-device)
9. [Finding MAC addresses](#finding-mac-addresses)
10. [Debugging Bluetooth connection problems](#debugging-bluetooth-connection-problems)
11. [Adding music and rescanning the library](#adding-music-and-rescanning-the-library)
12. [Remote access](#remote-access)
13. [Backups and restore](#backups-and-restore)
14. [Troubleshooting](#troubleshooting)
15. [Known limitations](#known-limitations)
16. [To do](#to-do)
17. [Reference: every file changed](#reference-every-file-changed)
18. [Credits](#credits)

---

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

---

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

---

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
| **pCP BT Speaker Daemon**                                | pCP's own Bluetooth manager. **Replaced by a do-nothing placeholder** in this build (see [why](#3-pcps-bluetooth-daemon-is-replaced-by-a-placeholder)).                                                                              |
| **pCP BT Pairing agent** (`pcp-bt-agent`)                | Handles pairing requests.                                                                                                                                                                                                            |
| **Samba** (`smbd`)                                       | Shares the music folder on the network, so music can be copied from a computer.                                                                                                                                                      |
| **Watchdog script** (`sq-watchdog.sh`)                   | Custom script for this project. Keeps Bluetooth and the player running and reconnects the audio device.                                                                                                                              |
| **Custom Jivelite startup script**                       | Custom script for this project. Makes sure the touchscreen is detected before Jivelite starts.                                                                                                                                       |

---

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

---

### How it was built

This is the order to set things up in, with the settings used.

#### 1. Flash piCorePlayer

1. Write the 64-bit piCorePlayer image to the microSD card with **Raspberry Pi Imager**.
2. Optionally add an SSH public key during setup (on a Mac or Linux machine: `ssh-keygen -t ed25519`, then paste the contents of `~/.ssh/id_ed25519.pub`).
3. pCP keeps its partitions tiny by design. Expand the data partition from pCP's web interface (resize filesystem) so there's room for Lyrion's database.

#### 2. Wi-Fi

In pCP: **Wifi Settings**. Enter the **SSID**, **password** and your two-letter **Country Code** (for example `GB` or `US`). Without the country code, pCP refuses to save ("SSID and Country Code MUST be entered!") because the radio stays disabled. Save and reboot.

Recommended: reserve a fixed IP address for the Pi in your router's DHCP settings (often called "Address Reservation" or "Static Lease").

> The Pi 3B+'s Wi-Fi and Bluetooth share one radio chip. **5 GHz Wi-Fi (or Ethernet) is strongly preferred**, because busy 2.4 GHz Wi-Fi interferes with Bluetooth audio.

#### 3. Lyrion Music Server

Install Lyrion on the Pi when pCP offers it (or later from pCP's Lyrion tab). Then install the **Material Skin** plugin from Lyrion's settings (**Manage Plugins**).

#### 4. USB music drive

1. Format the drive **exFAT or FAT32**. Mac-only (APFS, Mac OS Extended) and NTFS formats are best avoided.
2. In pCP, open the **Drives** tab, section **Pick from the following detected USB disks to mount**. Tick the drive, enter a mount point name (`<mount>`, for example `music`, with no spaces), untick any old drives that show "not Found", and click **Set USB Mount**.
3. Reboot (`pcp br`). pCP mounts drives at boot. Check with `mount | grep /mnt/<mount>` and `ls /mnt/<mount>`.
4. In Lyrion, set the media folder to `/mnt/<mount>` and run **Clear library and rescan everything** (see [Rescanning](#adding-music-and-rescanning-the-library)).

> FAT drives: if file or folder names contain accented characters (é, ü, ñ), install pCP's **extra file systems** for UTF-8 support (the note at the bottom of the Drives page), reboot, and rescan.

#### 5. Bluetooth

1. In pCP, install and enable Bluetooth (Tweaks / Bluetooth page). Make sure the **RPi built-in Bluetooth** controller is **On** at the bottom of the Bluetooth page. Reboot.
2. Pair the audio device and point the main player at it. See [Setting up or changing the Bluetooth device](#setting-up-or-changing-the-bluetooth-device).

#### 6. Touch Display 2 and Jivelite-vis

1. With the Pi **off**, connect the ribbon cable and the GPIO power lead (see [Hardware](#hardware)).
2. In pCP: **Tweaks → Jivelite Setup**. Set **VC4 = Yes**, **Rotation = 0** (portrait), **Autostart = Yes**, then click the **Jivelite Vis** install button and accept the reboot.
3. `/mnt/mmcblk0p1/config.txt` should end with:
   ```
   # force touch display
   dtoverlay=vc4-kms-dsi-ili9881-7inch
   dtoverlay=vc4-kms-v3d
   ```
   and keep `lcd_rotate=0` and `display_auto_detect=1`.
4. On the touchscreen, choose the language, the **Grid** skin (Joggler also works), and the **piCorePlayer** player.

Why portrait: landscape was tried. Jivelite's rotation setting rotated touch but not the display, which made the screen unusable, and the Raspberry Pi rotation methods only rotate the text console. Portrait is the display's native orientation.

#### 7. Jivelite settings

- **Screensavers are all off.** `whenPlaying` and `whenStopped` are set to `"false:false"` in `/home/tc/.jivelite/userpath-vis/settings/ScreenSavers.lua`.
  - The **Now Playing** screensaver froze the screen on the playlist page.
  - The **Blank Screen** screensaver switches the display off, and it appears to power down the touch controller as well, so a tap can't wake it.
- **Visualiser support (`-v`)** is enabled on the main player (`VISUALISER="yes"` in `pcp.cfg`). Jivelite-vis needs it.

---

### Resilience configuration

The goal is that the person using it never needs SSH. These changes make it start correctly and recover by itself.

#### 1. Squeezelite starts even if the audio device isn't there yet

**Squeezelite Settings → Max sample rate** = `44100-48000` (`-r 44100-48000`).

Without this, Squeezelite tries to open the Bluetooth output at startup, fails if the device hasn't connected yet, and exits. With a fixed rate list, it doesn't need the output until something plays.

The main player command line (shown on the Squeezelite Settings page) should look like:

```
squeezelite -n "piCorePlayer" -o bluealsa:DEV=<bt-mac>,PROFILE=a2dp -a 80:::0: -r 44100-48000 -v -C 5
```

#### 2. The main player sends audio straight to the Bluetooth device

**Output setting** = `bluealsa:DEV=<bt-mac>,PROFILE=a2dp` (typed in by hand, not picked from the list).

**Why**: Jivelite-vis only offers Now Playing views for **local** players. At this screen size, its only two Now Playing views are visualiser views, and its code (`NowPlayingApplet.lua`, around lines 541 to 563) removes visualiser views for non-local players. pCP's normal design creates a _separate_ player for each Bluetooth device. Jivelite treats that player as non-local, so its view list is empty and the Now Playing button does nothing. Making the local **piCorePlayer** play directly to Bluetooth keeps Now Playing working.

Don't use the `bt_<name>` outputs from the list. pCP's daemon removes and recreates those at startup, so they may not exist when the player needs them.

#### 3. pCP's Bluetooth daemon is replaced by a placeholder

File: `/home/tc/pcp-btspeaker-daemon.py`

```python
#!/usr/bin/env python3
# Placeholder: replaces pCP's BT Speaker Daemon so it doesn't start its own
# Bluetooth players. The watchdog (sq-watchdog.sh) reconnects the device instead.
# To restore pCP's daemon: delete this file, run pcp bu, and reboot.
import time
while True:
    time.sleep(3600)
```

pCP's start script (`/usr/local/etc/init.d/pcp-bt`, around lines 198 to 200) runs `/home/tc/pcp-btspeaker-daemon.py` instead of the real daemon if that file exists. Check it's in use with `ls -l /usr/local/bin/pcp-btspeaker-daemon.py` (it should point to `/home/tc/...`).

**Why**: with the main player using a Bluetooth output, the real daemon:

- **crashed at startup**. It assumes every Squeezelite with `bt_` in its output is one of its own, and fails parsing the MAC address (`UnboundLocalError: ... 'loc'` in `get_running_player_processes`).
- **started its own player for the device**, which grabbed the Bluetooth connection, so the main player stuck at 0:00.
- **kept trying to connect every paired device with Auto Connect on**, every 13 seconds. On the 3B+'s shared radio, that caused audio stutters on the connected device.

**What's lost**: the daemon's extras. The device's own play/pause buttons don't control Lyrion, and music doesn't start by itself when the device connects (press play).

#### 4. The watchdog

File: `/home/tc/sq-watchdog.sh`, started at boot from **pCP → Tweaks → User Commands** (`/home/tc/sq-watchdog.sh`).

```sh
#!/bin/sh
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# pCP watchdog: Bluetooth recovery, audio device reconnection, Squeezelite recovery
(
  sleep 30
  while true; do
    # Bluetooth service: restart if bluetoothd has died
    if ! ps | grep -q "[b]luetoothd"; then
      sudo /usr/local/etc/init.d/bluez restart
      sleep 5
      sudo /usr/local/etc/init.d/pcp-bt-agent restart
      sleep 5
    fi

    # Bluetooth controller: switch on if it's off
    if ! bluetoothctl show | grep -q "Powered: yes"; then
      bluetoothctl power on
      sleep 2
    fi

    # Audio device: take its address from piCorePlayer's output setting, reconnect if needed
    SPK=$(grep '^OUTPUT=' /usr/local/etc/pcp/pcp.cfg | sed -n 's/.*DEV=\([0-9A-Fa-f:]*\).*/\1/p')
    if [ -n "$SPK" ] && ! bluetoothctl info "$SPK" | grep -q "Connected: yes"; then
      bluetoothctl connect "$SPK"
    fi

    # Squeezelite: restart piCorePlayer if it has stopped
    if ! ps | grep -q "[s]queezelite.*piCorePlayer"; then
      sudo /usr/local/etc/init.d/squeezelite restart
    fi

    sleep 30
  done
) > /dev/null 2>&1 &
```

Every 30 seconds it:

- **restarts BlueZ** if `bluetoothd` has died. This was seen happening after some reboots.
- **switches the Bluetooth controller back on** if it's off.
- **reconnects the audio device** if it isn't connected. It reads the device's MAC from the player's `OUTPUT` setting, so **changing device only means changing the output setting**. There's nothing to edit in the script. Attempts fail quietly while the device is off, or while another device (a phone) holds it, and succeed within about 30 seconds of the device becoming free.
- **restarts the main player** if it has stopped.

Notes:

- The `export PATH` line matters. Programs started at boot don't search `/usr/local/bin`, where `bluetoothctl` lives.
- It uses `restart` rather than `start` for Squeezelite, because pCP's init script reports "already running" if the process died without cleaning up its pid file.
- Check it's running: `ps | grep [s]q-watchdog`.

Tested and passing: auto-connect after boot; device off/on; another device holding the audio device and then letting go; cold start from the plug.

##### How the audio device reconnects (polling)

The Pi doesn't wait for the Bluetooth device to announce itself. The watchdog **polls** it: every 30 seconds it asks BlueZ whether the device is connected (`bluetoothctl info <bt-mac>`). If not, it tries to connect (`bluetoothctl connect <bt-mac>`). It keeps trying forever, with no attempt limit and no back-off, so the order in which things are switched on doesn't matter.

| Situation                                                          | What happens                                                                                                                                                                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Device on before the Pi**                                        | The first check runs 30 seconds after the watchdog starts, near the end of boot. The device connects then.                                                                                                                         |
| **Device off at boot, switched on later**                          | Each attempt fails quietly while the device is off. The next check after it's switched on connects it, so it takes up to 30 seconds (plus a few seconds for the connection itself).                                                |
| **Device switched off, or goes out of range, while connected**     | BlueZ reports it as disconnected. The watchdog starts trying again and reconnects within about 30 seconds of it coming back.                                                                                                       |
| **Another device (a phone or laptop) is connected to the speaker** | Most speakers accept only one audio source, so the Pi's attempts are refused while the phone holds it. Once the phone disconnects or is switched off, the next check takes the speaker back, within about 30 seconds.             |
| **Speaker reconnects to the phone by itself**                      | If the phone is set to auto-connect, it can win the race after the speaker is switched on. The Pi keeps polling but can't connect until the phone lets go. The fix is **Forget This Device** on the phone (see [If something isn't working](#if-something-isnt-working)). |

Playback isn't affected while the device is away: Squeezelite doesn't open its output until something plays (see [setting 1](#1-squeezelite-starts-even-if-the-audio-device-isnt-there-yet)), so it doesn't crash when there's no device. If music was playing when the device dropped, press play again once it's reconnected.

This polling replaces pCP's BT Speaker Daemon, which reconnected every paired device every 13 seconds and caused audio stutters (see [why it was replaced](#3-pcps-bluetooth-daemon-is-replaced-by-a-placeholder)). Only the one device named in the `OUTPUT` setting is polled, and only while it isn't already connected, so the radio is left alone during playback.

#### 5. Custom Jivelite startup (touchscreen detection)

File: `/mnt/mmcblk0p2/tce/jivelite.sh`. It's on the SD card, so `pcp bu` isn't needed.

pCP's startup (`/usr/local/etc/init.d/pcp_startup.sh`, around line 1004) runs this file **instead of** the standard `/opt/jivelite/bin/jivelite.sh` if it exists.

**Why**: the standard script looks for a touchscreen **once**, when it starts. Sometimes the Goodix touch controller appears late, or doesn't come up after a software reboot. The script then starts Jivelite in **mouse mode**: a cursor appears and taps do nothing. Restarting only the `jivelite` binary doesn't help, because the script's loop relaunches it with the same settings.

The custom copy is the standard script with this block inserted after `export LOG=/var/log/pcp_jivelite.log`:

```sh
# --- Custom: wait for the touchscreen before detecting input devices ---
for i in $(seq 1 30); do
    grep -q Goodix /proc/bus/input/devices && break
    sleep 2
done
if ! grep -q Goodix /proc/bus/input/devices; then
    echo "Touchscreen missing after 60s, resetting Goodix driver" >> $LOG
    for i in 1 2 3; do
        echo 10-005d > /sys/bus/i2c/drivers/Goodix-TS/unbind 2>/dev/null
        sleep 1
        echo 10-005d > /sys/bus/i2c/drivers/Goodix-TS/bind 2>/dev/null
        sleep 3
        grep -q Goodix /proc/bus/input/devices && break
        modprobe -r goodix_ts; sleep 1; modprobe goodix_ts; sleep 3
        grep -q Goodix /proc/bus/input/devices && break
    done
fi
udevadm settle -t 10
# --- End custom ---
```

It waits up to 60 seconds for the touchscreen, resets the touch driver if it still hasn't appeared, then carries on exactly as the standard script does.

> `10-005d` is the touch controller's I²C address on a Pi 3B+ (bus 10, address `0x5d`). On other Pi models, check yours with `ls /sys/bus/i2c/devices/ | grep 005d` and adjust the block.

Check after a boot:

```
grep -E "touchscreen detection|Touchscreen missing" /var/log/pcp_jivelite.log
```

You should see `Automatic touchscreen detection found input device on eventN`. The number varies between boots, which is fine.

**To build it** (on a new install, or after updating Jivelite-vis):

```sh
STOCK=/opt/jivelite/bin/jivelite.sh
LINE=$(grep -n "^export LOG=" $STOCK | cut -d: -f1)
head -n $LINE $STOCK > /tmp/jl.sh
# ...append the custom block above to /tmp/jl.sh...
tail -n +$((LINE+1)) $STOCK >> /tmp/jl.sh
sudo cp /tmp/jl.sh /mnt/mmcblk0p2/tce/jivelite.sh
sudo chmod +x /mnt/mmcblk0p2/tce/jivelite.sh
```

**To remove it**: `sudo rm /mnt/mmcblk0p2/tce/jivelite.sh` and reboot.

#### 6. Wi-Fi

No custom Wi-Fi watchdog has been added. pCP's own Wi-Fi handling reconnects automatically if the network drops. For the most reliable Wi-Fi and Bluetooth together:

- use **5 GHz Wi-Fi** or **Ethernet** where possible (the 3B+ shares one radio between 2.4 GHz Wi-Fi and Bluetooth)
- reserve a fixed IP for the Pi on the router

The music itself plays without the network. Lyrion, the library and the player are all on the Pi. The network is only needed for phone or computer control, internet radio, and management.

---

### Moving to a different Wi-Fi network

The Pi only knows the networks it has been given. Choose one of these:

**Option A: set it up before moving** (easiest)
On the current network, open pCP → **Wifi Settings**, enter the new network's SSID, password and country code, and save. The Pi then joins the new network when it gets there. It can't reach the old network after this, so do it just before moving.

**Option B: use an Ethernet cable**
Plug the Pi into the new router with a cable, find its IP (see below), open pCP → **Wifi Settings**, enter the new Wi-Fi details, save, and reboot.

**Option C: put a Wi-Fi file on the SD card**
pCP can pick up a `wpa_supplicant.conf` placed on the SD card's boot partition (the drive called **PCP_BOOT** when the card is in a computer). Check the current piCorePlayer documentation for the exact file format before relying on this.

After moving:

- the IP address will be different (see below)
- consider reserving a fixed IP on the new router

#### Finding the Pi on a network

- Check the router's list of connected devices for **pCP** (or a MAC address starting `B8:27:EB`, which is common on Pi 3 models).
- From a computer on the same network, try `ping pCP.local` or `ssh tc@pCP.local`.
- The address appears on the touchscreen's text console during boot.

---

### Setting up or changing the Bluetooth device

The player follows **one** Bluetooth device: whichever MAC address is in its output setting.

#### Step 1: pair the device (new devices only)

Skip this if the device is already paired. It's listed on pCP's **Bluetooth** page under **Currently Paired Devices**.

**Through the web interface:**

1. Put the device in **pairing mode** (usually by holding its Bluetooth or power button until a light flashes).
2. pCP → **Bluetooth** page → **Scan** → select the device → **Pair**.

The placeholder daemon may stop web pairing from working. If so, temporarily disable it:

```sh
mv /home/tc/pcp-btspeaker-daemon.py /home/tc/pcp-btspeaker-daemon.py.off
pcp bu && pcp br
```

Pair the device. Then restore the placeholder and reboot:

```sh
mv /home/tc/pcp-btspeaker-daemon.py.off /home/tc/pcp-btspeaker-daemon.py
pcp bu && pcp br
```

**Or over SSH with `bluetoothctl`** (works with the placeholder in place):

```
bluetoothctl
```

Then, inside `bluetoothctl`, with the device in pairing mode:

```
power on
scan on
```

Wait until the device appears as `[NEW] Device <bt-mac> <name>`, then:

```
scan off
pair <bt-mac>
trust <bt-mac>
connect <bt-mac>
quit
```

`trust` matters. It lets the device reconnect in future without asking again.

#### Step 2: point the player at it

pCP → **Squeezelite Settings** → **Output setting**. Type in:

```
bluealsa:DEV=<bt-mac>,PROFILE=a2dp
```

Click **Save**. pCP restarts the player and saves the setting. Within about 30 to 60 seconds, the watchdog connects the device.

Or over SSH:

```sh
sudo sed -i 's/^OUTPUT=.*/OUTPUT="bluealsa:DEV=<bt-mac>,PROFILE=a2dp"/' /usr/local/etc/pcp/pcp.cfg
pcp bu
sudo /usr/local/etc/init.d/squeezelite restart
```

#### Step 3: tidy up

- On pCP's **Bluetooth** page, **untick Auto Connect** for any other paired devices, or **Forget** them. Unused devices with Auto Connect on cause constant connection attempts, which can make audio stutter on the 3B+.
- On every phone, tablet and laptop that has used the device, choose **Forget This Device**. Most audio devices reconnect to the last thing they used, and the Pi can't take a device from something that's holding it.

#### Step 4: check

```sh
ps | grep [s]queezelite                          # one piCorePlayer line with DEV=<bt-mac>
bluetoothctl info <bt-mac> | grep "Connected: "  # Connected: yes
```

Then play something on **piCorePlayer** and tap the music note to check Now Playing.

> **Earbuds:** true-wireless earbuds often connect through one bud only, and switch off in their case. Take both out of the case before connecting.

---

### Finding MAC addresses

A Bluetooth MAC address looks like `AA:BB:CC:DD:EE:FF` (six pairs of hexadecimal digits).

| Situation                              | How to find it                                                                                                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Already paired with the Pi**         | pCP → **Bluetooth** page → **Currently Paired Devices** → **BT Mac Address** column. Or over SSH: `bluetoothctl devices Paired` (or `bluetoothctl devices` on older BlueZ versions).        |
| **Not yet paired**                     | Put the device in pairing mode, then over SSH: `bluetoothctl --timeout 20 scan on`. New devices appear as `[NEW] Device AA:BB:CC:DD:EE:FF <name>`. Or use **Scan** on pCP's Bluetooth page. |
| **From the device or its app**         | Some devices print it on a label or in the manufacturer's app. Some phones show it in the device's Bluetooth details.                                                                       |
| **What the player is currently using** | `grep '^OUTPUT=' /usr/local/etc/pcp/pcp.cfg`. The address follows `DEV=`.                                                                                                                   |
| **The Pi's own Bluetooth controller**  | `bluetoothctl show`, on the first line: `Controller <mac>`.                                                                                                                                 |

Details about one device: `bluetoothctl info <bt-mac>`. It shows `Name`, `Paired`, `Trusted`, `Connected` and the supported profiles. An audio device should list `Audio Sink`.

---

### Debugging Bluetooth connection problems

Work through these in order. Each step depends on the one before.

#### 1. Is the Bluetooth service running?

```sh
ps | grep [b]luetoothd
```

No output means `bluetoothd` isn't running (`bluetoothctl` then prints nothing or hangs). Restart it:

```sh
sudo /usr/local/etc/init.d/bluez restart
sleep 5
sudo /usr/local/etc/init.d/pcp-bt-agent restart
```

The watchdog does this automatically within 30 seconds.

#### 2. Is the controller on?

```sh
bluetoothctl show | grep Powered
```

If it says `Powered: no`, run `bluetoothctl power on`. If that fails with `org.bluez.Error.Blocked`, Bluetooth is blocked at the system level:

```sh
rfkill list
sudo rfkill unblock bluetooth
bluetoothctl power on
```

#### 3. Is the chip itself healthy?

```sh
ls /sys/class/bluetooth                                   # should list hci0
dmesg | grep -i -E "bluetooth|hci" | tail -20             # look for timeouts or "hardware error"
```

If `hci0` is missing, or the log shows hardware errors, do a **cold power cycle** (shut down, unplug for 10 seconds). Repeated chip errors usually point to radio congestion or power problems; see step 7.

#### 4. Is the device paired and trusted?

```sh
bluetoothctl info <bt-mac>
```

| Result                           | Meaning and fix                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------- |
| `Device <bt-mac> not available`  | The Pi doesn't know this device. Pair it ([Step 1](#step-1-pair-the-device-new-devices-only)). |
| `Paired: no`                     | Pair it again.                                                                                 |
| `Trusted: no`                    | Run `bluetoothctl trust <bt-mac>`.                                                             |
| No `Audio Sink` in the UUID list | It isn't an audio output device, or it's paired in the wrong mode. Remove it and pair again.   |

#### 5. Can the Pi connect to it?

```sh
bluetoothctl connect <bt-mac>
```

| Error                                                          | Meaning and fix                                                                                                                                                                                                                |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `Connection successful`                                        | Working. Go to step 6.                                                                                                                                                                                                         |
| `br-connection-page-timeout`                                   | The device didn't answer. It's **off**, **out of range**, **asleep** (earbuds in their case), or **connected to another device**, which is the most common cause. Disconnect it from phones and laptops, or forget it on them. |
| `org.bluez.Error.InProgress`                                   | A connection attempt is already running, probably the watchdog's. Wait 30 seconds and check again.                                                                                                                             |
| `br-connection-key-missing`                                    | The device has forgotten the Pi (it was reset, or paired with too many devices). Remove it on the Pi (`bluetoothctl remove <bt-mac>`) and pair again.                                                                          |
| `br-connection-profile-unavailable`                            | No audio service is available to connect to. Check BlueALSA is running (`ps                                                                                                                                                    | grep [b]luealsad`, or the status lines on pCP's Bluetooth page) and restart it from that page if needed. |
| `org.bluez.Error.NotReady` / `No default controller available` | Go back to steps 1 and 2.                                                                                                                                                                                                      |

#### 6. Is the player using it?

```sh
ps | grep [s]queezelite
grep '^OUTPUT=' /usr/local/etc/pcp/pcp.cfg
```

You should see exactly **one** `piCorePlayer` line, with `-o bluealsa:DEV=<bt-mac>,PROFILE=a2dp`, matching `OUTPUT`.

| Result                                                               | Fix                                                                                                                                                                             |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No piCorePlayer line                                                 | `sudo /usr/local/etc/init.d/squeezelite restart`                                                                                                                                |
| Wrong MAC address in the line                                        | Fix the output setting ([Step 2](#step-2-point-the-player-at-it))                                                                                                               |
| Other Squeezelite lines (`bt_…`, or a player named after the device) | A second player is holding the device. Check the placeholder daemon is in place (`ls -l /usr/local/bin/pcp-btspeaker-daemon.py`). Stop the extra player with `sudo kill <pid>`. |
| `[squeezelite]` in square brackets                                   | A player that has exited. Harmless. It clears at the next reboot.                                                                                                               |

Test audio without Lyrion. With nothing playing, wait 10 seconds so Squeezelite releases the device, then:

```sh
speaker-test -D bluealsa:DEV=<bt-mac>,PROFILE=a2dp -c 2 -t wav -l 2
```

You should hear "Front Left, Front Right" twice.

- **You hear it, but Lyrion is silent:** the problem is the player or Lyrion. Check the right player is selected and its volume isn't 0.
- **Silence or an error:** the problem is the Bluetooth link. Recheck steps 1 to 5.

#### 7. Audio connects but stutters or drops

- **Other paired devices with Auto Connect on** cause connection attempts that interrupt audio. Untick Auto Connect for them on pCP's Bluetooth page.
- **2.4 GHz Wi-Fi** shares the radio with Bluetooth. Use 5 GHz Wi-Fi or Ethernet.
- **Distance and obstacles.** Move the device closer to the Pi.
- **Power:** `dmesg | grep -i voltage`. Any under-voltage messages mean the power supply isn't good enough.
- **Last resort:** a USB Bluetooth adapter takes Bluetooth off the shared chip entirely.

#### Watching it live

```sh
bluetoothctl            # then just watch: [CHG] lines show connects and disconnects as they happen
```

Press **Ctrl+D** to exit. Useful logs:

- `dmesg | grep -i -E "bluetooth|hci"`: kernel and chip messages
- `/var/log/pcp_bt.log`: pCP's Bluetooth daemon (only relevant if the real daemon is restored)

---

### Adding music and rescanning the library

1. Copy music to the USB drive, either over the network (Finder → **Cmd+K** → `smb://<pi-ip>`; share settings are on pCP's **Drives** tab), or by plugging the drive into a computer. If you take the drive out, shut the Pi down first, and remember pCP only mounts drives at boot.
2. Rescan in Lyrion. Open `http://<pi-ip>:9000/Default/settings/index.html` (or in Material Skin: **⋮ → Server settings**). Under **Rescan Media Library**, choose:
   - **Look for new and changed media files**: quick, for added music
   - **Clear library and rescan everything**: full rebuild, after swapping drives or if the library looks wrong
3. Click **Rescan**. Progress shows at the bottom of the page. **Don't power off during a scan**, because Lyrion is writing its database to the SD card.

---

### Remote access

| Method                         | How                                                                                                                                                               |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SSH**                        | `ssh tc@<pi-ip>`. Change the default password (`passwd`, then `pcp bu`) or use an SSH key, especially on networks you don't control.                              |
| **pCP web interface**          | `http://<pi-ip>`: Wi-Fi, Squeezelite, Bluetooth, drives, Jivelite, reboot/shutdown                                                                                |
| **Lyrion web / Material Skin** | `http://<pi-ip>:9000` and `http://<pi-ip>:9000/material`. Material Skin can be added to a phone's home screen like an app.                                        |
| **Phone apps**                 | Remote control: Material Skin in a browser, iPeng (iOS), Squeeze Client (Android). To play on the phone itself: LyrPlay or iPeng (iOS), Squeeze Client (Android). |
| **Samba**                      | `smb://<pi-ip>` (Finder → Cmd+K on a Mac; `\\<pi-ip>` in Windows Explorer)                                                                                        |
| **Away from home**             | Don't expose ports to the internet. Use a VPN into the home network (WireGuard or Tailscale; many routers have them built in).                                    |

---

### Backups and restore

| Backup              | What it covers                                                                               | How                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `pcp bu`            | pCP settings, saved **on the SD card**                                                       | Run on the Pi. Needed after SSH changes.                                                              |
| Settings copy       | pCP settings, copied **off** the card                                                        | On your computer: `scp tc@<pi-ip>:/mnt/mmcblk0p2/tce/mydata.tgz ~/pcp-backups/mydata-$(date +%F).tgz` |
| **Full card image** | Everything on the SD card: OS, settings, Lyrion database, custom scripts. **Not** the music. | On your computer (stops Lyrion while copying): see below                                              |
| Music               | The USB drive                                                                                | Copy it to a computer or NAS separately                                                               |

Full card image, run on your **computer** (macOS or Linux):

```sh
mkdir -p ~/pcp-backups
ssh tc@<pi-ip> "sudo /usr/local/etc/init.d/slimserver stop"
ssh tc@<pi-ip> "sudo dd if=/dev/mmcblk0 bs=1M" | gzip > ~/pcp-backups/pcp-full-$(date +%F).img.gz
ssh tc@<pi-ip> "sudo /usr/local/etc/init.d/slimserver start"
```

It takes a while, with no progress shown. Make a new image after any significant change, such as a new drive, a new audio device or a new network.

**Restore**: Raspberry Pi Imager → **Use custom** → select the `.img.gz` → write to a card of the **same size or larger** → boot.

---

### Troubleshooting

Start with the status check:

```sh
ps | grep [s]queezelite                          # one line: piCorePlayer with bluealsa:DEV=...
ps | grep [s]q-watchdog                          # watchdog running
bluetoothctl show | grep Powered                 # Powered: yes
SPK=$(grep '^OUTPUT=' /usr/local/etc/pcp/pcp.cfg | sed -n 's/.*DEV=\([0-9A-Fa-f:]*\).*/\1/p'); echo $SPK
bluetoothctl info $SPK | grep "Connected: "      # Connected: yes
grep Goodix /proc/bus/input/devices              # touchscreen present
mount | grep /mnt/                               # music drive mounted
```

| Symptom                                                           | Likely cause and fix                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Track stuck at **0:00**, no sound                                 | The player can't open the audio device. See [Debugging Bluetooth](#debugging-bluetooth-connection-problems), especially step 6.                                                                                                                                |
| **Device won't connect**                                          | See [Debugging Bluetooth](#debugging-bluetooth-connection-problems), step 5.                                                                                                                                                                                   |
| **Bluetooth controller off** / `bluetoothctl show` prints nothing | `bluetoothd` has died. The watchdog fixes it within 30 seconds; see [Debugging Bluetooth](#debugging-bluetooth-connection-problems), steps 1 and 2.                                                                                                            |
| **Mouse cursor** on screen / touch dead                           | Jivelite started before the touchscreen appeared. Check `grep Goodix /proc/bus/input/devices`. If missing, do a **cold power cycle**: the controller sometimes needs power removed. Don't use `killall jivelite`, which keeps the same (wrong) input settings. |
| **Screen dark, can't wake it**                                    | A **Blank Screen** screensaver is set. Set both screensavers off (see [Jivelite settings](#7-jivelite-settings)), `pcp bu`, reboot.                                                                                                                            |
| **Now Playing button does nothing**                               | The wrong player is selected. Use **Choose Player → piCorePlayer**. Bluetooth players created by pCP's daemon can't show Now Playing (see [why](#2-the-main-player-sends-audio-straight-to-the-bluetooth-device)).                                             |
| **"Problem connecting"** on the touchscreen                       | Jivelite's selected player doesn't exist. Choose **piCorePlayer**.                                                                                                                                                                                             |
| Squeezelite **"already running"** but not in `ps`                 | Stale pid file. Use `sudo /usr/local/etc/init.d/squeezelite restart`.                                                                                                                                                                                          |
| **"Can't open file for …"**                                       | The music drive isn't mounted. Check `mount                                                                                                                                                                                                                    | grep /mnt/`, the **Drives** tab, and reboot. |
| Music **stutters**                                                | See [Debugging Bluetooth](#debugging-bluetooth-connection-problems), step 7.                                                                                                                                                                                   |
| Garbled **accented names**                                        | FAT drive without UTF-8 support. Install pCP's extra file systems, reboot, rescan.                                                                                                                                                                             |
| Changes **lost after reboot**                                     | Forgot `pcp bu`.                                                                                                                                                                                                                                               |

Useful logs: `/var/log/pcp_jivelite.log` (touchscreen and Jivelite), `dmesg | grep -i -E "bluetooth|hci|goodix|voltage"` (kernel).

---

### Known limitations

- **One audio device at a time.** The player follows the single MAC address in its output setting.
- **No device buttons, no auto-play on connect.** These came from pCP's daemon, which is replaced.
- **Other devices can grab the audio device first.** The Pi takes it back only when they let go. Forget the device on phones and laptops.
- **Portrait only.** Landscape rotation didn't work with this display and Jivelite-vis.
- **No screen blanking.** The Blank Screen screensaver leaves the screen unable to wake by touch. Backlight-only blanking hasn't been tested.
- **Custom files sit outside pCP's updates.** After updating pCP or Jivelite-vis, re-check the custom Jivelite script, the placeholder daemon and the watchdog.
- **Pulling the plug** risks corrupting Lyrion's database on the SD card. Keep a recent full card image.
- **Tested on a Raspberry Pi 3B+ with piCorePlayer 11.1.x.** Other models need at least the touch controller address checking (see [Custom Jivelite startup](#5-custom-jivelite-startup-touchscreen-detection)).

---

### To do

- Explore assigning the player a static IP or other stable local address, using an approach supported by the local network.
- Explore a memorable, locally accessible URL or hostname for the player, without relying on a particular router or exposing it to the internet.

---

### Reference: every file changed

| File                                                        | Change                                                                                                                                                     | Saved by                 |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `/mnt/mmcblk0p1/config.txt`                                 | `dtoverlay=vc4-kms-dsi-ili9881-7inch`, `dtoverlay=vc4-kms-v3d`, `lcd_rotate=0`                                                                             | Written directly to card |
| `/usr/local/etc/pcp/pcp.cfg`                                | `OUTPUT="bluealsa:DEV=<bt-mac>,PROFILE=a2dp"`, Max sample rate `44100-48000`, `VISUALISER="yes"`, Jivelite VC4 = Yes, rotation 0, USB mount `/mnt/<mount>` | `pcp bu` / pCP web UI    |
| `/usr/local/etc/pcp/pcp-bt.conf`                            | Paired devices. `"Sqlt": [""]` (no extra options). Auto Connect off for unused devices.                                                                    | `pcp bu` / pCP web UI    |
| `/home/tc/pcp-btspeaker-daemon.py`                          | Placeholder replacing pCP's BT Speaker Daemon                                                                                                              | `pcp bu`                 |
| `/home/tc/sq-watchdog.sh`                                   | Watchdog: Bluetooth, device reconnection, Squeezelite                                                                                                      | `pcp bu`                 |
| pCP → Tweaks → User Commands                                | `/home/tc/sq-watchdog.sh`                                                                                                                                  | pCP web UI               |
| `/mnt/mmcblk0p2/tce/jivelite.sh`                            | Custom Jivelite startup that waits for the touchscreen                                                                                                     | Written directly to card |
| `/home/tc/.jivelite/userpath-vis/settings/ScreenSavers.lua` | `whenPlaying="false:false"`, `whenStopped="false:false"`                                                                                                   | `pcp bu`                 |

---

### Credits

This project is configuration and small scripts on top of other people's work:

- [piCorePlayer](https://www.picoreplayer.org/): the operating system and web interface
- [Lyrion Music Server](https://lyrion.org/): the music server
- [Material Skin](https://github.com/CDrummond/lms-material): the web and phone interface
- [Jivelite-vis](https://github.com/blaisedias/jivelite): the touchscreen interface fork
- [Squeezelite](https://github.com/ralph-irving/squeezelite), [BlueZ](http://www.bluez.org/) and [BlueALSA](https://github.com/arkq/bluez-alsa)

Raspberry Pi is a trademark of Raspberry Pi Ltd.
