# Motorola Moto G06 (Lagos): Rooting, GSIs, Debloating & TWRP Recovery

A combined community guide covering bootloader unlocking, KernelSU rooting, stock firmware handling, GSI experimentation, debloating, and the current TWRP v5 limitations on the Motorola Moto G06 (codename: Lagos).

> **Important:** This is a community/personal-experience guide, not an official Motorola document. Procedures can vary by model variant and firmware build. Back up everything before modifying the device. You are responsible for verifying every image and command before flashing.

## Contents

1. [Device and guide scope](#1-device-and-guide-scope)
2. [Warnings and prerequisites](#2-warnings-and-prerequisites)
3. [Rooting the Moto G06 with KernelSU](#3-rooting-the-moto-g06-with-kernelsu)
4. [Removing root](#4-removing-root)
5. [Troubleshooting root and boot issues](#5-troubleshooting-root-and-boot-issues)
6. [Optional GSI experimentation](#6-optional-gsi-experimentation)
7. [GSI benchmark notes](#7-gsi-benchmark-notes)
8. [Debloating](#8-debloating)
9. [TWRP v5 for Lagos: status and 0 MB internal storage](#9-twrp-v5-for-lagos-status-and-0-mb-internal-storage)
10. [Why TWRP cannot decrypt /data](#10-why-twrp-cannot-decrypt-data)
11. [TWRP workarounds](#11-twrp-workarounds)
12. [Things that are not fixes](#12-things-that-are-not-fixes)
13. [What a real TWRP decryption fix requires](#13-what-a-real-twrp-decryption-fix-requires)
14. [Practical recovery rules and FAQ](#14-practical-recovery-rules-and-faq)
15. [Credits and contributors](#15-credits-and-contributors)

---

## 1. Device and guide scope

### Rooting guide test configuration

- Device: Motorola Moto G06 (Lagos)
- Android: 15 (API 35)
- Build ID: VVOB35.78-158
- Security patch: January 2026
- Kernel: 6.6.66-android15-8 (GKI)
- KernelSU Manager: `<3.3.1v>`
- Bootloader unlock: Tanuki.sh (Linux tool)

If your model, variant, or build is different, do not flash the example files from this guide. Follow the procedure using firmware that matches your own device.

### TWRP v5 configuration and status

- Device: Motorola Moto G06
- Codename: Lagos
- SoC: MediaTek MT6768 family (Helio G81 / G80 class)
- Recovery location: recovery ramdisk inside `vendor_boot` (no dedicated recovery partition)
- Layout: Virtual A/B
- TWRP build: `TWRP-lagos-vendor_boot-v5`

Current TWRP v5 status:

- TWRP boots; UI and touch work.
- External microSD card works.
- CPU temperature and battery readings work.
- Vibration/haptics do not work.
- Internal storage reports **0 MB** because this build cannot decrypt `/data`.
- Android itself can still decrypt `/data` normally.

The TWRP limitation is separate from Android root functionality. A working KernelSU installation in Android does not mean TWRP can decrypt the userdata partition.

---

## 2. Warnings and prerequisites

### Read before starting

- Unlocking the bootloader and rooting will wipe storage. Back up everything first.
- Your warranty may be void, and there is always a risk of bricking the device.
- The `init_boot.img` you patch must come from the exact firmware build currently installed on your phone.
- Use firmware specifically made for the Moto G06 (Lagos). Motorola devices may have anti-rollback protection, so downgrading can be risky.
- After every OTA update, you will need to patch the new firmware's `init_boot.img` again.
- Never flash another device's TWRP or `vendor_boot` image.
- Keep original stock images and a known-good rescue firmware available.

### Side effects of unlocking and rooting

- Widevine may drop from L1 to L3, which can reduce streaming quality in Netflix and similar apps.
- Play Integrity may fail, affecting banking apps, wallets, and some games.
- Tanuki.sh is an unofficial bootloader tool. Read its XDA thread and comments, and verify that your exact variant is supported.

### What you need

- A PC with ADB and Fastboot: https://developer.android.com/tools/releases/platform-tools
- A live Linux USB/SD card. Puppy Linux, Linux Mint, or another suitable distribution can be used.
- An ISO-writing tool such as Rufus (https://rufus.ie/), balenaEtcher (https://etcher.balena.io/), or EtchDroid (https://f-droid.org/en/packages/eu.depau.etchdroid/).
- KernelSU Manager: https://github.com/tiann/KernelSU
- The stock firmware ZIP matching the phone's exact current build. The rooting procedure only needs its `init_boot.img`.

---

## 3. Rooting the Moto G06 with KernelSU

### Step 1 — Prepare the phone

1. Open **Settings → About phone**.
2. Tap **Build Number** several times to enable Developer Options.
3. Open Developer Options and enable **USB Debugging**.
4. Connect the phone to the PC and authorize the computer when prompted.

Confirm that ADB sees the device:

```bash
adb devices
```

### Step 2 — Unlock the bootloader

The official Motorola bootloader unlock website did not work for the guide author, so they used the unofficial Linux tool Tanuki.sh. MTK Tools was also tried but was unsuccessful in that experience.

Follow the tool author's instructions in the XDA thread:

https://xdaforums.com/t/unlock-bootloader-motorola-motorola-g06-g06-power-lagos.4780825/

A Linux distribution such as Puppy Linux can be used.

**Unlocking wipes the phone.** After unlocking, the author's device required a manual data wipe:

```bash
fastboot -w
fastboot reboot
```

This also erases user data. Only do it when appropriate and after backing up.

### Step 3 — Identify the exact firmware build

After unlocking, complete enough of Android setup to re-enable USB Debugging and authorize the PC.

Find the current build ID. It may appear at the bottom-left of the expanded notification panel, for example:

```text
15 (VVOB35.78-158)
```

Alternatively:

1. Open Settings.
2. Go to About Phone.
3. Open Android Version.
4. Find and copy Build Number.

Search for the exact build number together with **Moto G06 Lagos stock ROM**. Download firmware for the correct Lagos variant from a reputable source. Check the file hash if the source provides one.

You only need `init_boot.img` for the KernelSU procedure below.

**Do not use an image from a different build.** Keep an untouched copy of the original `init_boot.img`.

### Step 4 — Patch `init_boot.img` with KernelSU

1. Download and install KernelSU Manager from https://github.com/tiann/KernelSU.
2. Copy the original stock `init_boot.img` to the phone.
3. Open KernelSU Manager.
4. Choose the option to install or patch an image.
5. Select the stock `init_boot.img`.
6. Let KernelSU patch it.

The resulting file may have a name similar to:

```text
kernelsu_patched_20261031_042123.img
```

Transfer the patched image back to the PC. For example:

```bash
adb pull /sdcard/Download/kernelsu_patched_20261031_042123.img .
```

Replace the example filename and path with the actual ones. Keep the original, untouched image for recovery or unrooting.

### Step 5 — Flash the patched image

Reboot to the bootloader:

```bash
adb reboot bootloader
```

Or power off and hold Power + Volume Down to enter Fastboot Mode.

Make sure you are in **Fastboot Mode**, not FastbootD or Recovery. Check the active slot:

```bash
fastboot getvar current-slot
```

If the active slot is `a`:

```bash
fastboot flash init_boot_a kernelsu_patched.img
```

If the active slot is `b`:

```bash
fastboot flash init_boot_b kernelsu_patched.img
```

Replace the filename with the actual patched image filename. Do not flash both slots simply because both exist. Follow the active-slot information and device-specific instructions.

Reboot:

```bash
fastboot reboot
```

### Step 6 — Verify root

Open KernelSU Manager after Android boots. It should recognize the KernelSU environment and report:

```text
Working
```

You do not need to use Direct Install just because you manually flashed the patched image. Direct Install is a separate method generally intended for a device that is already rooted.

---

## 4. Removing root

To return to the stock boot image, flash the original, untouched `init_boot.img` from the same firmware build that was patched.

For active slot A:

```bash
fastboot flash init_boot_a init_boot.img
fastboot reboot
```

For active slot B, use `init_boot_b`.

---

## 5. Troubleshooting root and boot issues

### “Unknown error” when flashing slot A or B

The guide author reported that slot A flashed successfully while slot B returned an unknown error. They later downgraded to the January 2026 security patch, confirmed slot A as active, and flashed the patched image there.

The author does not know whether the downgrade was strictly necessary or what caused the error.

If changing the active slot is appropriate for your recovery situation, the command is:

```bash
fastboot set_active a
```

Use `b` instead of `a` for slot B.

**Be careful with downgrading.** Anti-rollback protection may prevent older firmware from booting. A signed firmware ZIP is not proof that downgrading is safe. Verify compatibility before attempting it.

### Bootloop after flashing

Return to Fastboot Mode and restore the original stock `init_boot.img` to the affected active slot.

For slot A:

```bash
fastboot flash init_boot_a init_boot.img
fastboot reboot
```

Use the corresponding `_b` partition if slot B is active.

If the phone still does not boot, further recovery may be necessary. Keep the correct stock firmware available.

The guide author did not need to modify `vbmeta` on their build. The following command is mentioned only as an untested last resort; it should not be treated as a routine step:

```bash
fastboot flash vbmeta --disable-verity --disable-verification vbmeta.img
```

The `vbmeta.img` must come from the same stock firmware. Research the implications before attempting this.

### After an OTA update

An OTA update may overwrite the patched image and remove root. The build ID will also change.

For the new build:

1. Download matching stock firmware.
2. Extract its new `init_boot.img`.
3. Patch it with KernelSU.
4. Flash the new patched image using the active-slot procedure.

Never reuse an old patched image on a different firmware build.

### Magisk boot verification error

The guide author tried Magisk and encountered a boot verification error. They restored the original stock image and switched to KernelSU. Magisk may work in other configurations, but it did not work in that particular experience.

---

## 6. Optional GSI experimentation

If rooting stock ROM keeps causing problems, GSIs are another option to experiment with.

DSU Sideloader: https://github.com/VegaBobo/DSU-Sideloader

Things to know:

- An unlocked bootloader is required.
- DSU works more like a dual-boot setup.
- You generally need to restart from the stock ROM to switch back.
- Storage can be limited. The guide author had around 46 GB available.

This is an alternative for experimenting with different Android builds without completely replacing the stock installation.

---

## 7. GSI benchmark notes

The following Geekbench 7.1 results were recorded by the guide author on a Moto G06 (Lagos), MediaTek MT6769V/CB, with 3.64 GB RAM. The stock score is a generic result found on the web, not a run on the author's phone, so comparisons are approximate.

| ROM | Single-core | Multi-core | Single vs stock | Multi vs stock |
|---|---:|---:|---:|---:|
| Stock (generic web result) | 400 | 1349 | baseline | baseline |
| crDroid 11.16 | 400 | 1454 | 0.0% | +7.8% |
| AOSP GSI (Android 16) | 380 | 1474 | -5.0% | +9.3% |
| E/OS GSI | 372 | 1255 | -7.0% | -7.0% |
| AOSP 17 | 381 | 1473 | -4.8% | +9.2% |
| PixelExp (Android 16) | 381 | 1482 | -4.8% | +9.9% |

The author's interpretation:

- Single-core scores are broadly similar; small differences may be within normal run-to-run variance.
- The tested GSIs scored roughly 8–10% higher in multi-core than the generic stock number. The author suggested reduced Motorola background activity as a possible reason.
- Benchmarks are not everything. Stability, battery life, GPU behavior in games, and root/module compatibility matter in daily use.

---

## 8. Debloating

**Root required:** the Debloater app described here requires a rooted phone with KernelSU.

The app is described as:

- Debloater v1.1, 21 KB, package name `debloat.app`.
- Plain Java, no libraries, no internet, no ads, and zero permissions.
- Available from **Releases → De-bloat**.
- Runs `pm disable-user` on the device. It disables apps rather than uninstalling them.
- The **UNDO** function re-enables all 84 listed packages.

List counts:

- 72 safe entries.
- 12 risky entries.
- 84 entries covered by UNDO.

The risky list includes Play Services, Play Store, Dialer, Contacts, Camera, Setup Wizard, and other core apps. These are off by default unless the user explicitly selects them.

### How the list was developed

The guide author says the list was built through 2–3 months of trial and error on their Moto G06: disabling apps one by one, rebooting, checking what broke, and restoring apps the phone needed. One Motorola core app that had been missed caused a brick once, which is why risky entries remain disabled by default.

---

## 9. TWRP v5 for Lagos: status and 0 MB internal storage

### What happens

When TWRP lagos v5 is booted and **Install**, **Backup**, **Restore**, or the file manager is opened, Internal Storage reports:

```text
Internal Storage (0 MB)
```

Folders such as Download, DCIM, Pictures, and Documents are not visible. Files copied to Android's internal storage do not appear in TWRP.

This does **not** mean the phone is empty, wiped, corrupted, or out of space. It means TWRP cannot decrypt and access the encrypted `/data` partition. Android can still decrypt it normally, and the files remain available when Android boots.

### What still works

- External microSD card mounts and shows its files.
- USB-OTG storage can work if the adapter and drive are supported.
- ADB works in recovery, including ADB sideload.
- Images and ZIPs can be flashed from SD, OTG, or sideload where supported.
- Rebooting to Android works normally.
- Android decrypts `/data` using its full hardware-backed key chain.

The short explanation: internal storage is not a separate partition. It is emulated storage in a directory inside `/data`. If TWRP cannot decrypt `/data`, it cannot show internal storage.

---

## 10. Why TWRP cannot decrypt `/data`

### Storage layout

On this device, the relevant layout includes:

- `super`: dynamic partitions such as system, vendor, product, system_ext, odm, and vendor_dlkm.
- `userdata`: mounted as `/data`, formatted F2FS.
- `metadata`: encryption metadata.
- `boot`, `init_boot`, `vendor_boot`, `dtbo`, and `vbmeta`: boot-chain partitions. The recovery ramdisk is carried in `vendor_boot`.
- MediaTek/Motorola firmware partitions, including preloader, lk, tee, seccfg, nvram, protect, and persist.

Internal storage is emulated from:

```text
/data/media/0
```

Android exposes this to apps as `/sdcard` and `/storage/emulated/0`.

The access chain is:

```text
userdata partition
    -> decrypted and mounted as /data
        -> /data/media/0
            -> Internal Storage
```

If the first step fails, the rest is inaccessible.

### File-Based Encryption (FBE)

The phone uses File-Based Encryption:

- **Device Encrypted (DE):** available after boot and before the user unlocks the phone. Used for some system functions.
- **Credential Encrypted (CE):** available after entering the PIN, pattern, or password. This includes most personal data and internal storage.

File contents and names are protected using keys managed by the kernel's fscrypt layer. Without the correct keys installed in the kernel keyring, the data is unreadable.

### Metadata encryption

The userdata partition also uses metadata encryption. Its filesystem metadata is protected by a separate key stored, wrapped/protected, in the `metadata` partition.

TWRP must first unwrap the metadata key and mount F2FS. It can then attempt to unlock the FBE DE and CE keys.

In simplified terms, there are two stages:

1. Metadata encryption key: needed to mount `/data`.
2. FBE DE/CE keys: needed to access the encrypted file contents.

Failure at the first stage prevents `/data` from mounting. Failure at the second can leave the filesystem mounted while credential-encrypted files remain inaccessible.

### Hardware-backed key handling

The keys are protected by hardware-backed components in the MediaTek Trusted Execution Environment (TEE). The recovery environment needs compatible software and services to communicate with this hardware.

The Android boot process normally coordinates:

- **KeyMint:** manages hardware-backed keys and performs protected key operations.
- **Gatekeeper:** verifies the user's credential and provides an authentication token.
- **vold / fscrypt tooling:** coordinates metadata decryption, key installation, and mounting.

Stock Android starts the relevant services with the expected vendor libraries, firmware, SELinux contexts, and configuration. A custom recovery must recreate the necessary chain inside its own ramdisk. Missing or mismatched pieces can make decryption fail.

### Why v4 and v5 behave this way

The community TWRP port was developed in stages:

- **v1:** bootloop caused by an incorrect or empty platform ramdisk fragment and mismatched load addresses.
- **v2:** bootloop caused by an LZ4 frame-format ramdisk where the stock kernel expected LZ4 legacy format.
- **v3:** reached the TWRP logo but hung during decryption setup.
- **v4:** deliberately disabled crypto/decryption attempts and skipped the extra vendor fstab that reintroduced file-encryption flags. Recovery became usable, but `/data` remained encrypted and internal storage showed 0 MB.
- **v5:** retained the v4 decryption limitation and added working CPU temperature and battery readings. Vibration still does not work.

The honest status is that decryption was not accidentally broken in v5. It was intentionally left disabled after the v3 attempt hung. The 0 MB display is therefore an expected limitation of this build.

### Common incorrect assumptions

- **“The storage is empty or full.”** No. TWRP cannot read it; Android can.
- **“Removing the lockscreen PIN will fix it.”** No. Metadata encryption and DE keys still exist.
- **“Formatting data fixes it permanently.”** No. It wipes data, and Android may encrypt the partition again on boot.
- **“I can mount the raw userdata block device manually.”** Not without the required metadata key.
- **“The SD card works, so internal storage should too.”** Portable SD storage is generally not protected by the same `/data` encryption chain.
- **“A different theme or recovery UI will fix it.”** No. The missing piece is the decryption stack, not the interface.

---

## 11. TWRP workarounds

A recovery that cannot decrypt `/data` can still be useful if flashable files are supplied from outside internal storage.

### 11.1 External microSD card — recommended

Use a portable microSD card, not one formatted as Android adoptable/internal storage.

- exFAT is recommended because it supports files larger than 4 GB.
- FAT32 works but cannot store a single file larger than 4 GB.
- NTFS support in TWRP can be inconsistent.

Copy ROM ZIPs, KernelSU/Magisk ZIPs, modules, GApps, and images to the card from Android or a PC card reader.

In TWRP:

- Open **Install → Select Storage → Micro SD card** to flash.
- Open **Backup → Select Storage → Micro SD card** to save supported partition backups.

Backups of boot, vendor_boot, dtbo, vbmeta, super/dynamic partitions, and other offered non-data partitions can be saved to SD. The encrypted Data partition remains the problem.

Keep a known-good stock `vendor_boot` image and rescue files on the card.

### 11.2 USB-OTG drive

Use a USB flash drive or SSD with an OTG adapter. exFAT is recommended.

In TWRP:

1. Open Mount and check USB-OTG.
2. Open Install or Backup.
3. Select USB-OTG as storage.

If it does not appear, try another adapter or drive, connect it before booting recovery, or check the Mount screen. SD is considered more reliable on this device.

### 11.3 ADB sideload

ADB sideload streams a supported ZIP from the PC and does not need internal storage.

On the phone:

1. Open **Advanced → ADB Sideload**.
2. Swipe to start sideload mode.

On the PC:

```bash
adb sideload your-file.zip
```

This works for flashable ZIPs that support sideload. It does not flash raw `.img` files. Use Fastboot or TWRP's Install Image feature for those.

Use a reliable cable and direct USB port. In recovery, `adb devices` should list the phone as `recovery` or `sideload`, depending on the mode.

### 11.4 ADB push to a temporary location

A file can be pushed to RAM or a mounted SD card:

```bash
adb push file.zip /tmp/
adb push file.zip /external_sd/
```

`/tmp` disappears on reboot and is limited by available RAM. This is a 4 GB RAM phone, so avoid pushing large files there.

### 11.5 Fastboot for raw images

Raw partition images can be flashed from the bootloader without relying on TWRP storage.

Examples:

```bash
fastboot flash vendor_boot vendor_boot.img
fastboot flash boot boot.img
```

These are examples, not universal commands for every slot/layout. Check the active slot:

```bash
fastboot getvar current-slot
```

Use the intended partition and slot, and never flash a `vendor_boot` image built for another device or an incompatible stock build. Keep the matching stock image ready.

### 11.6 MTP

TWRP's **Mount → Enable MTP** can expose mounted storage to a PC. When `/data` is encrypted, internal storage remains absent or empty over MTP too. The SD card can still be accessed. A card reader is often faster and more reliable.

---

## 12. Things that are not fixes

### Removing the PIN or password

This does not remove FBE or metadata encryption. It also reduces lockscreen security. Do not remove your credential just to try to make TWRP decrypt.

### Disable Force Encryption (DFE) ZIPs

DFE packages modify the vendor fstab so Android does not encrypt `/data` after formatting.

On a modern MediaTek Motorola device, this is risky:

- Formatting data is required, so it causes a full wipe.
- A ROM/vendor update may restore the fstab and cause Android to encrypt `/data` again.
- A mismatched package can cause bootloops or unusable userdata.
- Unencrypted userdata is a security downgrade: someone with physical access and recovery/Fastboot access may be able to read data.
- Some apps and integrity checks may behave differently.

DFE is not a repair for this TWRP build. Do not flash a random DFE ZIP from another device. Any package for Lagos would need to be device-specific and tested.

### Format Data in TWRP

**Wipe → Format Data** destroys encryption keys and erases user data and internal storage. TWRP may then show a usable empty `/data` temporarily.

When Android boots, a stock or encryption-by-default ROM may encrypt it again, returning TWRP to the 0 MB state.

Formatting data is appropriate when changing ROMs that require it, recovering from corrupted userdata, or deliberately starting clean with a complete backup stored elsewhere. It is not a permanent fix for TWRP's decryption limitation.

### Flashing another device's TWRP or vendor_boot

Never do this. `vendor_boot` contains device-specific ramdisks, kernel modules, DTB, and load addresses. An image for another device can cause a bootloop or require a full stock restore or deeper recovery.

### Editing fstab flags without the decryption stack

Removing encryption flags can stop TWRP from attempting the failing decryption path, but it does not make decryption work. Adding flags back without the required HAL services can bring back the v3 hang. Flags alone are not the decryption engine.

---

## 13. What a real TWRP decryption fix requires

Proper internal-storage support requires bringing up the complete Android decryption chain in recovery.

### 13.1 TWRP crypto support and kernel configuration

A recovery build needs FBE and metadata-decryption support enabled, using the appropriate flags for the TWRP branch, such as:

- `TW_INCLUDE_CRYPTO`
- `TW_INCLUDE_CRYPTO_FBE`
- `TW_INCLUDE_FBE_METADATA_DECRYPT` or the branch equivalent

The TWRP base must support the Android version on the phone. Kernel support must match stock for fscrypt, F2FS encryption, and inline crypto.

### 13.2 Correct recovery fstab

The recovery fstab must describe userdata exactly as stock does:

- F2FS filesystem.
- Correct `fileencryption=` cipher and mode strings.
- Correct `metadata_encryption=` settings.
- Correct key directory, such as `/metadata/vold/metadata_encryption`.
- Correct mount flags, quota, checkpoint, and reserved-size options.
- A valid, mountable `/metadata` entry available before decryption begins.

The stock vendor fstab is the source of truth. Do not invent encryption parameters.

### 13.3 Vendor HAL services in recovery

The recovery ramdisk needs compatible vendor services and libraries, typically including:

- KeyMint service and the MediaTek/Motorola implementation.
- Gatekeeper service and its implementation.
- TEE client libraries and any required MediaTek trusted-application loader or TEE daemon.
- vold / fscrypt helpers or TWRP equivalents.
- All shared-library dependencies from the same stock build.

Services need suitable init entries, users/groups, SELinux contexts, and startup order. Missing or mismatched components can cause decryption to fail.

### 13.4 SELinux policy

Recovery has its own SELinux policy. It needs appropriate access for HAL services, TEE device nodes, keymint/gatekeeper paths, and `/metadata`.

Permissive SELinux can help identify denials during development, but a release build should be enforcing as far as practical. An unaudited permissive-only build is not a proper fix.

### 13.5 Credential flow

TWRP must:

1. Prompt for PIN, pattern, or password.
2. Pass the credential through Gatekeeper for hardware verification.
3. Receive the authentication token.
4. Use it with KeyMint to unwrap credential-encrypted keys.

Pattern/password handling, no-lockscreen cases, wrong-credential behavior, and hardware throttling must be tested. Do not brute-force credentials during debugging.

### 13.6 Useful debugging logs

Save logs to the SD card before rebooting, because `/tmp` is lost when recovery restarts.

Useful sources include:

```text
/tmp/recovery.log
adb shell dmesg
logcat (if available in recovery)
TWRP terminal: mount output, ls /metadata, ls /data
```

Check:

- Whether `/metadata` mounts.
- Whether metadata key files exist under `/metadata/vold/metadata_encryption`.
- Whether KeyMint and Gatekeeper start or crash.
- Linker errors and missing shared libraries.
- SELinux denials mentioning keymint, gatekeeper, tee, or vold.
- fscrypt errors in `dmesg`.
- Whether failure occurs at metadata unwrap or at CE unlock.

These are different failure stages and need different fixes.

### 13.7 Testing checklist for a fixed build

A build should not be called decryption-capable until it passes all relevant tests:

- [ ] Boots to TWRP without hanging on the splash screen.
- [ ] Prompts for credentials when a PIN, pattern, or password is set.
- [ ] Correct credentials decrypt successfully and internal storage shows its real size.
- [ ] Download and DCIM files are visible.
- [ ] Wrong credentials fail cleanly without hanging or damaging data.
- [ ] No-lockscreen/default-password case works.
- [ ] ZIP installation from internal storage works.
- [ ] Backup to internal storage and restore work.
- [ ] SD, OTG, and ADB sideload still work.
- [ ] Android reboots and decrypts normally, with lockscreen functionality intact.
- [ ] Both slots work, or any slot limitation is documented.
- [ ] Behavior after stock OTA/build changes is tested or documented.

Until this matrix passes, the accurate label is: **Decryption not working; internal storage 0 MB; use SD, OTG, or sideload.**

Alternative recoveries such as OrangeFox, PitchBlack, and SkyHawk use the same fundamental decryption stack. A different interface does not bypass the KeyMint/Gatekeeper/metadata work.

---

## 14. Practical recovery rules and FAQ

### Practical rules for using TWRP v5 today

1. Keep flashable files on a portable microSD card, not internal storage.
2. Keep stock rescue images (`vendor_boot`, `boot`, `init_boot`, `dtbo`, and `vbmeta`) for the exact stock build on both SD and PC.
3. Back up photos, files, app exports, authenticator seeds, and recovery codes outside the phone. TWRP cannot back up encrypted Data on this build.
4. Know the active slot before flashing `vendor_boot`.
5. Test ADB sideload from a PC before you need it in an emergency.
6. Never format data as an experiment.
7. Never flash another device's recovery/vendor_boot, DFE, or an unrelated decryption-fix ZIP.
8. If TWRP hangs or a flash goes wrong, return to Fastboot, flash the matching stock `vendor_boot` to the intended active slot, and boot Android. Lenovo Rescue / Software Fix may be needed if Fastboot is unreachable.
9. When reporting bugs, include `recovery.log`, what you flashed, the slot, the stock build, and the exact steps.

### FAQ

**Is my data deleted when TWRP says 0 MB?**

No. Boot Android and check. TWRP's 0 MB display means it cannot read encrypted data.

**Can I install a ROM, KernelSU, or Magisk with this TWRP?**

Yes, from SD, USB-OTG, or ADB sideload, provided the ZIP supports the chosen installation method. Internal storage is the unavailable source.

**Can TWRP back up apps and data?**

Not the Data partition while decryption is unavailable. Back up from Android using app exports, cloud, PC copy, or root backup tools. TWRP can still back up supported non-data partitions to SD.

**Will removing my PIN help?**

No. Encryption remains.

**Will formatting data help?**

Only temporarily, and it wipes the phone. Android may encrypt userdata again after boot.

**Is 0 MB a v5-specific bug?**

No. v4 and v5 share the limitation because crypto is disabled. A future build would need the full decryption bring-up and testing described above.

**Does this affect Android, root, or daily use?**

The limitation described here exists inside TWRP. Android decrypts normally, and KernelSU can work in Android.

**Does installing TWRP let someone read my data?**

TWRP without decryption cannot read encrypted data without the required credentials and key chain. An unlocked bootloader still reduces physical security: someone with the phone can flash images, wipe it, or attack the lockscreen. Keep a strong credential and off-device backups.

**When will decryption be fixed?**

There is no reliable date. It requires KeyMint/Gatekeeper/metadata bring-up and passing the testing matrix. Until then, use SD, OTG, or sideload.

---

## 15. Credits and contributors

- XDA thread author — Motorola G06 bootloader unlocking method.
- Tanuki.sh — Linux bootloader unlocking tool.
- KernelSU — https://github.com/tiann/KernelSU
- DSU Sideloader — https://github.com/VegaBobo/DSU-Sideloader
- **lukekorea157 (Luke)** — rooting guide, flashing, GSI testing, benchmark runs, and the Debloater package list.
- **Claude (Anthropic)** — benchmark analysis, comparison spreadsheet, and write-up assistance.
- **Muse (Meta AI)** — built the Debloater app (plain Java, no libraries, no internet, no ads, 21 KB) and helped write the Debloater section.

The rooting guide and TWRP notes are based on personal/community testing, not an official Motorola procedure. Verify the exact model, build ID, active slot, and SHA256 checksum before flashing anything. Patching your own image from matching stock firmware is preferable to trusting an unknown pre-patched binary.

---

