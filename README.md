# Reviving the Lenovo Tab P11 Plus (TB-J616F)

A practical guide to getting a security-EOL Lenovo TB-J616F (Tab P11 Plus, MediaTek
Helio G90T, last official update Android 12) back into useful service, researched
July 2026.

## TL;DR

There is **no official LineageOS (or other named custom ROM) build** for this
tablet, but it ships with Project Treble support, so the well-trodden path is:

1. Unlock the bootloader (`fastboot flashing unlock` — officially permitted by
   Lenovo, wipes the device).
2. Flash a **GSI (Generic System Image)** — Andy Yan's LineageOS GSI builds are
   the community favorite and are still actively updated with current security
   patches.
3. Disable Android Verified Boot by flashing a blank/patched `vbmeta`.

Expect a modern, secure, de-bloated Android. Expect to lose Widevine L1 (HD
Netflix/Prime DRM drops to L3/SD) and possibly some tablet niceties (quad-speaker
tuning, auto-rotate quirks) depending on the GSI.

---

## Device facts that matter

| Item | Detail |
|---|---|
| Model | Lenovo Tab P11 Plus, TB-J616F (Wi-Fi) |
| SoC | MediaTek Helio G90T (MT6785) |
| Storage | UFS |
| Shipped/final OS | Android 11 → 12, patches long since ended |
| Treble | Yes — arm64, A-only-style GSI via `system` partition, dynamic partitions |
| Bootloader unlock | Supported via standard `fastboot flashing unlock` + `unlock_critical` |
| Full-brick recovery | Possible via SP Flash Tool / mtkclient (MediaTek BROM) — this SoC is well supported |

