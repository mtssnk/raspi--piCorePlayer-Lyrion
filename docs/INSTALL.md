# Installation guide

How to build the player from a blank SD card, the settings it uses, and why. Start with [Rebuild from scratch](#rebuild-from-scratch); the later sections hold the detail it links to.

Part of the [Touchscreen Music Player](../README.md) documentation. Replace placeholders such as `<pi-ip>`, `<bt-mac>` and `<mount>` with your own values (see [Placeholders](../README.md#placeholders)). Changes made on the Pi must be saved with `pcp bu` (see [Saving changes](../README.md#saving-changes-pcp-bu)). Addresses and everyday commands are in the [Quick reference](../README.md#quick-reference).

## Contents

1. [Rebuild from scratch](#rebuild-from-scratch)
2. [How it was built](#how-it-was-built)
3. [Resilience configuration](#resilience-configuration)
4. [Reference: every file changed](#reference-every-file-changed)

---

## Rebuild from scratch

Every step needed to build the player again, in order, from a blank SD card. It's written so a person or an AI assistant can follow it. The sections linked from each step explain the reasons.

**How to read the steps.** Each one starts with where it happens:

| Label            | Where                                                                                                                       |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **[Computer]**   | A terminal on your own Mac or Linux machine                                                                                 |
| **[Pi]**         | An SSH session on the Pi (`ssh tc@<pi-ip>`). The prompt shows `tc@pCP`.                                                     |
| **[pCP web]**    | pCP's web interface in a browser, `http://<pi-ip>`. These steps have no tested command-line equivalent: an AI assistant should ask a person to do them. |
| **[Lyrion web]** | Lyrion's settings page, `http://<pi-ip>:9000/Default/settings/index.html`                                                   |
| **[Hands]**      | Physical work with the hardware                                                                                             |
| **[Screen]**     | The touchscreen                                                                                                             |

Do the steps in order and run each **Check** before moving on. Run `pcp bu` after any change on the Pi, or it's lost at the next reboot (see [Saving changes](../README.md#saving-changes-pcp-bu)).

**You'll need:** the [hardware](../README.md#hardware), a computer with Raspberry Pi Imager and `ssh`, internet access for the Pi (pCP downloads extensions during setup), and ideally an Ethernet cable for the first boot.

### Step 1. Flash the card [Computer]

Write the **piCorePlayer 64-bit** image to the microSD card with Raspberry Pi Imager. Use the current image from the piCorePlayer website. The build was tested on 11.1.x. If Imager offers an SSH key option, generate a key with `ssh-keygen -t ed25519` and paste in the contents of `~/.ssh/id_ed25519.pub`.

**Check:** the card shows a drive called `PCP_BOOT` on your computer.

### Step 2. Assemble [Hands]

With the Pi unplugged:

1. Connect the display's ribbon cable and GPIO power lead (see [Hardware](../README.md#hardware): red to pin 2, black to pin 6).
2. Plug in the USB music drive and an Ethernet cable.
3. **Don't connect an HDMI monitor.** If one is plugged in at boot, Jivelite appears on the monitor instead of the touchscreen.

### Step 3. First boot and SSH [Computer]

1. Power on and wait about 2 minutes.
2. Find the Pi's IP address in your router's device list, or try `ping pCP.local` (see [Finding the Pi on a network](MAINTENANCE.md#finding-the-pi-on-a-network)).
3. `ssh tc@<pi-ip>`. The default password is in the piCorePlayer documentation.
4. **[Pi]** Change the password straight away: `passwd`, then `pcp bu`.

**Check:** the prompt shows `tc@pCP`.

### Step 4. Expand the data partition [pCP web]

pCP keeps its partitions small. Use the resize filesystem option in the web interface to give Lyrion's database room, and let it reboot.

**Check [Pi]:** `df -h /mnt/mmcblk0p2` shows most of the card's size.

### Step 5. Wi-Fi [pCP web]

Follow [Wi-Fi](#2-wi-fi): SSID, password and **country code**, then Save and reboot. Unplug the Ethernet cable and find the new IP address, because it changes when the Pi moves to Wi-Fi. Reserve a fixed IP for the Pi on your router.

**Check [Computer]:** `ssh tc@<pi-ip>` works with the Ethernet cable unplugged.

### Step 6. Lyrion and Material Skin [pCP web, Lyrion web]

1. **[pCP web]** Install Lyrion from the **Lyrion** tab, and make sure **Set Autostart** is **Yes** so it starts at boot. If pCP asks during setup whether to install it, answer **Yes**.
2. **[Lyrion web]** Install **Material Skin** from **Manage Plugins**.

**Check:** `http://<pi-ip>:9000/material` opens.

### Step 7. USB music drive [pCP web, Pi, Lyrion web]

1. **[pCP web]** Follow [USB music drive](#4-usb-music-drive): on the **Drives** tab, tick the drive, enter a mount point name (`<mount>`), and click **Set USB Mount**.
2. **[Pi]** `pcp br`. pCP mounts drives only at boot.
3. **[Lyrion web]** Set the media folder to `/mnt/<mount>`, click **Apply**, and run **Clear library and rescan everything**.

**Check [Pi]:** `mount | grep /mnt/<mount>` prints a line, and `ls /mnt/<mount>` lists your music.

### Step 8. Bluetooth [pCP web]

1. **Tweaks** → Bluetooth → **Install**.
2. At the bottom of the **Bluetooth** page, switch the **RPi built-in Bluetooth** controller **On**, click **Save**, and reboot.

**Check:** on the Bluetooth page, **BT Controller** and **Bluealsa** are green. **[Pi]** `bluetoothctl show | grep Powered` prints `Powered: yes`.

### Step 9. Pair the audio device [Pi]

Follow [Step 1: pair the device](MAINTENANCE.md#step-1-pair-the-device-new-devices-only) using `bluetoothctl`. Remember `pair`, `trust` and `connect`. Then follow [Step 3: tidy up](MAINTENANCE.md#step-3-tidy-up): untick **Auto Connect** for any other paired devices, and use **Forget This Device** on phones and laptops that know the audio device.

**Check:** `bluetoothctl info <bt-mac>` shows `Paired: yes` and `Trusted: yes`.

### Step 10. Point the player at the device [pCP web, Pi]

1. **[pCP web]** On **Squeezelite Settings**, type `bluealsa:DEV=<bt-mac>,PROFILE=a2dp` into **Output setting** (don't pick from the list). Set **Max sample rate** to `44100-48000` and click **Save**. See [resilience settings 1 and 2](#1-squeezelite-starts-even-if-the-audio-device-isnt-there-yet).
2. **[Pi]** Check that visualiser support is on, because Jivelite-vis needs it:
   ```sh
   grep -E '^(OUTPUT|VISUALISER)=' /usr/local/etc/pcp/pcp.cfg
   ```
   If `VISUALISER` isn't `"yes"`, turn it on and restart the player:
   ```sh
   sudo sed -i 's/^VISUALISER=.*/VISUALISER="yes"/' /usr/local/etc/pcp/pcp.cfg
   pcp bu
   sudo /usr/local/etc/init.d/squeezelite restart
   ```

**Check [Pi]:** `ps | grep [s]queezelite` shows one `piCorePlayer` line containing `bluealsa:DEV=<bt-mac>`, `-r 44100-48000` and `-v`.

### Step 11. Replace pCP's Bluetooth daemon with the placeholder [Pi]

Create `/home/tc/pcp-btspeaker-daemon.py` with exactly the contents shown in [setting 3](#3-pcps-bluetooth-daemon-is-replaced-by-a-placeholder). Write it with a here-document (`cat > /home/tc/pcp-btspeaker-daemon.py << 'EOF'` … `EOF`) rather than an editor. Then:

```sh
chmod +x /home/tc/pcp-btspeaker-daemon.py
pcp bu
```

The real daemon keeps running until the reboot in step 16.

### Step 12. Install the watchdog [Pi, pCP web]

1. **[Pi]** Create `/home/tc/sq-watchdog.sh` with exactly the script in [The watchdog](#4-the-watchdog), the same way. Keep the `export PATH` line. Then:
   ```sh
   chmod +x /home/tc/sq-watchdog.sh
   pcp bu
   ```
   Without `chmod +x`, it doesn't start at boot and no error is shown.
2. **[pCP web]** **Tweaks** → **User Commands**: enter `/home/tc/sq-watchdog.sh` in an empty slot and click **Save**.

### Step 13. Touchscreen and Jivelite-vis [pCP web, Pi, Screen]

1. **[pCP web]** **Tweaks** → **Jivelite Setup**: select **VC4 = Yes** and click **Set VC4**; select **Rotation = 0** and click **Set Rotation**; then click the **Jivelite Vis** install button (not standard Jivelite) and accept the reboot. The install downloads several files, so allow a few minutes.
2. **[Pi]** Add the display overlays to `config.txt` if they aren't there yet. The file is on the boot partition, so it doesn't need `pcp bu`:
   ```sh
   mount /mnt/mmcblk0p1
   grep -q '^dtoverlay=vc4-kms-dsi-ili9881-7inch' /mnt/mmcblk0p1/config.txt || echo 'dtoverlay=vc4-kms-dsi-ili9881-7inch' | sudo tee -a /mnt/mmcblk0p1/config.txt
   grep -q '^dtoverlay=vc4-kms-v3d' /mnt/mmcblk0p1/config.txt || echo 'dtoverlay=vc4-kms-v3d' | sudo tee -a /mnt/mmcblk0p1/config.txt
   grep -E 'dtoverlay=vc4|lcd_rotate|display_auto_detect' /mnt/mmcblk0p1/config.txt
   pcp br
   ```
   Each `dtoverlay` line should appear once, alongside `lcd_rotate=0` and `display_auto_detect=1`.
3. **[Screen]** Choose a language, the **Grid** skin, and the **piCorePlayer** player.

**Check:** taps work and no mouse pointer is shown.

### Step 14. Custom Jivelite startup [Pi]

Run the full **To build it** block in [Custom Jivelite startup](#5-custom-jivelite-startup-touchscreen-detection). It writes to the SD card, so it doesn't need `pcp bu`.

### Step 15. Screensavers off [Pi]

Jivelite creates its settings file the first time it runs (step 13), and the file needs `sudo` to edit:

```sh
F=/home/tc/.jivelite/userpath-vis/settings/ScreenSavers.lua
sudo sed -i -e 's/whenPlaying="[^"]*"/whenPlaying="false:false"/' -e 's/whenStopped="[^"]*"/whenStopped="false:false"/' $F
grep -E 'whenPlaying|whenStopped' $F
pcp bu
```

See [Jivelite settings](#7-jivelite-settings) for why: the Blank Screen screensaver also switches off touch.

### Step 16. Save and reboot [Pi]

```sh
pcp bu
pcp br
```

### Step 17. Final checks [Pi, Screen, Hands]

After the reboot, with the audio device switched on:

```sh
ps | grep [s]q-watchdog                          # the watchdog is running
ls -l /usr/local/bin/pcp-btspeaker-daemon.py     # ends with -> /home/tc/pcp-btspeaker-daemon.py
ps | grep [s]queezelite                          # one piCorePlayer line with DEV=<bt-mac>
bluetoothctl info <bt-mac> | grep "Connected: "  # Connected: yes, within about a minute of boot
grep -E "touchscreen detection|Touchscreen missing" /var/log/pcp_jivelite.log
```

Then test each of these by hand:

1. **After boot:** music plays on **piCorePlayer**, the music note opens Now Playing, and touch works.
2. **Device off, then on:** it reconnects within about 30 seconds. Press play.
3. **Another device takes it:** connect a phone to the audio device, then disconnect the phone. The Pi takes the device back within about 30 seconds.
4. **Cold start:** switch off at the plug, then on, with the audio device off. Switch the device on after boot. It connects by itself.

How reconnection works is explained in [How the audio device reconnects](#how-the-audio-device-reconnects-polling).

### Step 18. Back up [Computer]

Make a full card image now, and again after any big change. See [Backups and restore](MAINTENANCE.md#backups-and-restore).

---

## How it was built

The settings used for each part of the build, with the reasons. To rebuild the player, follow [Rebuild from scratch](#rebuild-from-scratch), which puts these steps and the [resilience configuration](#resilience-configuration) in the right order.

### 1. Flash piCorePlayer

1. Write the 64-bit piCorePlayer image to the microSD card with **Raspberry Pi Imager**.
2. Optionally add an SSH public key during setup (on a Mac or Linux machine: `ssh-keygen -t ed25519`, then paste the contents of `~/.ssh/id_ed25519.pub`).
3. pCP keeps its partitions tiny by design. Expand the data partition from pCP's web interface (resize filesystem) so there's room for Lyrion's database.

### 2. Wi-Fi

In pCP: **Wifi Settings**. Enter the **SSID**, **password** and your two-letter **Country Code** (for example `GB` or `US`). Without the country code, pCP refuses to save ("SSID and Country Code MUST be entered!") because the radio stays disabled. Save and reboot.

Recommended: reserve a fixed IP address for the Pi in your router's DHCP settings (often called "Address Reservation" or "Static Lease").

> The Pi 3B+'s Wi-Fi and Bluetooth share one radio chip. **5 GHz Wi-Fi (or Ethernet) is strongly preferred**, because busy 2.4 GHz Wi-Fi interferes with Bluetooth audio.

### 3. Lyrion Music Server

Install Lyrion on the Pi when pCP offers it (or later from pCP's **Lyrion** tab). Then install the **Material Skin** plugin from Lyrion's settings (**Manage Plugins**).

### 4. USB music drive

1. Format the drive **exFAT or FAT32**. Mac-only (APFS, Mac OS Extended) and NTFS formats are best avoided.
2. In pCP, open the **Drives** tab, section **Pick from the following detected USB disks to mount**. Tick the drive, enter a mount point name (`<mount>`, for example `music`, with no spaces), untick any old drives that show "not Found", and click **Set USB Mount**.
3. Reboot (`pcp br`). pCP mounts drives at boot. Check with `mount | grep /mnt/<mount>` and `ls /mnt/<mount>`.
4. In Lyrion, set the media folder to `/mnt/<mount>` and run **Clear library and rescan everything** (see [Rescanning](MAINTENANCE.md#adding-music-and-rescanning-the-library)).

> FAT drives: if file or folder names contain accented characters (é, ü, ñ), install pCP's **extra file systems** for UTF-8 support (the note at the bottom of the Drives page), reboot, and rescan.

### 5. Bluetooth

1. In pCP, install and enable Bluetooth (Tweaks / Bluetooth page). Make sure the **RPi built-in Bluetooth** controller is **On** at the bottom of the Bluetooth page. Reboot.
2. Pair the audio device and point the main player at it. See [Setting up or changing the Bluetooth device](MAINTENANCE.md#setting-up-or-changing-the-bluetooth-device).

### 6. Touch Display 2 and Jivelite-vis

1. With the Pi **off**, connect the ribbon cable and the GPIO power lead (see [Hardware](../README.md#hardware)).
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

### 7. Jivelite settings

- **Screensavers are all off.** `whenPlaying` and `whenStopped` are set to `"false:false"` in `/home/tc/.jivelite/userpath-vis/settings/ScreenSavers.lua`.
  - The **Now Playing** screensaver froze the screen on the playlist page.
  - The **Blank Screen** screensaver switches the display off, and it appears to power down the touch controller as well, so a tap can't wake it.
- **Visualiser support (`-v`)** is enabled on the main player (`VISUALISER="yes"` in `pcp.cfg`). Jivelite-vis needs it.

---

## Resilience configuration

The goal is that the person using it never needs SSH. These changes make it start correctly and recover by itself.

### 1. Squeezelite starts even if the audio device isn't there yet

**Squeezelite Settings → Max sample rate** = `44100-48000` (`-r 44100-48000`).

Without this, Squeezelite tries to open the Bluetooth output at startup, fails if the device hasn't connected yet, and exits. With a fixed rate list, it doesn't need the output until something plays.

The main player command line (shown on the Squeezelite Settings page) should look like:

```
squeezelite -n "piCorePlayer" -o bluealsa:DEV=<bt-mac>,PROFILE=a2dp -a 80:::0: -r 44100-48000 -v -C 5
```

### 2. The main player sends audio straight to the Bluetooth device

**Output setting** = `bluealsa:DEV=<bt-mac>,PROFILE=a2dp` (typed in by hand, not picked from the list).

**Why**: Jivelite-vis only offers Now Playing views for **local** players. At this screen size, its only two Now Playing views are visualiser views, and its code (`NowPlayingApplet.lua`, around lines 541 to 563) removes visualiser views for non-local players. pCP's normal design creates a _separate_ player for each Bluetooth device. Jivelite treats that player as non-local, so its view list is empty and the Now Playing button does nothing. Making the local **piCorePlayer** play directly to Bluetooth keeps Now Playing working.

Don't use the `bt_<name>` outputs from the list. pCP's daemon removes and recreates those at startup, so they may not exist when the player needs them.

### 3. pCP's Bluetooth daemon is replaced by a placeholder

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

### 4. The watchdog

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

#### How the audio device reconnects (polling)

The Pi doesn't wait for the Bluetooth device to announce itself. The watchdog **polls** it: every 30 seconds it asks BlueZ whether the device is connected (`bluetoothctl info <bt-mac>`). If not, it tries to connect (`bluetoothctl connect <bt-mac>`). It keeps trying forever, with no attempt limit and no back-off, so the order in which things are switched on doesn't matter.

| Situation                                                          | What happens                                                                                                                                                                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Device on before the Pi**                                        | The first check runs 30 seconds after the watchdog starts, near the end of boot. The device connects then.                                                                                                                         |
| **Device off at boot, switched on later**                          | Each attempt fails quietly while the device is off. The next check after it's switched on connects it, so it takes up to 30 seconds (plus a few seconds for the connection itself).                                                |
| **Device switched off, or goes out of range, while connected**     | BlueZ reports it as disconnected. The watchdog starts trying again and reconnects within about 30 seconds of it coming back.                                                                                                       |
| **Another device (a phone or laptop) is connected to the speaker** | Most speakers accept only one audio source, so the Pi's attempts are refused while the phone holds it. Once the phone disconnects or is switched off, the next check takes the speaker back, within about 30 seconds.             |
| **Speaker reconnects to the phone by itself**                      | If the phone is set to auto-connect, it can win the race after the speaker is switched on. The Pi keeps polling but can't connect until the phone lets go. The fix is **Forget This Device** on the phone (see [If something isn't working](../README.md#if-something-isnt-working)). |

Playback isn't affected while the device is away: Squeezelite doesn't open its output until something plays (see [setting 1](#1-squeezelite-starts-even-if-the-audio-device-isnt-there-yet)), so it doesn't crash when there's no device. If music was playing when the device dropped, press play again once it's reconnected.

This polling replaces pCP's BT Speaker Daemon, which reconnected every paired device every 13 seconds and caused audio stutters (see [why it was replaced](#3-pcps-bluetooth-daemon-is-replaced-by-a-placeholder)). Only the one device named in the `OUTPUT` setting is polled, and only while it isn't already connected, so the radio is left alone during playback.

### 5. Custom Jivelite startup (touchscreen detection)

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

**To build it** (on a new install, or after updating Jivelite-vis), run this whole block on the Pi. It copies the standard script and inserts the custom block after its `export LOG=` line:

```sh
STOCK=/opt/jivelite/bin/jivelite.sh
LINE=$(grep -n "^export LOG=" $STOCK | cut -d: -f1)
head -n $LINE $STOCK > /tmp/jl.sh
cat >> /tmp/jl.sh << 'EOF'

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

EOF
tail -n +$((LINE+1)) $STOCK >> /tmp/jl.sh
sudo cp /tmp/jl.sh /mnt/mmcblk0p2/tce/jivelite.sh
sudo chmod +x /mnt/mmcblk0p2/tce/jivelite.sh
grep -n -A 2 "^export LOG=" /mnt/mmcblk0p2/tce/jivelite.sh
```

The last line should show the `# --- Custom` block straight after `export LOG=/var/log/pcp_jivelite.log`.

**To remove it**: `sudo rm /mnt/mmcblk0p2/tce/jivelite.sh` and reboot.

### 6. Wi-Fi

No custom Wi-Fi watchdog has been added. pCP's own Wi-Fi handling reconnects automatically if the network drops. For the most reliable Wi-Fi and Bluetooth together:

- use **5 GHz Wi-Fi** or **Ethernet** where possible (the 3B+ shares one radio between 2.4 GHz Wi-Fi and Bluetooth)
- reserve a fixed IP for the Pi on the router

The music itself plays without the network. Lyrion, the library and the player are all on the Pi. The network is only needed for phone or computer control, internet radio, and management.

---

## Reference: every file changed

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
