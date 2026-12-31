# tucana-orangefox

OrangeFox R12.0_1 (fox_12.1) for the Xiaomi Mi Note 10 and Mi Note 10 Pro (tucana), retrofit
dynamic partitions, for LineageOS. Installed to the recovery partition.

## Read this before flashing

- Keymaster binds the metadata encryption key to the Android version and security patch level.
  The recovery must report the same values as the ROM's `boot.img`. With a lower patch level
  `/data` stays encrypted (keymaster error -38); with a higher one keymaster may upgrade the key,
  after which the ROM can no longer unlock `/data`. Check the image against your ROM before
  flashing: [Before installing: check the recovery](#before-installing-check-the-recovery).
- With spoofing modules `getprop` may show a fake patch level; PatchCheck and `patch-check.ps1` read
  the boot image header instead.
- The tucana bootloader does not act on `fastboot reboot recovery`. After flashing, hold
  Power + Volume Up to boot into recovery.
- Do not use Fix Contexts or other functions that relabel `/data`. The recovery's Android 12
  SELinux library does not know the per-user levels of newer Android versions; this is why the
  automatic `restorecon` in vold was removed (see [recovery-patches/](recovery-patches/README.md)).

## Apps cannot create their Android/data folder

Before v2026.11.09, every OrangeFox session that decrypted the user's storage relabelled
`/data/misc_ce/0/checkin` to `u:object_r:checkin_data_file:s0`. On the next boot LineageOS 23.2
could not prepare the user's credential-encrypted storage: `sys.user.0.ce_available` stays empty,
apps cannot create `/storage/emulated/0/Android/data/<package>` (`getExternalFilesDir()` returns
null) and some crash at start. The log shows `avc: denied { relabelfrom } ... name="checkin"`.
v2026.11.09 no longer relabels the directory (see [recovery-patches/](recovery-patches/README.md)),
but a label changed by an earlier version stays. Check it in Android with root:

```
adb shell su -c "ls -ldZ /data/misc_ce/0/checkin; getprop sys.user.0.ce_available"
```

If the label ends in `:s0` instead of `:s0:c512,c768`, set it once and restart:

```
adb shell su -c "chcon u:object_r:checkin_data_file:s0:c512,c768 /data/misc_ce/0/checkin"
```

After the restart and unlocking, the same check shows `s0:c512,c768` and `true`. Apps whose
first start failed may need their data cleared once. Do not use `resetprop` on
`sys.user.0.ce_available`: it hides the symptom while the storage stays unprepared.

## Installing

```
fastboot flash recovery <OrangeFox .img>
```

Then hold Power + Volume Up. From a running OrangeFox the `.zip` can be installed instead.

## Updating LineageOS

tucana has its own recovery partition. A LineageOS zip installed from OrangeFox writes boot,
dtbo, vbmeta and the system, vendor, product, odm and system_ext partitions, but not recovery,
so OrangeFox stays in place. Keep the LineageOS developer option "Update recovery" off; with it
on, the ROM replaces the recovery at boot.

The steps below were written while updating both test phones from lineage-23.2-20261019 to
lineage-23.2-20261026 with OrangeFox v2026.10.21-r3 on 30 October 2026. One phone had BiTGApps
(Google Apps, CORE), the other the BiTGApps microG installer; both were rooted with FolkPatch.
The pictures are from that update.

### Before installing: check the recovery

Check whether your OrangeFox image fits the new LineageOS build before you install the build.

**Recommended: PatchCheck**, an app for Windows and Android. Download it from
[PatchCheck releases](https://github.com/Gursu-Bilisim/PatchCheck/releases): the zip of the
`windows-v…` release (needs the
[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)) or the APK of the
`android-v…` release (Android 8.0 or later, no root). It only reads the files and flashes nothing.

1. Choose the whole LineageOS zip as the ROM. A bare `boot.img` does not say which device it is
   for, so it cannot give a green result.
2. Choose your OrangeFox `.img` or `.zip` as the recovery.
3. Read the card:

| Card | What to do |
|---|---|
| Green: `This image fits this ROM.` | Continue with step 1; OrangeFox stays as it is. |
| Yellow: `This recovery cannot decrypt /data on this ROM. Wait for an image built for this ROM.` | The new build has a later security patch month or Android version. Follow [When the security patch changes](#when-the-security-patch-changes). |
| Red: `Do not flash: ...` | The image is for another device, or it reports a later security patch month or Android version than the ROM. Do not flash it on this ROM. |

**Alternative: the script** `patch-check.ps1` from this repository, on a Windows computer:

```
powershell -ExecutionPolicy Bypass -File patch-check.ps1 -Zip <new LineageOS zip> -RecoveryImg <your OrangeFox .img | .zip>
```

Give the whole LineageOS zip with `-Zip`. With `-BootImg` the script cannot compare the device and
writes `RESULT: device not compared` instead of a match.

| Line | Meaning |
|---|---|
| `Boot header`, `Recovery header` | Android version and security patch month of the new build and of your OrangeFox image. Keymaster binds the `/data` keys to these values. |
| `ROM fstab`, `Recovery fstab` | `/data` encryption of the new build and of OrangeFox: fscrypt v2 with wrapped keys and metadata encryption in both. If the fscrypt versions differ, `RESULT` is red: OrangeFox cannot unlock `/data`. |
| `RESULT: match, no rebuild needed` | Both headers carry the same values. Continue with step 1; OrangeFox stays as it is. |
| `RESULT: mismatch, rebuild with PLATFORM_SECURITY_PATCH := ...` | The two headers carry different values. If the new build has the later security patch month or Android version, follow [When the security patch changes](#when-the-security-patch-changes). |

For lineage-23.2-20261026 and v2026.10.21-r3 the output was:

```
OTA device     : tucana
OTA metadata   : security patch 2026-10-01
Boot header    : Android 16.0.0, patch 2026-10 (header v2)
Boot kernel    : 4.14.357-openela-perf-ge03e5ba22586, clang 21.0.0
ROM fstab      : /data f2fs, fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized+wrappedkey_v0 (fscrypt v2), metadata encryption: yes [fstab.default]
Recovery header: Android 16.0.0, patch 2026-10
Recovery fstab : /data f2fs, fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized+wrappedkey_v0 (fscrypt v2), metadata encryption: yes [system/etc/recovery.fstab]
Recovery device: tucana
RESULT: match, no rebuild needed
```

### Step 1: copy the files to the phone

The phone runs Android with USB debugging on (or OrangeFox after step 4). From the folder that
holds the files:

```
adb push lineage-23.2-20261026-nightly-tucana-signed.zip /sdcard/Download/
adb shell sha256sum /sdcard/Download/lineage-23.2-20261026-nightly-tucana-signed.zip
certutil -hashfile lineage-23.2-20261026-nightly-tucana-signed.zip SHA256
```

The two SHA-256 values must be the same. Copy add-on zips (Google Apps, microG) the same way.
Wait until each command has finished before typing the next one; text typed ahead is mixed into
the output and the hashes become hard to compare.

For root you also need the new build's unpatched `boot.img`. It is at the root of the LineageOS
zip; any zip tool extracts it (for example 7-Zip). Copy it with `adb push boot.img /sdcard/Download/`
and keep a copy on the computer: it is also the way back if Android does not start.

Other ways to copy: MTP (the phone's `Download` folder in Windows Explorer), or a USB stick (see
[USB storage](#usb-storage)).

### Step 2: patch the new boot.img (root only)

The root manager patches a file; it does not need to run on the new system. On the test phones
FolkPatch patched the 20261026 `boot.img` while 20261019 was still running. The first icon, a
magic wand, opens the `Install` page; there choose `KernelPatch Patching/Installing`,
`Select a boot image to patch`, then `Download/boot.img`.

<img src="docs/update/folkpatch-install-menu.jpg" width="240" alt="FolkPatch Install page: KernelPatch Patching/Installing with Select a boot image to patch, Use local patch file (KPimg), Patch and install">

The `Patches` page shows the kernel of the selected image. For 20261026 it ends with
`Mon Oct 26 07:24:10 UTC 2026`; an image patched for an earlier build carries that build's kernel
and ramdisk, so do not reuse it. `Start` writes the patched image to `Download`:

<img src="docs/update/folkpatch-patch-start.jpg" width="240" alt="FolkPatch Patches page, Mode: Patch, kpimg 0.13.8, kernel 4.14.357 built Mon Oct 26 2026, Start button"> <img src="docs/update/folkpatch-patch-output.jpg" width="280" alt="Successfully Patched! Output file is written to /storage/emulated/0/Download/folk_patched_115032_0.13.8_zdvw.img">

### Step 3: start OrangeFox

One of:

- `adb reboot recovery` (Android with USB debugging)
- Power menu, `Restart...`, `Recovery`. The menu offers `Recovery` only with `Advanced restart`
  enabled in Developer options.
- Phone off, then hold Power and Volume Up.

`fastboot reboot recovery` from the bootloader did not start OrangeFox on the test phones.

<img src="docs/update/android-power-menu-restart.jpg" width="240" alt="Android power menu after Restart: System, Recovery, Fastbootd, Bootloader"> <img src="docs/update/android-developer-advanced-restart.jpg" width="280" alt="Developer options, Advanced: Advanced restart enabled, include options in the power menu for restarting into recovery or bootloader">

### Step 4: unlock /data

Tap an empty area of the screen once, then draw the pattern (see
[Known issue: first touch after boot](#known-issue-first-touch-after-boot)). A PIN or password is
entered on the same page with a keyboard.

<img src="docs/update/orangefox-decrypt-pattern.jpg" width="240" alt="OrangeFox Decrypt page: Data Partition is encrypted, please enter the pattern">

### Step 5: install the ROM and add-ons

1. `Files` tab, `/sdcard/Download`.

   <img src="docs/update/orangefox-files-download.jpg" width="240" alt="OrangeFox Files tab in /sdcard/Download with the patched boot image, the LineageOS zip and the microG installer">

2. Tap the LineageOS zip. The `Install ZIP` page shows `1 of max of 10 Files queued`. Leave
   `Reboot after installation is complete` off.
3. `Add to Queue`, then the add-on zip. The queue now holds two files; the LineageOS zip is
   installed first.

   <img src="docs/update/orangefox-install-zip-queue.jpg" width="240" alt="Install ZIP, Queue 1 of max of 10 Files queued, lineage-23.2-20261026 zip, Add to Queue"> <img src="docs/update/orangefox-install-zip-addon.jpg" width="240" alt="Install ZIP, Queue 2 of max of 10 Files queued, BiTGApps zip, Swipe to Install">

4. `Swipe to Install`. During the LineageOS zip the log shows `BiTGApps Backup Complete` before
   the partitions are written and `BiTGApps Restore Complete` after them (`MicroG Backup Complete`
   on the microG phone): the add-on's OTA survival script carries it over. Install the add-on zip
   again in the same queue anyway. The survival script of the microG installer
   (`70-fakegapps.sh`, 20260822) restores the apps, libraries and permission files, but not what
   the installer changes in the ROM: `enforce` to `log` for privileged app permissions in
   `build.prop`, the battery-saver entries for GMS, and `runtime.sh` / `runtime.rc`. With
   `enforce`, a privileged permission missing from the allowlist keeps Android from starting.
   Accounts and app data stay.

   <img src="docs/update/orangefox-install-log.jpg" width="240" alt="Installing file 2 of 2; log of the LineageOS zip with BiTGApps Backup Complete and BiTGApps Restore Complete"> <img src="docs/update/orangefox-install-done.jpg" width="240" alt="Install ZIP Successful 2 of 2, Installing Google Apps, Installation complete, Reboot Recovery and Reboot System buttons">

Without root, continue with step 7 or 8.

### Step 6: flash the patched boot image (root only)

Do this after the zips: the LineageOS zip writes its own, unpatched `boot.img`. `Files`,
`/sdcard/Download`, the patched image. The `Flash Image File` page asks for the partition: choose
`Boot` (not `Recovery`, not `Super`), then `Swipe to install Image`.

<img src="docs/update/orangefox-flash-image-boot.jpg" width="240" alt="Flash Image File, folk_patched image, Partition: Boot selected, Recovery, Super"> <img src="docs/update/orangefox-flash-image-done.jpg" width="240" alt="Log ends with IMAGE FLASH STARTED, Image to flash folk_patched, IMAGE FLASH COMPLETED">

ROM, add-ons and root then start together at the first boot. If Android does not start, the cause
cannot be told apart: flash the unpatched `boot.img` from `Download` the same way (partition
`Boot`) and start again. The alternative order is to choose `Reboot System` after step 5, check
the first boot without root, then come back to OrangeFox (step 3) for this step.

### Step 7: check that OrangeFox stayed (optional)

Still in OrangeFox:

```
adb shell "sha256sum /dev/block/by-name/recovery"
```

The value is the SHA-256 of your OrangeFox image (`SHA256SUMS` on its release page). On the test
phones it printed `8a2549d31a2834e4151a1f0b7accbde479e5d43c9ea48ec5670658ea7be00fca`,
v2026.10.21-r3.

### Step 8: first boot

`Reboot System`. The LineageOS updater (Settings,
System, System updates) shows the installed build. With spoofing modules, About phone can show
`LineageOS version: Unknown`; the updater page still shows the build date and security update.

<img src="docs/update/lineage-updater-build.jpg" width="240" alt="System updates: LineageOS Android 16, Build date Oct 26, Security update Oct 2026"> <img src="docs/update/folkpatch-working.jpg" width="240" alt="FolkPatch Working, KernelPatch 0.13.8, FolkPatch 115032, kernel 4.14.357-openela-perf-ge03e5ba22586">

With root, the root manager should report that it works (FolkPatch: `Working`).

### When the security patch changes

If PatchCheck says that the recovery cannot decrypt `/data` on this ROM, or the script reports
`RESULT: mismatch`, wait for an OrangeFox image built for the new build.
The new OrangeFox may be written early, but it must not be started before the new ROM has started
once: that first start upgrades the `/data` keys to the new values.

In one OrangeFox session, without fastboot (Mi Note 10, 20261026 to 20261228, 30 December 2026):

1. Copy the new OrangeFox `.img` to the phone together with the other files (step 1) and compare
   its SHA-256 with `SHA256SUMS`.
2. Install the ROM and add-ons, and the patched boot image if you use root, with the OrangeFox
   that is on the phone now (steps 3 to 6).
3. Last, flash the new OrangeFox image: `Files`, `/sdcard/Download`, the OrangeFox `.img`,
   partition `Recovery` (not `Boot`, not `Super`), `Swipe to install Image`.
4. `Reboot System`, not `Reboot Recovery`. Let Android start and unlock it once. After that the
   new OrangeFox can be used.

If Android does not start, do not enter the recovery. From the bootloader, `fastboot flash boot
<unpatched boot.img>` of the new build removes root as a possible cause.

With fastboot (Mi Note 10 Pro, same builds, 29 December 2026):

1. Install the ROM and add-ons with the OrangeFox that is on the phone now (steps 1 to 6).
2. `Reboot System` and let the new ROM start once.
3. `adb reboot bootloader`, then `fastboot flash recovery <OrangeFox .img>`.

If the new ROM has already started and you want to flash from the older OrangeFox, that OrangeFox
can no longer unlock `/data`, so `/sdcard` is not readable there: put the image on a USB stick, or
`adb push <OrangeFox .img> /tmp/` (kept in RAM until reboot).

Booting the newer OrangeFox while the older ROM is still installed can upgrade the key, after
which that ROM cannot unlock `/data`.

After Format Data `/sdcard` does not exist until the ROM has booted once; copy files with a USB
stick or `adb push <file> /tmp/`.

## USB storage

A USB stick shows up as USB-OTG on the Mount page and as USB Storage in the storage menu of the
Files tab. FAT32, exFAT (kernel driver) and NTFS (`ntfs-3g`) are mounted. The phone has one USB
port: while a stick or hub is attached the phone is the USB host, so MTP and ADB are not
available. Turn MTP off on the Mount page before attaching the stick; with MTP still on, the first
mount attempt can fail.

## Known issue: first touch after boot

The first touch after boot is cut short by the touch controller (ST FTS panel): the kernel
reports a release while the finger is still on the screen. A pattern drawn as the first touch
arrives incomplete and counts as one failed attempt; later touches are normal. Tap an empty area
of the screen once before drawing the pattern. The same happens in the ROM, where it can cost one
digit of the SIM PIN. The cause is in the kernel and device tree (the Goodix and FTS drivers
configure the same reset and interrupt pins differently), not in OrangeFox.

## Building

1. Sync OrangeFox `fox_12.1` (see the OrangeFox wiki) into `<OrangeFox source tree>`.
2. Clone this repository to `<OrangeFox source tree>/device/xiaomi/tucana`.
3. Apply the two patches in [recovery-patches/](recovery-patches/README.md) (`bootable/recovery`
   and `system/vold`).
4. Build:

```bash
cd <OrangeFox source tree>
source build/envsetup.sh
for v in $(compgen -e | grep -E '^(OF_|FOX_)'); do unset "$v"; done
export TARGET_PRODUCT=twrp_tucana
source device/xiaomi/tucana/vendorsetup.sh
rm -f /tmp/tucana/fox_env.sh
lunch twrp_tucana-eng
touch bootable/recovery/orangefox.mk
mka adbd libminuitwrp mount.ntfs fsck.ntfs mkfs.ntfs libntfs-3g libfuse-lite
P=out/target/product/tucana
mkdir -p $P/recovery/root/system/{lib64,bin}
cp $P/system/lib64/{libminuitwrp,libntfs-3g,libfuse-lite}.so $P/recovery/root/system/lib64/
cp $P/system/bin/{mount,fsck,mkfs}.ntfs $P/recovery/root/system/bin/
rm -f $P/recovery.img $P/ramdisk-recovery.img $P/ramdisk-recovery.cpio
mka recoveryimage
```

Run the commands on separate lines: `source build/envsetup.sh` can return a non-zero status, so
a chain joined with `&&` stops after it. The output is
`out/target/product/tucana/OrangeFox-*-tucana.img` and `.zip`.

For a release, delete `out/target/product/tucana` before step 4. The post-install commands that
fill the ramdisk do not run again in an incremental build, so the ramdisk can end up with a mix of
old and new libraries. The full product build also adds `/file_contexts`, `system/etc/nano` and
`system/etc/terminfo`, which incremental builds of this tree lacked.

Why the extra lines:

- `vendorsetup.sh` exports its values only while `TARGET_PRODUCT` is `twrp_tucana`.
  `envsetup.sh` sources every `device/*/*/vendorsetup.sh` in alphabetical order, so in a source
  tree with other OrangeFox devices another device's values would otherwise be used.
- `lunch` writes the OrangeFox settings to `/tmp/tucana/fox_env.sh`, and the packaging step
  reads them from there. Check that `FOX_BUILD_DEVICE` is `tucana` and that
  `FOX_VIRTUAL_AB_DEVICE`, `FOX_VENDOR_BOOT_RECOVERY` and `FOX_AB_DEVICE` are not `1`. The values
  compiled into the recovery come from `bootable/recovery/orangefox.mk`, which Kati only re-reads
  when a makefile changes, hence the `touch`.
- `libminuitwrp.so` is copied into the ramdisk by a post-install command that does not run
  again in an incremental build. Since the colour change in `recovery-patches/`, the `recovery`
  binary needs the new library (`res_swap_red_blue`); an old copy keeps the recovery from
  starting. `recovery-inspect.ps1` checks this in its Display group. The NTFS tools
  (`TW_INCLUDE_NTFS_3G`: `mount.ntfs`, `fsck.ntfs`, `mkfs.ntfs`, `libntfs-3g.so`,
  `libfuse-lite.so`) reach the ramdisk the same way and are copied by hand too.
- The theme is copied into `recovery/root/twres`, but the ramdisk and the image do not depend on
  those files: after a change to theme files only, `mka recoveryimage` keeps the old image.
  Deleting `recovery.img`, `ramdisk-recovery.img` and the uncompressed `ramdisk-recovery.cpio`
  makes it rebuild all three; without the `.cpio` the old ramdisk is compressed again.

### Updating for a new LineageOS build

Take `kernel` and `dtb.img` from the new `boot.img` and `dtbo.img` from the new `dtbo.img`, then
set `PLATFORM_SECURITY_PATCH` (and `PLATFORM_VERSION` for a new Android version) in
`BoardConfig.mk` from the `boot.img` header. `VENDOR_SECURITY_PATCH` comes from
`ro.vendor.build.security_patch` in the ROM's `vendor/build.prop`.

## Tools

The two PowerShell scripts are shared by the Gursu-Bilisim OrangeFox repositories (tucana,
bramble, gts7xlwifi, jackpotlte). They work in Windows PowerShell 5.1 and PowerShell 7 and flash
nothing.

### patch-check.ps1

Checks whether a recovery image fits a ROM build before you flash it. The
[PatchCheck](https://github.com/Gursu-Bilisim/PatchCheck) apps for Windows and Android do the same
check without a command line; the script is kept in that repository and copied here. For a tucana
`recovery.img` the verdict comes from the image header: Android version and security patch must
match the ROM's `boot.img`. The kernel version is shown for information; a kernel difference
does not block decryption on tucana.
The `ROM fstab` and `Recovery fstab` lines show the `/data` entry of both images: fscrypt
policy and whether metadata encryption is used. On tucana both read
`v2+inlinecrypt_optimized+wrappedkey_v0` with metadata encryption; if the fscrypt versions
differ, the image cannot decrypt `/data` on that ROM.

```
powershell -ExecutionPolicy Bypass -File patch-check.ps1 -Zip <LineageOS zip> -RecoveryImg <OrangeFox .img | .zip>
```

`-BootImg <boot.img>` in place of `-Zip` compares the values only. A bare `boot.img` does not name
its device, so the result is `device not compared`, never a match.

Optional: `-SaveTo <folder>` also writes the unpatched `boot.img` of the ROM zip to that folder.

### recovery-inspect.ps1

Lists what an OrangeFox image contains, without flashing it. The script reads the device from
the image and runs that device's checks. For tucana: header v2 and DTB, the
`/dev/block/bootdevice` link, the QTI decryption chain (qseecomd and its listener libraries,
keymaster 4.1 and gatekeeper 1.0, VINTF manifest with keystore2), health HAL, display library and
USB. Accepts the `.img` or the OrangeFox `.zip`.

```
powershell -ExecutionPolicy Bypass -File recovery-inspect.ps1 -Img <OrangeFox .img | .zip>
```

### release.sh

Publishes the latest build as a GitHub release: image, zip, both scripts, `TEST-NOTES.md` and
`SHA256SUMS`. It stops if `test-notes.md` is older than the image, if the image's SHA-256 is not
recorded in `test-notes.md`, or if `bootable/recovery` or `system/vold` no longer match the
diffs in `recovery-patches/`. `./release.sh r2` adds a suffix for a second release
on the same day; `FOX_TREE=<OrangeFox source tree> ./release.sh` if the build is not three
folders above the device tree.

## Credits and license

This tree started as a fork of [LIECOTI/tucana-orangefox](https://github.com/LIECOTI/tucana-orangefox)
and uses work from TeamWin, LineageOS and OrangeFox. [NOTICE](NOTICE) lists every source and its license.

- Files written for this repository: Apache License 2.0 ([LICENSE](LICENSE)).
- Changes to OrangeFox/TWRP: GPL-3.0-or-later; changes to vold: Apache License 2.0; both in
  [recovery-patches/](recovery-patches/).
- Prebuilt Qualcomm and Xiaomi vendor files: not covered by either license.

If you reuse parts of this tree, keep the NOTICE file and credit the sources it lists.