The MediaTek BROM being fully supported by [mtkclient](https://github.com/bkerler/mtkclient)
is your safety net: even a badly botched flash on this chipset is almost always
recoverable, which makes it a low-risk device to experiment on.

## Option 1 (recommended): LineageOS GSI

Official LineageOS doesn't support this device, but **Andy Yan's TrebleDroid-based
LineageOS GSI builds** are the de-facto standard for Treble tablets and receive
regular builds with current security patches (LineageOS 22.x / Android 15-era as
of mid-2026). Users on the P11 Plus's XDA thread report GSIs running well on this
hardware.

- Downloads: [Andy Yan's GSI builds on SourceForge](https://sourceforge.net/projects/andyyan-gsi/files/)
- Pick the **`arm64_bvN`** variant to start (arm64, "b" = A/B-style system-as-root
  which modern dynamic-partition devices use, "v" = vanilla/no GApps, "N" = no
  superuser). Use `bgN` if you want Google apps baked in.
- Alternatives with the same install method: crDroid GSI, VoltageOS (reported
  working on this exact model), Project Elixir, PixelExperience GSI (Android 13
  confirmed working by owners).

### Install outline

Do this from a PC with `adb`/`fastboot` (platform-tools) installed. **This wipes
the tablet.**

1. Update to the latest stock firmware first (best vendor image for the GSI to
   sit on).
2. Settings → About tablet → tap Build number 7× → Developer options → enable
   **OEM unlocking** and **USB debugging**.
3. `adb reboot bootloader`
4. `fastboot flashing unlock` → confirm with Vol+ (device wipes)
5. `fastboot flashing unlock_critical` → confirm with Vol+ (wipes again)
6. Disable verified boot — required or the GSI won't boot:
   `fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img`
   (use the `vbmeta.img` from your stock firmware package)
7. Reboot to fastbootd (userspace fastboot, needed for dynamic partitions):
   `fastboot reboot fastboot`
8. `fastboot delete-logical-partition product` (frees space in the super
   partition if the GSI is bigger than stock system)
9. `fastboot flash system lineage-22.x-...-arm64_bvN.img`
10. `fastboot -w` (factory-reset userdata) then `fastboot reboot`

First boot takes a few minutes. If it bootloops, boot to recovery and factory
reset once more before assuming the image is bad.

### Known caveats on this model

- One XDA user hit `FAILED (unknown status code)` on the unlock command; the fix
  in that thread was different drivers / a Linux machine, and worst case
  **mtkclient can unlock seccfg directly over BROM** on this SoC.
- Unlocking permanently drops **Widevine to L3** — streaming apps cap at SD.
  If HD Netflix on this tablet is your main use case, don't unlock; see Option 3.
- GSIs are generic: test speakers, auto-rotate, brightness, and deep sleep
  battery drain in the first days. Treble-specific fixes live in the GSI's
  built-in "Phh settings" menu.

## Option 2: keep stock, harden and de-bloat it

If you don't want to flash at all, you can still make it a decent
low-trust-surface device:

- `adb shell pm disable-user --user 0 <package>` to strip Lenovo/Google bloat.
- Install a current browser (gets its own security updates independent of OS)
  and do everything in-browser; avoid installing random apps.
- Treat it as an untrusted device: no banking, keep it off sensitive accounts.

This doesn't fix the EOL kernel/firmware, but for the dashboard/media roles
below it's often good enough on an isolated VLAN / guest Wi-Fi.

## Option 3: single-purpose appliance (works with stock *or* a GSI)

An EOL tablet with a nice 11" 2K screen is ideal as a fixed-function device,
where the attack surface is one app:

- **Home Assistant / smart-home wall dashboard** — Fully Kiosk Browser or the
  HA companion app; this is the single most popular retirement job for P11-series
  tablets.
- **Dedicated media remote / streaming panel** — Jellyfin/Plex client.
- **E-reader / recipe stand / digital photo frame** (Fotoo, Immich).
- **Second monitor** for a PC via Deskreen (browser-based, nothing to install).

## What about "real Linux"?

postmarketOS/Ubuntu Touch have no meaningful support for the Helio G90T tablet
platform — display/GPU/Wi-Fi bring-up doesn't exist. A GSI Android is the
realistic "different OS" for this hardware; native Linux isn't, unless you count
a Linux userland in Termux (which works fine on a GSI and can run small
self-hosted services).

## Sources

- [XDA: Lenovo Tab P11 Plus — suggestions for a custom ROM](https://xdaforums.com/t/lenovo-tab-p11-plus-suggestions-for-a-custom-rom.4527571/)
- [XDA: Lenovo P11 Plus TB-J616F bootloader unlock](https://xdaforums.com/t/lenovo-p11-plus-tb-j616f-bootloader-unlock.4557619/)
- [XDA: How to unlock & root Lenovo Tab P11 (sibling device, same procedure)](https://xdaforums.com/t/tutorial-how-to-unlock-root-lenovo-tab-p11.4643758/)
- [XDA: Install custom recovery, GSI and root on TB-J606F (sibling P11)](https://xdaforums.com/t/how-to-install-custom-recovery-gsi-and-root-tb-j606l-f.4666715/)
- [Andy Yan's LineageOS GSI builds (SourceForge)](https://sourceforge.net/projects/andyyan-gsi/files/)
- [XDA: LineageOS 21 TrebleDroid-based GSI thread](https://xdaforums.com/t/gsi-14-lineageos-21-pre-qpr2-light-trebledroid-based.4752540/)
- [DroidWin: Unlock bootloader on Lenovo P11 / P11 Pro / P11 Plus](https://droidwin.com/unlock-bootloader-on-lenovo-p11-p11-pro-p11-plus-tablets/)
- [GetDroidTips: Lenovo Tab P11 / P11 Plus unlock bootloader guide](https://www.getdroidtips.com/lenovo-tab-p11-plus-unlock-bootloader/)
- [mtkclient (MediaTek BROM toolkit)](https://github.com/bkerler/mtkclient)
- [Stock firmware for TB-J616F (brick recovery)](https://firmwarefile.com/lenovo-tab-p11-plus-tb-j616f)
