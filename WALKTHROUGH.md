# TB-J616F: Full beginner walkthrough — stock Android → LineageOS GSI

Written for someone computer-literate but new to flashing. Windows-first, with
Linux fallbacks noted. Read the whole thing once before touching the tablet.

---

## Part 0 — Concepts in 60 seconds

- **Bootloader**: the tiny program that starts before Android. Locked = it only
  boots Lenovo-signed software. Unlocking it is what lets you install anything
  else. Unlocking **factory-wipes the tablet** (by design, so a thief can't
  bypass your lock screen this way).
- **fastboot**: a mode of the bootloader + a PC command-line tool that talks to
  it over USB. This is how you unlock and flash.
- **fastbootd**: a second, newer flavor of fastboot that runs from recovery.
  Needed because modern devices put `system` inside a container partition
  ("super") that only fastbootd can write into. You'll use both.
- **GSI**: a Generic System Image — one Android build that boots on any Treble
  device. You're replacing only the `system` partition; Lenovo's low-level
  hardware support (vendor, firmware) stays and the GSI runs on top of it.
- **vbmeta / verified boot**: cryptographic tamper-checking. It would reject a
  GSI, so you flash a version of it with verification flags disabled.
- **BROM / mtkclient**: the MediaTek chip's ROM-level rescue mode. Your parachute:
  nearly any soft-brick on this chip can be recovered from it.

## Part 1 — Gather everything first

On the **tablet**: charge to 80%+, and back up anything you care about
(photos, etc.) — **everything on it will be erased.**

On the **PC**, make a working folder (e.g. `C:\tablet`) and collect:

1. **platform-tools** (adb + fastboot): download the zip from
   https://developer.android.com/tools/releases/platform-tools and unzip into
   your folder. No installer — the tools are just `.exe` files you run from a
   terminal opened in that folder.
