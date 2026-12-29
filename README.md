**If your A13 device is on iOS 27.0-27.2.1, i recommend using terminus-based tools. (e.g. https://github.com/Ping-2o/lara-f2)**

# pwnrd

`pwnrd` is a command line tool that boots an SSH ramdisk on an iPhone 11
(`iPhone12,1` / `n104ap` / A13), unlocks and mounts the live Data volume, and
installs a `FeatureFlags/Global.plist` that disables Liquid Glass ("Solarium")
to bring back the iOS 18 style UI.

It is a wrapper around the [ICH_A12_plus_Ramdisk](../ICH_A12_plus_Ramdisk)
toolchain (`build.sh` / `boot.sh` / `tools/darwin/*`). It also has an
interactive menu (`pwnrd menu`) to apply/revert the FeatureFlags, edit
MobileGestalt values, and open an SSH shell on the booted ramdisk.

**One command.** Put the phone in pwned DFU, run `./pwnrd`, and it does the
rest: detect the installed iOS, build/download the matching ramdisk, stage the
matching SEP, boot it, mount Data, install the flags, and reboot to iOS.
Nothing else is manual except the typed `I UNDERSTAND` warning.

> **Name:** `pwnrd` = "pwned". Version `0.1.2`.
> This is software you run on a phone you can afford to lose.

---

## ⚠️ READ THIS FIRST — THIS IS DANGEROUS

```
+----------------------------------------------------------------------------+
|  pwnrd 0.1.2                                                               |
+----------------------------------------------------------------------------+
|                                                                            |
|  THIS TOOL MODIFIES THE LIVE DATA VOLUME OF AN IPHONE.                     |
|                                                                            |
|  * The phone may bootloop, hang, or become unusable.                       |
|  * UI breakage is EXPECTED: blank Control Center, solid dock, broken       |
|    sliders, Maps crashes, mixed iOS 18/26/27 elements, etc.                |
|  * YOU CAN BRICK THE PHONE and lose all of its data.                       |
|  * The 26.6.2 ramdisk + 27.x Data volume workaround is unstable; the       |
|    phone can reset while /mnt2 is mounted. Finish in one run.              |
|                                                                            |
|  REQUIREMENTS                                                              |
|    - macOS or Debian-based Linux (pwnrd itself)                            |
|    - RP2350 board with usbliter8 installed (pwned DFU)                     |
|    - USB-A -> Lightning cable (recommended)                                |
|    - A device you own and can restore/erase                                |
|                                                                            |
|  THE ONLY MANUAL STEP                                                      |
|    Put the phone in pwned DFU and run this tool. pwnrd waits for the       |
|    device, then builds/boots the ramdisk, edits the files and reboots      |
|    back into iOS by itself.                                                |
|                                                                            |
|  If any of that is not OK, press Ctrl-C now.                               |
+----------------------------------------------------------------------------+
```

* **macOS is the fully supported host.** `build.sh` needs macOS
  (`hdiutil`/`diskutil`), and the vendored tools are Mach-O binaries.
* On **Debian-based Linux** `pwnrd` itself runs (menu, SysCfg editor, version
  detection, SSH work) if you install the system tools instead
  (`libimobiledevice-utils`, `libusbmuxd-tools`, `libirecovery-utils`,
  `sshpass`, `usbmuxd`), and you supply an already-built bootchain.
* **RP2350 + [usbliter8](https://github.com/prdgmshift/usbliter8) is required.**
  The phone must be in **pwned DFU** (`MODE: DFU`, `PWND: usbliter8`) for
  building and booting. A normal DFU device is not enough.
* This tool does **not** jailbreak, unlock iCloud, or bypass activation.
  It only writes a preference file to a volume you already unlocked.
* Keep a backup. Expect to restore with Finder/Apple Devices if it goes wrong.

---

## Why it works (and why it is weird)

* The installed iOS version is **detected automatically** (USB, cache, or the
  mounted System volume), but the only ramdisk that boots on this A13 is the
  **iOS 26.6.2 (23G90)** ramdisk (or **26.0** on phones older than 26.6.2).
* Booting a 26.x ramdisk with the 26.x `RestoreSEP` **cannot unlock a newer
  Data volume**: `mount_apfs` on the Data volume resets the phone.
* The fix: stage the **`RestoreSEP` of the installed iOS version** into the
  ramdisk bootchain, so `boot.sh` loads it with `irecv -c rsepfirmware` and
  the SEP matches the phone, not the ramdisk.
* The APFS layout on iOS 27 is `disk1s1 System`, `disk1s2 User`,
  `disk1s3 xART`, `disk1s6 Preboot`, `disk1s8 Data`. **Data is `disk1s8`,
  not `disk1s2`.** The tool discovers roles with `apfs.util -p` instead of
  hardcoding partition numbers.
* The mounted Data volume's root is the `/private/var` domain, so
  `/mnt2/preferences/FeatureFlags/Global.plist` is the live
  `/var/preferences/FeatureFlags/Global.plist`.
* `/mnt7` (xART) cannot be unmounted because the SEP gigalocker holds it
  open. That is expected; System and Preboot are unmounted again.

---

## Requirements

| Requirement | Notes |
|---|---|
| macOS or Linux | macOS (Apple Silicon/Intel) is fully supported. Debian-based Linux runs `pwnrd` itself with the system tools below. Python 3.9+. |
| RP2350 board | With [usbliter8](https://github.com/prdgmshift/usbliter8) installed. |
| iPhone 11 or iPad 9th gen | `iPhone12,1` / `n104ap` is the reference target. iPad 9th gen (`iPad12,1` / `j181ap`, `iPad12,2` / `j182ap`) is **experimental**: same A13, but a different board, bootchain and IM4M. |
| USB-A → Lightning cable | USB-C adapters are flaky with pwned DFU. |
| ICH checkout | `~/ICH_A12_plus_Ramdisk` (or pass `--repo`). |
| Python deps | Installed once by `./setup.sh` in the ICH checkout (macOS). |
| libimobiledevice (optional) | `ideviceinfo` lets pwnrd detect the iOS version while the phone is booted in iOS; `ideviceenterrecovery` powers `pwnrd recovery`. Without them, pwnrd uses the remembered version or `--ios-version`. |

The tool looks for the checkout at `~/ICH_A12_plus_Ramdisk`,
`~/Projects/ICH_A12_plus_Ramdisk`, `$PWNRD_REPO`, `$ICH_REPO`, or `--repo`.

### Supported devices

| Device | Status |
|---|---|
| iPhone 11 (`iPhone12,1` / `n104ap`) | reference target |
| iPad 9th gen (`iPad12,1` / `j181ap`, `iPad12,2` / `j182ap`) | **experimental** |

Experimental means: pwnrd detects the device, uses its board for bootchain
lookups, keeps a per-device iOS version cache, and uses per-device SEP asset
names. But the ramdisk bootchain, IM4M ticket and SEP are per-device, and the
bundled IM4M is personalized (board/ECID), so booting the iPad is not
guaranteed. Build a bootchain for it with `./build.sh` on a Mac first.

---

## Install

macOS:

```sh
cd ~/Projects/pwnrd-prealpha
chmod +x pwnrd

# optional: run it from anywhere
ln -sf "$PWD/pwnrd" /usr/local/bin/pwnrd
```

Debian-based Linux:

```sh
sudo apt install libimobiledevice-utils libusbmuxd-tools libirecovery-utils \
                 sshpass usbmuxd
cd ~/Projects/pwnrd-prealpha
chmod +x pwnrd
sudo ln -sf "$PWD/pwnrd" /usr/local/bin/pwnrd
```

Package names vary slightly by Debian/Ubuntu release. `pwnrd` prefers the
tools in the ICH checkout and falls back to `PATH`, so on Linux the system
`irecovery`, `iproxy` and `sshpass` are used. Building the ramdisk still needs
macOS (`build.sh` uses `hdiutil`/`diskutil`); copy a built `bootchain/<name>`
from a Mac to use `boot`/`mount` on Linux.

No third-party Python packages are used.

---

## Quick start

The **only** manual step is pwned DFU. Bare `./pwnrd` opens the interactive
menu; to run the whole flow in one command:

```sh
./pwnrd run
```

The one-command flow prints the warning, asks you to type `I UNDERSTAND`
once, works out which iOS the phone runs (see below), then **waits for pwned
DFU** (polling `irecovery`). After that it does everything by itself:

1. picks the ramdisk: **26.6.2** if the phone is on 26.6.2+, otherwise **26.0**
   (built on demand),
2. stages the **SEP of the phone's actual iOS version** into that ramdisk
   chain (fetching only the RestoreSEP from the IPSW if needed),
3. boots the ramdisk,
4. waits for SSH, mounts System/Preboot/xART, initializes the gigalocker,
   loads the SEP, mounts `/mnt2`, and verifies it is writable,
5. creates `/mnt2/preferences/FeatureFlags/` and writes `Global.plist`
   (keeping the original as `Global.plist.bak`),
6. copies `Global.plist` to `~/Desktop/Global.plist`,
7. reboots back to iOS and waits for the ramdisk to disappear.

### Version detection

The tool targets the iOS version actually installed on the iPhone:

| Installed iOS | Ramdisk | SEP |
|---|---|---|
| 26.6.2 or newer | iOS 26.6.2 (23G90) | installed version |
| older than 26.6.2 | iOS 26.0 (built on demand) | installed version |

Detection order: `--ios-version` flag → `ideviceinfo` over USB (phone booted in
iOS) → `.device_ios.json` from a previous run → prompt (interactive) or the
newest SEP asset. Once the ramdisk is mounted, the version read from the
System volume is authoritative and is remembered. SEP assets live in
`assets/sep-firmware-<version>.img4`; a missing one is fetched from the IPSW
(BuildManifest + RestoreSEP only, not the whole IPSW) and wrapped with the
device IM4M.

So the full procedure is:

1. Connect the RP2350 + iPhone 11.
2. Enter DFU (Volume Up tap → Volume Down tap → hold Side until the screen
   goes black → keep holding Side and hold Volume Down 5 s → release Side,
   keep holding Volume Down ~10 s; full text: `./pwnrd dfu`), then run your
   usbliter8 pwn until `PWND: usbliter8`.
3. Run `./pwnrd run` and type `I UNDERSTAND` (or run `./pwnrd` and pick
   option 1).

If you enter pwned DFU **before** running the tool, it starts immediately. If
you run the tool first, it waits for you. `--wait-timeout SECONDS` changes the
wait (default 600).

Optional helpers:

```sh
./pwnrd doctor     # check platform, repo, tools, bootchain, SEP, plist, device
./pwnrd manual     # document what the one command does, step by step
./pwnrd menu       # interactive menu (see below)
```

## Interactive menu

`./pwnrd` (no argument) or `./pwnrd menu` (aliases `interactive`, `ui`) opens a
numbered menu in the spirit of Legacy iOS Kit, tailored to this tool. Every
device action mounts the partitions by itself, so there are no manual mount
steps:

```
  1) Deploy everything (boot ramdisk, apply flags, reboot)
  2) FeatureFlags (apply / revert / show)
  3) Dangerous / Experimental / Advanced
  4) Boot the ramdisk (needs pwned DFU)
  5) Reboot to iOS
  6) DFU / Recovery help
  0) Exit
```

- **FeatureFlags** applies the bundled (or a custom) `Global.plist`, reverts to
  the previous one (`Global.plist.bak`), or shows what is installed.
- **Dangerous / Experimental / Advanced** groups the risky tools and the
  reference pages:
  - **MobileGestalt editing** (see below),
  - **Advanced ramdisk** (mount / unmount, APFS roles, SSH shell as
    `root@localhost -p 2222`, password `alpine`),
  - **Boot Purple Mode**: boots a diagnostics bootchain you stage yourself at
    `bootchain/n104ap-purple-<build>-ramdisk/` (pwnrd does not ship one; a
    DCSD/diagnostic-cable setup cannot be replaced in software),
  - **Edit SysCFG**: asks you to type `I AGREE`, then opens a SysCfg dump editor,
  - **Manual instructions** (`pwnrd manual`),
  - **Doctor** (`pwnrd doctor`).

### MobileGestalt

Edits `CacheExtra` in
`/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache/Library/Caches/com.apple.MobileGestalt.plist`
(under `/mnt2`): Dynamic Island, Apple Intelligence, device-model spoofing,
arbitrary keys, and dumping/applying the whole plist to/from the Mac. The
first write keeps a `.pwnrd.bak`; the menu can restore it.

> ⚠️ **Heavily experimental.** Direct edits of the cache often don't stick
> on iOS 26.2+ (including 27.x). Working editors on those versions rely on
> runtime sandbox escapes (`bad_query` / `worse_query`) while iOS is
> booted; pwnrd edits the file offline from the ramdisk and does not
> implement those bypasses. Editing can also break boot or the UI. Keep
> the backup and be ready to restore it.

### SysCFG editor

`Edit SysCFG` (or `pwnrd syscfg [FILE]`, default `~/Desktop/syscfg.bin`)
requires typing `I AGREE`, because a wrong byte in SysCfg can make the phone
unbootable and a normal restore may not recover it. It edits a SysCfg **dump
on the Mac**, keeping a timestamped backup:

```
show [OFFSET [LENGTH]]   hex + ASCII
fields                   printable ASCII strings with offsets
get OFFSET LENGTH        bytes at an offset
set OFFSET HEXBYTES      overwrite bytes
str OFFSET TEXT          overwrite with ASCII
find TEXT  |  diff  |  save  |  quit
```

Writing the dump back to the phone needs Purple Mode and your purple SysCfg
tool; pwnrd does not implement the device-side SysCfg protocol.

Commands:

| Command | What it does |
|---|---|
| `pwnrd` | Open the interactive menu (same as `pwnrd menu`). |
| `pwnrd run` (or `go` / `deploy` / `all`) | **ONE COMMAND**: detect the iOS → wait for pwned DFU → prepare ramdisk + SEP → boot → mount → install → reboot. |
| `pwnrd menu` (or `interactive` / `ui`) | Interactive menu: FeatureFlags, MobileGestalt, advanced SSH shell. |
| `pwnrd doctor` | Diagnose host tools, repo, bootchains, SEP assets, plist, device. |
| `pwnrd prepare [--rebuild]` | Detect the installed iOS, build the matching ramdisk + SEP. |
| `pwnrd boot` | Detect the installed iOS, prepare if needed, then boot the ramdisk. |
| `pwnrd mount` | Wait for SSH, unlock the SEP, mount `/mnt2`. |
| `pwnrd roles` | List the APFS volumes/roles visible from the ramdisk (no mounting). |
| `pwnrd unmount` | Unmount `/mnt2` (xART and the loaded SEP stay). |
| `pwnrd dfu` | DFU instructions; in a terminal it runs a guided helper (5 s ready → 5 s hold Volume Down + Side → 10 s hold Volume Down) and starts polling for the device with 5 s left. `--no-timer` prints text only. |
| `pwnrd recovery` | Put the iPhone into Recovery mode automatically (it must be running iOS). |
| `pwnrd purple` | Boot a staged Purple Mode bootchain (`bootchain/n104ap-purple-*`). |
| `pwnrd syscfg [FILE]` | Edit a SysCfg dump after typing `I AGREE` (default `~/Desktop/syscfg.bin`). |
| `pwnrd install-flags [--global-plist P]` | Write FeatureFlags (auto-mounts if needed). |
| `pwnrd reboot` | Reboot the phone out of the ramdisk. |
| `pwnrd manual` | Print the full step-by-step manual. |

Useful flags: `--repo PATH`, `--port 2222`, `--force` (non-iPhone-11),
`--ios-version X.Y.Z` / `--ios-build BUILD` (skip detection),
`--no-banner`, `--wait-timeout`, `--boot-timeout`, `--ssh-timeout`,
`--yes` (skip the typed confirmation, for automation), `--no-reboot`.

---

## Global.plist

The bundled `Global.plist` disables the Liquid Glass / "Solarium" flags
(`Enabled = false` for `SwiftUI → Solarium`, `SpringBoard →
SolariumElasticHUD`, `IconServices → EnhancedGlass` /
`SolariumCornerRadius`, `DocumentCamera → CaptureLiquidGlass`, `Photos →
SolariumGridMagicPocket`, `Sharing → ShareSheetSolarium`,
`AppleMediaServices → Solarium`, `Mail → SolariumSearch`, …) and enables a
few legacy UI flags. This is the "bring back the iOS 18 UI" set.

A copy is placed at `~/Desktop/Global.plist` after install.

---

## Under the hood (step by step)

The same text is available with `pwnrd manual`. **Step 1 is the only manual
step**; `pwnrd` performs Steps 2–7 automatically. They are documented here for
debugging or if you want to do it by hand. All steps assume the ICH checkout
is at `~/ICH_A12_plus_Ramdisk`.

### Step 1 — Enter pwned DFU (the only manual step)

1. Connect the RP2350 board and the iPhone.
2. Enter DFU on the iPhone 11: tap Volume Up, tap Volume Down, hold Side
   until the screen goes black, keep holding Side and press Volume Down for
   5 s, release Side and keep holding Volume Down ~10 s. (`./pwnrd dfu`
   prints the same instructions and, in a terminal, runs a guided helper:
   5s ready → 5s hold Volume Down + Side → 10s hold Volume Down, polling for
   the device during the last 5 seconds.)
3. Run your usbliter8 pwn flow.
4. Run `./pwnrd` (it waits for the device and does the rest).

If you need Recovery mode instead: with the phone booted in iOS and
connected, `./pwnrd recovery` enters it automatically. From Recovery, use
the button combo above to reach DFU.

Optional sanity check (the tool does this for you):

```sh
cd ~/ICH_A12_plus_Ramdisk
./tools/darwin/irecovery -q
```

You must see:

```
MODE: DFU
PWND: usbliter8
PRODUCT: iPhone12,1
MODEL: n104ap
CPID: 0x8030
```

### Step 2 — Pick the ramdisk + SEP for the installed iOS

Done automatically by `./pwnrd` (or run it alone):

```sh
pwnrd prepare
```

It detects the installed iOS and chooses:

- **26.6.2 ramdisk** if the phone is on 26.6.2 or newer, otherwise a
  **26.0 ramdisk** (built on demand),
- the **`RestoreSEP` of the installed iOS version**.

Manual (example: phone on 27.2.1):

```sh
cd ~/ICH_A12_plus_Ramdisk
./build.sh --build 23G90 --with-fw --kpf-set ios18       # 26.6.2 ramdisk
./build.sh --version 27.2.1 --with-fw --kpf-set ios27    # SEP source
```

Then back up the ramdisk chain's SEP and copy the matching one in:

```sh
cp bootchain/n104ap-26.6.2-23G90-ramdisk/sep-firmware.img4 \
   bootchain/n104ap-26.6.2-23G90-ramdisk/sep-firmware.img4.original
cp bootchain/n104ap-27.2.1-*/sep-firmware.img4 \
   bootchain/n104ap-26.6.2-23G90-ramdisk/sep-firmware.img4
```

For a phone below 26.6.2, use the 26.0 chain as the ramdisk
(`./build.sh --version 26.0 --with-fw --kpf-set ios18`) and swap the SEP into
that chain instead. `pwnrd prepare` does all of this by itself.

### Step 3 — Boot the ramdisk

Done automatically by `./pwnrd` (or run it alone):

```sh
pwnrd boot
```

Manual:

```sh
cd ~/ICH_A12_plus_Ramdisk
BOOTCHAIN_NAME=n104ap-26.6.2-23G90-ramdisk ./boot.sh
```

Wait for the ICH logo and verbose text. `boot.sh` loads the patched iBEC,
firmwares, device tree, trustcache, ramdisk, kernel, and sends `bootx`.
If it stalls, unplug/replug the Lightning cable once.

### Step 4 — SSH in

```sh
cd ~/ICH_A12_plus_Ramdisk
./tools/darwin/iproxy 2222 22 &
./tools/darwin/sshpass -p alpine /usr/bin/ssh \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -p 2222 root@localhost
```

Password: `alpine`. If `iproxy` says "waiting for connection", leave it
running — the ramdisk is still coming up.

### Step 5 — Mount only what is needed, then Data

In the SSH session:

```sh
mkdir -p /mnt1 /mnt2 /mnt6 /mnt7

# System, Preboot, xART
/sbin/mount_apfs /dev/disk1s1 /mnt1
/sbin/mount_apfs /dev/disk1s6 /mnt6
/sbin/mount_apfs /dev/disk1s3 /mnt7

# SEP gigalocker + runtime SEP firmware (installed version lives in Preboot)
/usr/libexec/seputil --gigalocker-init
SEP="/mnt6/$(cat /mnt6/active)/usr/standalone/firmware/sep-firmware.img4"
/usr/sbin/nvram oblit-inprogress=1 rev=2
/usr/libexec/seputil --load "$SEP"
/usr/sbin/nvram -d oblit-inprogress
/usr/sbin/nvram -d oblit-inprogres

# Data volume: disk1s8 on this layout (disk1s2 is role "User")
/sbin/mount_apfs /dev/disk1s8 /mnt2
/sbin/mount | grep /mnt2
ls /mnt2

# remove temporary mounts; xART stays busy (SEP gigalocker)
/sbin/umount /mnt1
/sbin/umount /mnt6
```

If the partition numbers differ, scan roles with:

```sh
for d in /dev/disk1s1 /dev/disk1s2 /dev/disk1s3 /dev/disk1s4 \
         /dev/disk1s5 /dev/disk1s6 /dev/disk1s7 /dev/disk1s8; do
  printf "%s: " "$d"
  /System/Library/Filesystems/apfs.fs/apfs.util -p "$d"
done
```

Use the device whose role is exactly `Data`. Do **not** guess partitions.

### Step 6 — Create FeatureFlags and write Global.plist

Done automatically by `./pwnrd` (or run it alone):

```sh
pwnrd install-flags
```

Manual (from the Mac):

```sh
sshpass -p alpine /usr/bin/ssh \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -p 2222 root@localhost \
  'mkdir -p /mnt2/preferences/FeatureFlags'

sshpass -p alpine /usr/bin/ssh \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -p 2222 root@localhost \
  'cat > /mnt2/preferences/FeatureFlags/Global.plist' \
  < ~/Projects/pwnrd-prealpha/Global.plist

sshpass -p alpine /usr/bin/ssh \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -p 2222 root@localhost \
  'chmod 755 /mnt2/preferences /mnt2/preferences/FeatureFlags; \
   chmod 644 /mnt2/preferences/FeatureFlags/Global.plist; \
   ls -l /mnt2/preferences/FeatureFlags'
```

Also keep a copy on the Mac:

```sh
cp ~/Projects/pwnrd-prealpha/Global.plist ~/Desktop/Global.plist
```

The automated path backs up an existing file to `Global.plist.bak` first.

### Step 7 — Reboot

```sh
sync; /sbin/reboot
```

Or hold Power + Volume Up. After the phone boots normal iOS, the flags apply.
Expect odd/broken UI; that is part of the experiment.

### Step 8 — Revert

Easiest: `pwnrd menu` → FeatureFlags → revert to the previous Global.plist
(it mounts `/mnt2` for you and offers to reboot).

Or by hand: re-enter the ramdisk and mount `/mnt2` again (Steps 1–5), then:

```sh
cp /mnt2/preferences/FeatureFlags/Global.plist.bak \
   /mnt2/preferences/FeatureFlags/Global.plist
sync; /sbin/reboot
```

If there is no `.bak`, delete the file and reboot:

```sh
rm /mnt2/preferences/FeatureFlags/Global.plist
sync; /sbin/reboot
```

---

## Stability (why it can still reset)

The 26.6.2 ramdisk runs an old kernel against a 27.x Data volume and SEP, so a
full fix is out of reach for pwnrd. What it does to reduce the risk:

- loads the SEP only once per ramdisk session (marker `/tmp/.pwnrd_sep_ready`)
  and skips `gigalocker-init` / SEP load again when that is already done;
- unmounts `/mnt2` after each menu action (xART and the loaded SEP stay), so
  long menu pauses no longer leave Data mounted;
- reads long files resumably, keeping partial data across a reset;
- writes plists atomically (temp + rename), so a reset cannot truncate them;
- uses short SSH keepalives and reports where the phone ended up after a drop.

What it cannot fix: a kernel panic in the old APFS/SEP stack. If the phone
resets, only the current operation is lost: re-enter pwned DFU and retry; reads
resume where they stopped. `pwnrd unmount` releases `/mnt2` by hand.

---

## Troubleshooting

| Symptom | Meaning / fix |
|---|---|
| Phone disappears from USB right after `mount_apfs` | Known instability of a 26.x ramdisk against a 27.x Data volume. The phone reset; re-enter pwned DFU, boot, and do mount + install in one pass. |
| `SSH connection reset` | Ramdisk reset. Re-enter pwned DFU and retry. |
| Menu action waits for SSH forever | The ramdisk isn't booted. pwnrd now stops early if the phone is in DFU or running iOS; boot the ramdisk first (`pwnrd run` or menu → 5). |
| `build.sh` says "device must be pwned with usbliter8" | Re-run the usbliter8 pwn flow; `MODE` must be `DFU` and `PWND` must be `usbliter8`. |
| `mount_apfs` fails on Data | Run the `apfs.util -p` role scan and use the device whose role is exactly `Data`. |
| `umount /mnt7` says "Resource busy" | Expected. The SEP gigalocker pins xART. |
| `seputil: Gigalocker initialization failed` | Stale/partial ramdisk session (often when a previous run left xART mounted). pwnrd retries once; if it still fails, reboot the phone (boot iOS once if possible), re-enter pwned DFU and retry. Nothing on Data is changed. |
| Phone stuck in the ramdisk | Hold Power + Volume Up to force restart, then restore with Finder if needed. |
| UI is broken | Expected. Restore `Global.plist.bak` or delete `Global.plist` and reboot. |
| MobileGestalt edit has no effect | Expected on iOS 26.2+/27.x for offline edits: working editors there use runtime sandbox escapes (`bad_query` / `worse_query`), which pwnrd does not implement. Restore `.pwnrd.bak` if something breaks. |
| Wrong iOS version detected | Pass `--ios-version X.Y.Z`, or delete `.device_ios.json`. The version read from the mounted System volume is authoritative and overwrites the cache. |
| `ideviceinfo` not found | Optional. Install libimobiledevice, or pass `--ios-version` / keep the phone connected in iOS once. |
| SEP download fails | Needs network + the repo's `pzb`/`img4` and `resources/IM4M_0x8030`. Alternatively build that iOS chain with `./build.sh --version X.Y.Z` and copy its `sep-firmware.img4` to `assets/sep-firmware-X.Y.Z.img4`. |
| iOS 26.0 ramdisk build is slow | Normal: it downloads a full IPSW's components. It requires pwned DFU, like any `build.sh` run. |

**Never run `seputil --securitymode`** as part of this flow; on the test device
it reset the phone immediately without helping the mount.

---

## Project layout

```
pwnrd-prealpha/
├── pwnrd                       # the CLI (Python 3, stdlib only)
├── Global.plist                # FeatureFlags payload (bundled)
├── assets/
│   ├── README.txt
│   ├── sep-firmware-27.0.1.img4  # SEP cache, one file per installed iOS
│   └── sep-firmware-27.2.1.img4
├── .device_ios.json            # last detected installed iOS (generated)
└── README.md
```

The tool never modifies your ICH checkout permanently except for:
the chosen ramdisk chain's `sep-firmware.img4` (the installed version's SEP,
original backed up as `sep-firmware.img4.original`), its `sep-version.txt`
marker, and `.last_bootchain`.
