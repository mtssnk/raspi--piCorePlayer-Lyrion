# Maintenance guide

Looking after the player once it's built: moving it to a new network, changing the Bluetooth device, debugging, adding music, remote access, backups and troubleshooting.

Part of the [Touchscreen Music Player](../README.md) documentation. Replace placeholders such as `<pi-ip>`, `<bt-mac>` and `<mount>` with your own values (see [Placeholders](../README.md#placeholders)). Changes made on the Pi must be saved with `pcp bu` (see [Saving changes](../README.md#saving-changes-pcp-bu)). Addresses and everyday commands are in the [Quick reference](../README.md#quick-reference). How it was built is in the [Installation guide](INSTALL.md).

## Contents

1. [Moving to a different Wi-Fi network](#moving-to-a-different-wi-fi-network)
2. [Setting up or changing the Bluetooth device](#setting-up-or-changing-the-bluetooth-device)
3. [Finding MAC addresses](#finding-mac-addresses)
4. [Debugging Bluetooth connection problems](#debugging-bluetooth-connection-problems)
5. [Adding music and rescanning the library](#adding-music-and-rescanning-the-library)
6. [Remote access](#remote-access)
7. [Backups and restore](#backups-and-restore)
8. [Troubleshooting](#troubleshooting)

---

## Moving to a different Wi-Fi network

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

### Finding the Pi on a network

- Check the router's list of connected devices for **pCP** (or a MAC address starting `B8:27:EB`, which is common on Pi 3 models).
- From a computer on the same network, try `ping pCP.local` or `ssh tc@pCP.local`.
- The address appears on the touchscreen's text console during boot.

---

## Setting up or changing the Bluetooth device

The player follows **one** Bluetooth device: whichever MAC address is in its output setting.

### Step 1: pair the device (new devices only)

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

### Step 2: point the player at it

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

### Step 3: tidy up

- On pCP's **Bluetooth** page, **untick Auto Connect** for any other paired devices, or **Forget** them. Unused devices with Auto Connect on cause constant connection attempts, which can make audio stutter on the 3B+.
- On every phone, tablet and laptop that has used the device, choose **Forget This Device**. Most audio devices reconnect to the last thing they used, and the Pi can't take a device from something that's holding it.

### Step 4: check

```sh
ps | grep [s]queezelite                          # one piCorePlayer line with DEV=<bt-mac>
bluetoothctl info <bt-mac> | grep "Connected: "  # Connected: yes
```

Then play something on **piCorePlayer** and tap the music note to check Now Playing.

> **Earbuds:** true-wireless earbuds often connect through one bud only, and switch off in their case. Take both out of the case before connecting.

---

## Finding MAC addresses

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

## Debugging Bluetooth connection problems

Work through these in order. Each step depends on the one before.

### 1. Is the Bluetooth service running?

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

### 2. Is the controller on?

```sh
bluetoothctl show | grep Powered
```

If it says `Powered: no`, run `bluetoothctl power on`. If that fails with `org.bluez.Error.Blocked`, Bluetooth is blocked at the system level:

```sh
rfkill list
sudo rfkill unblock bluetooth
bluetoothctl power on
```

### 3. Is the chip itself healthy?

```sh
ls /sys/class/bluetooth                                   # should list hci0
dmesg | grep -i -E "bluetooth|hci" | tail -20             # look for timeouts or "hardware error"
```

If `hci0` is missing, or the log shows hardware errors, do a **cold power cycle** (shut down, unplug for 10 seconds). Repeated chip errors usually point to radio congestion or power problems; see step 7.

### 4. Is the device paired and trusted?

```sh
bluetoothctl info <bt-mac>
```

| Result                           | Meaning and fix                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------- |
| `Device <bt-mac> not available`  | The Pi doesn't know this device. Pair it ([Step 1](#step-1-pair-the-device-new-devices-only)). |
| `Paired: no`                     | Pair it again.                                                                                 |
| `Trusted: no`                    | Run `bluetoothctl trust <bt-mac>`.                                                             |
| No `Audio Sink` in the UUID list | It isn't an audio output device, or it's paired in the wrong mode. Remove it and pair again.   |

### 5. Can the Pi connect to it?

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

### 6. Is the player using it?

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

### 7. Audio connects but stutters or drops

- **Other paired devices with Auto Connect on** cause connection attempts that interrupt audio. Untick Auto Connect for them on pCP's Bluetooth page.
- **2.4 GHz Wi-Fi** shares the radio with Bluetooth. Use 5 GHz Wi-Fi or Ethernet.
- **Distance and obstacles.** Move the device closer to the Pi.
- **Power:** `dmesg | grep -i voltage`. Any under-voltage messages mean the power supply isn't good enough.
- **Last resort:** a USB Bluetooth adapter takes Bluetooth off the shared chip entirely.

### Watching it live

```sh
bluetoothctl            # then just watch: [CHG] lines show connects and disconnects as they happen
```

Press **Ctrl+D** to exit. Useful logs:

- `dmesg | grep -i -E "bluetooth|hci"`: kernel and chip messages
- `/var/log/pcp_bt.log`: pCP's Bluetooth daemon (only relevant if the real daemon is restored)

---

## Adding music and rescanning the library

1. Copy music to the USB drive, either over the network (Finder → **Cmd+K** → `smb://<pi-ip>`; share settings are on pCP's **Drives** tab), or by plugging the drive into a computer. If you take the drive out, shut the Pi down first, and remember pCP only mounts drives at boot.
2. Rescan in Lyrion. Open Lyrion's settings page in one of these ways:
   - from pCP: open `http://<pi-ip>`, go to the **Lyrion** tab, and click **Configure LMS**. (**LMS Web Page** opens Lyrion's main interface instead.)
   - directly: `http://<pi-ip>:9000/Default/settings/index.html`
   - in Material Skin: **⋮ → Server settings**

   Under **Rescan Media Library**, choose:
   - **Look for new and changed media files**: quick, for added music
   - **Clear library and rescan everything**: full rebuild, after swapping drives or if the library looks wrong
3. Click **Rescan**. Progress shows at the bottom of the page. **Don't power off during a scan**, because Lyrion is writing its database to the SD card.

---

## Remote access

| Method                         | How                                                                                                                                                               |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SSH**                        | `ssh tc@<pi-ip>`. Change the default password (`passwd`, then `pcp bu`) or use an SSH key, especially on networks you don't control.                              |
| **pCP web interface**          | `http://<pi-ip>`: Wi-Fi, Squeezelite, Bluetooth, drives, Jivelite, reboot/shutdown                                                                                |
| **Lyrion web / Material Skin** | `http://<pi-ip>:9000` and `http://<pi-ip>:9000/material`. Material Skin can be added to a phone's home screen like an app.                                        |
| **Phone apps**                 | Remote control: Material Skin in a browser, iPeng (iOS), Squeeze Client (Android). To play on the phone itself: LyrPlay or iPeng (iOS), Squeeze Client (Android). |
| **Samba**                      | `smb://<pi-ip>` (Finder → Cmd+K on a Mac; `\\<pi-ip>` in Windows Explorer)                                                                                        |
| **Away from home**             | Don't expose ports to the internet. Use a VPN into the home network (WireGuard or Tailscale; many routers have them built in).                                    |

---

## Backups and restore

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

## Troubleshooting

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
| **Screen dark, can't wake it**                                    | A **Blank Screen** screensaver is set. Set both screensavers off (see [Jivelite settings](INSTALL.md#7-jivelite-settings)), `pcp bu`, reboot.                                                                                                                            |
| **Now Playing button does nothing**                               | The wrong player is selected. Use **Choose Player → piCorePlayer**. Bluetooth players created by pCP's daemon can't show Now Playing (see [why](INSTALL.md#2-the-main-player-sends-audio-straight-to-the-bluetooth-device)).                                             |
| **"Problem connecting"** on the touchscreen                       | Jivelite's selected player doesn't exist. Choose **piCorePlayer**.                                                                                                                                                                                             |
| Squeezelite **"already running"** but not in `ps`                 | Stale pid file. Use `sudo /usr/local/etc/init.d/squeezelite restart`.                                                                                                                                                                                          |
| **"Can't open file for …"**                                       | The music drive isn't mounted. Check `mount                                                                                                                                                                                                                    | grep /mnt/`, the **Drives** tab, and reboot. |
| Music **stutters**                                                | See [Debugging Bluetooth](#debugging-bluetooth-connection-problems), step 7.                                                                                                                                                                                   |
| Garbled **accented names**                                        | FAT drive without UTF-8 support. Install pCP's extra file systems, reboot, rescan.                                                                                                                                                                             |
| Changes **lost after reboot**                                     | Forgot `pcp bu`.                                                                                                                                                                                                                                               |

Useful logs: `/var/log/pcp_jivelite.log` (touchscreen and Jivelite), `dmesg | grep -i -E "bluetooth|hci|goodix|voltage"` (kernel).