2. **Stock firmware for TB-J616F** — you need this for two reasons: the
   `vbmeta.img` file inside it, and as your recovery parachute.
   Easiest legit source: install **Lenovo Rescue and Smart Assistant (LMSA)**
   from Lenovo's site, choose Rescue → your model, and let it *download* the
   firmware (you don't have to run the rescue). It saves the full package to
   `C:\ProgramData\LMSA\Download\RomFiles`. Copy `vbmeta.img` out of it into
   your working folder. (Alternative: firmware mirror sites like
   lolinet/firmwarefile carry `TB-J616F` packages.)
3. **The GSI**: from https://sourceforge.net/projects/andyyan-gsi/files/
   take the newest `lineage-XX-...-arm64_bgN.img.xz` (or `.gz`).
   Decoding the name: `arm64` = CPU type, `b` = the partition layout modern
   devices use, `g` = includes Google apps/Play Store, `N` = no built-in root.
   If you want a Google-free tablet, take `bvN` (v = vanilla) instead.
   Extract it (7-Zip handles `.xz`/`.gz`) so you end up with a plain `.img`,
   and put it in your working folder.
4. **Drivers (Windows only)**: install LMSA (it bundles Lenovo/MediaTek USB
   drivers) — usually sufficient. Keep Google's generic driver in your back
   pocket: https://developer.android.com/studio/run/win-usb.

## Part 2 — Enable the unlock switches on the tablet

1. Settings → About tablet → tap **Build number** 7 times ("You are now a developer").
2. Settings → System → **Developer options**:
   - turn on **OEM unlocking** (this is the software permission to unlock)
   - turn on **USB debugging**
3. Plug the tablet into the PC with a data-capable USB cable.

## Part 3 — Verify the PC sees the tablet

Open a terminal in your working folder (in Explorer: type `cmd` in the address
bar, or Shift+right-click → "Open PowerShell window here").

```
adb devices
```

- Tablet pops up an "Allow USB debugging?" prompt → check "always allow", tap Allow.
- Rerun `adb devices` — you want one line with a serial number and `device`.
- If it says `unauthorized`: accept the prompt on the tablet.
- If nothing appears: different cable/port, and check drivers (Part 7).

## Part 4 — Unlock the bootloader (THE WIPE HAPPENS HERE)

```
adb reboot bootloader
```

The tablet reboots to fastboot mode. **Heads-up: on this model the fastboot
screen can be nearly blank / no readable text. That's normal** — trust the PC
side. Check the connection:

```
fastboot devices
```

(If this shows nothing on Windows, it's a driver issue — Part 7.)

Now unlock — each command makes the tablet ask for confirmation, which you give
by pressing **Volume Up**:

```
fastboot flashing unlock
fastboot flashing unlock_critical
```

Each one erases the device. When both succeed, reboot and let it start once:

```
fastboot reboot
```

First boot after a wipe takes several minutes. You can skip through the whole
setup wizard (don't bother signing in — this install is temporary). Then
re-enable Developer options + USB debugging (Part 2) since the wipe reset them.

From now on the tablet shows an "orange state / bootloader unlocked" warning at
every boot with a ~5 second pause. Harmless and normal.

## Part 5 — Flash the GSI

Reboot to the regular bootloader and kill verified boot first:

```
adb reboot bootloader
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

Then switch to **fastbootd** (userspace fastboot — required for the `system`
partition):

```
fastboot reboot fastboot
```

Wait for it to re-enumerate (`fastboot devices` should answer again; this screen
does have a visible menu). Then:

```
fastboot delete-logical-partition product
fastboot flash system lineage-22.x-XXXXXXXX-UNOFFICIAL-arm64_bgN.img
```

(Use your actual filename. `delete-logical-partition product` removes a stock
partition to make room, since GSIs are bigger than Lenovo's stripped `system`.
If the flash still says there's not enough space, also run
`fastboot delete-logical-partition system` and retry the flash.)

Wipe userdata so the new OS starts clean — skipping this is the #1 cause of
bootloops:

```
fastboot -w
fastboot reboot
```

First boot takes 2–5+ minutes on the boot animation. Then you should be looking
at LineageOS setup.

## Part 6 — After it boots

- Go through setup, connect Wi-Fi, check: **Wi-Fi, sound (all speakers),
  auto-rotate, camera, brightness, sleep/wake**.
- GSI quirks are adjusted in the built-in **Phh Treble Settings** app (misrouted
  audio, brightness curve, etc.).
- The OS updates by flashing a newer GSI the same way (Part 5, minus vbmeta):
  new builds land roughly monthly with current security patches. Your data
  survives updates — only skip `fastboot -w` when updating.

## Part 7 — Troubleshooting

**`fastboot devices` shows nothing (Windows):** Device Manager while the tablet
is in fastboot mode → find the device with a yellow ⚠ (often "Android") →
Update driver → Browse my computer → Let me pick → "Android Bootloader
Interface" (from the Google USB driver if needed). Or just do the fastboot
steps from a Linux live-USB, where no drivers are needed — the commands are
identical (`./fastboot` from the Linux platform-tools zip, run with `sudo` if
needed).

**`fastboot flashing unlock` → `FAILED (unknown status code)`:** known on this
model. Double-check OEM unlocking is ON, try USB 2.0 port + another cable, then
try from Linux. Last resort: mtkclient (`pip install mtkclient`, then
`mtk da seccfg unlock` with the tablet powered off and plugged in while holding
both volume buttons) — smoothest on Linux.

**Bootloop after flashing:** hold Power ~10s to force off, hold Power+Vol Up to
reach recovery, do Factory reset, reboot. If still looping: re-flash stock
`vbmeta` WITH the disable flags again, try a `bvN` build instead of `bgN`, or a
one-major-version-older GSI.

**"Bricked" (black screen, no fastboot):** it's virtually never dead on this
chip. Install SP Flash Tool (Windows) or mtkclient, load the stock firmware you
downloaded in Part 1, power off the tablet, hold both volume buttons while
plugging in USB → the PC catches BROM mode → flash stock → you're back to
factory and can retry.

## Known trade-offs (accept before Part 4)

- **Widevine DRM drops L1 → L3 permanently** once unlocked: Netflix/Prime play
  in SD only. Everything non-DRM (YouTube, Jellyfin, local files) is unaffected.
- Banking apps may object to an unlocked bootloader (no root helps; results vary).
- Warranty: long gone anyway on an EOL device.
