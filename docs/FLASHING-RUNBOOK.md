# DUO-DE flashing runbook: Surface Duo 2 (primary) and Surface Duo 1

Target release: **v2026.11.18** (Android 16, AOSP `android-16.0.0_r4`, GApps variant, `user` build).
Revised 2026-11-18 for that release; both published checksums below were re-verified against the
downloaded image on that date.
Written for a device coming from Microsoft's final stock firmware. Every command below was taken
from the project README, the maintainers' OTA notes (`tools/ota/README.md`) and the linked
discussions; nothing here is invented, but none of it has been run on your specific unit, so read
each step before you execute it.

Where Duo 1 differs, the step says so. If a step does not mention a model, it applies to both.

---

## 0. What you are about to do, in one paragraph

DUO-DE is a Generic System Image (GSI). You replace only the `system` partition. Microsoft's
bootloader, kernel, `vendor` and firmware stay exactly as they are, frozen at the last update
Microsoft shipped. Unlocking the bootloader wipes the device. The first DUO-DE boot wipes it again.
There is no automatic rollback: if an OTA produces a non-booting slot, recovery costs you your data.
Keep the stock recovery image on your computer before you touch anything.

---

## 1. Before you start

### 1.1 Firmware floor

| Model | Required | Recommended |
|---|---|---|
| Duo 2 | Any stock Android 12L build | Final firmware **2023.501.541** (Oct 8, 2024, October 2024 security bulletin) |
| Duo 1 | Any stock Android 12L build | The final Microsoft update for Duo 1 (Android 12L, 2023) |

Check: Settings, About, Build number. If older, run System update until it says there is nothing
more. **Do not flash from Android 11.** The ROM's hinge, touch-pen and display-topology code and the
partition-delete commands below assume the 12L vendor and partition layout.

The vendor security patch level you have at flash time is the one you keep forever. Take the last
update first.

### 1.2 Downloads (do these while the phone still works)

1. **Stock recovery image**, from https://support.microsoft.com/en-us/surface-recovery-image.
   It asks for the serial number (Settings, About, or on the SIM tray). Pick the model carefully; a
   user bricked a unit by mistyping it (discussion 51). Keep the `.zip` unmodified.
2. **Android platform-tools** version 34 or newer, from
   https://developer.android.com/tools/releases/platform-tools. Older `fastboot` cannot reach
   `fastbootd`, which the partition commands need. On Windows also install the Google USB driver.
3. **The DUO-DE image**:
   ```
   wget https://github.com/Archfx/duo-de/releases/download/v2026.11.18/aosp-arm64-ab-gapps-16.0-20261118.img.xz
   ```
   Verify before extracting. Expected values are in this repository's `config/ota.json`:
   ```
   sha256sum aosp-arm64-ab-gapps-16.0-20261118.img.xz
   # 7f0e8f2afdff78c1d605fdc10c0465eacc6a3e378740dbc909124997a8ac61ce
   xz -d -k aosp-arm64-ab-gapps-16.0-20261118.img.xz
   sha256sum aosp-arm64-ab-gapps-16.0-20261118.img
   # e122741b5b61b1e9ec84a6a481749f620fcc2c09570b888a0616327e9c7cd18c
   ```
   (Windows: 7-Zip extracts `.xz`; `certutil -hashfile <file> SHA256` prints the hash.)
   The vanilla (no Google apps) variant is `aosp-arm64-ab-vanilla-16.0-20261118.img.xz`; its hashes
   are in the same file.

### 1.3 On the phone

- Charge above 50 percent.
- **Back up.** Everything on the device will be erased twice. Google backup for app data; copy
  photos and downloads manually.
- Remove the SIM for the first boot (users in discussion 81 report cleaner IMS registration when
  the SIM is inserted after the Treble IMS settings are done).
- Settings, About, tap Build number seven times to enable Developer options.
- Developer options: turn on **OEM unlocking** and **USB debugging**.
  - If OEM unlocking is greyed out: the phone must have been online and signed in once. If it stays
    greyed out, stop. Carrier units have been reported this way and the project has no workaround.
- Connect to the computer, run `adb devices`, accept the RSA prompt on the phone, confirm the device
  shows as `device`.

---

## 2. Trial run without flashing (recommended)

Android 12L supports Dynamic System Updates (DSU): the GSI boots from a temporary slot stored on
`/data` while the stock system stays untouched. The maintainers recommend trying the image this way
first (release notes, Oct 23 and May 2025).

1. Install the DSU Sideloader app (open source, by VegaBobo:
   https://github.com/VegaBobo/DSU-Sideloader) on the stock system.
2. Give it the **extracted `.img`** (not the `.xz`). Choose a userdata size of 8 GB or more.
3. The app shows an `adb shell` command to run from the computer; run it, then confirm the
   notification on the phone. The phone reboots into DUO-DE.
4. Test what matters to you: both screens, hinge, touch on each screen, Wi-Fi, mobile data if you
   insert the SIM, Bluetooth, camera, fingerprint.
5. To return to stock: Settings shows a "Dynamic System" notification; choose discard, or reboot
   and the DSU is dropped on the next boot.

Limits of the trial: posture handling and the Treble app work, but OTA, the "Delete OTA" slot
mechanism and anything that writes to the real `system` partition are not representative.

---

## 3. Unlock the bootloader (once, wipes the device)

```
adb reboot bootloader
fastboot devices
fastboot flashing unlock
```
Confirm on the phone with the volume keys and power. The device wipes and reboots to stock setup.
Skip the setup wizard (or go through it quickly), re-enable Developer options and USB debugging,
and check `adb devices` again. The bootloader stays unlocked from here on; the boot warning screen
is normal.

---

## 4. Flash DUO-DE from stock 12L

Everything below runs in **fastbootd** (the userspace fastboot inside recovery), not the
bootloader's fastboot. `adb reboot fastboot` gets you there; the screen says "fastbootd".

```
adb reboot fastboot
fastboot getvar current-slot
```
Note the slot letter (`a` or `b`). Then free the super partition space the GSI needs:

```
fastboot delete-logical-partition system_ext
fastboot delete-logical-partition product
# If current-slot is a:
fastboot delete-logical-partition system_b
# If current-slot is b:
fastboot delete-logical-partition system_a
```
The README is explicit: read each command before you run it. Deleting the wrong slot is how
people brick these. If any later step fails with "Not enough space to resize partition", the
maintainers' fix (discussion 36) is to also delete `system_ext_a`, `system_ext_b`, `product_a`,
`product_b` and retry.

Flash and wipe:
```
fastboot flash system aosp-arm64-ab-gapps-16.0-20261118.img
fastboot -w
fastboot reboot
```
If `fastboot -w` errors on this device, skip it: the first boot will offer to wipe userdata itself.
Accept it. Do not try to keep stock data; it does not work.

First boot takes several minutes and may show the Microsoft logo for a long time. Only if it sits
there for more than 10 minutes, or returns to fastboot by itself, go to section 8.

### 4.1 Coming from an earlier DUO-DE (Android 14 or 15) instead

Do **not** OTA from A14 or A15 to A16; the A14 to A15 OTA bricked a Duo 1 (issue 76) and the Oct 17
notes require a manual flash for this transition. Back up, then:
```
adb reboot fastboot
fastboot flash system aosp-arm64-ab-gapps-16.0-20261118.img
fastboot -w
fastboot reboot
```
Partitions are already laid out from the earlier install, so no deletes are needed.

---

## 5. First boot and first settings

1. Finish the setup wizard. Sign in to Google if you want Play. **Reboot once** manually after setup
   (the README's step 5: the first-time configuration applies on the second boot).
2. Developer options (enable them again): turn on
   - Force activities to be resizable
   - Enable freeform windows
   - Enable non-resizable in multi-window

   then reboot again. These are what make floating windows work.
3. Settings, **DUO-DE Treble Settings** (the Treble app). The maintainers' recommended set
   (discussion 81):
   - Surface Duo: set the **default folded display** (Left or Right), and decide on
     **Disable hinge gap**. Duo 2 only: **Wireless pen charging** (leave off unless you own a Slim
     Pen; see 5.4).
   - IMS: install the Qualcomm IMS APK, enable **Request IMS network** and **Force the presence of
     4G calling setting**, then reboot. Play Protect may block the APK; pause it for the install.
   - Only after that, insert the SIM. Per SIM: pick the carrier APN, enable 4G calling and carrier
     video calling, set the preferred network type to include all types.
   - Camera: the Oct 2026 builds use the stock Surface Camera as the default camera, so the older
     advice to force Camera2 API or an alternate camera profile is no longer required. Try the
     camera first; only change those toggles if it fails.
4. Home screen: long-press the desktop, **Home settings**, enable **Allow home screen rotation**
   (needed for tent and ramp postures) and choose **Tablet Mode Floating Windows** /
   **Phone Mode Floating Windows** to taste.
5. Quick settings: edit the panel and add the **Active Screen** tile. It cycles Automatic, Left,
   Both, Right.
6. When asked which app should handle system updates, choose **PHH Treble Updater, always**.
7. Peek notifications (new in v2026.11.18): after a clean flash with `fastboot -w` the posture
   service is granted notification-listener access automatically. If the Peek clock shows no
   notification icons, grant it by hand:
   ```
   adb shell cmd notification allow_listener com.thain.duo/.PeekNotificationListenerService
   ```
   The listener only reads each notification's app icon and a per-app count; it does not read
   content and has no network code. Peek can be switched off in the DUO-DE settings.

### 5.1 Known issues at v2026.11.18 you should expect

- Play Integrity fails even the Basic verdict (issue 254). Banking apps and Google Wallet tap-to-pay
  are unreliable or refused. There is no fix on the way.
- Only the right screen's light and proximity sensors are used (issue 298).
- SIM support is described as "spotty" by the maintainers; eSIM does not work. Outgoing calls
  dropping and SMS failing in both directions were reported on a Duo 2 with the Oct 28 build
  (issue 303, open, no fix; installing the IMS APK registered IMS but did not restore calls).
  Do not move your only SIM to this phone until you have tested calls and texts.
- Standby battery drain on the Duo 2 is still reported after a clean install (issue 130, reopened
  Nov 17). The maintainers say there is little more they can do for now.
- The ultrawide camera is not recognised on the Duo 2 (discussion 302); 1x and 2x work.
- Freeform window snapping (new) does not re-snap to the same target until the window is moved.
- The fingerprint HAL retry limit is new in this build; the maintainers ask for reports if a working
  sensor stops responding. Enrol a finger and test unlock after a reboot.
- System dialogs can land on the hinge.

### 5.2 Duo 1 specifics

- The camera app is uninstalled on every boot by a first-boot script and the AOSP camera is no
  longer in the image (fork issue 3, upstream issue 301). Until a fix ships, after each reboot:
  ```
  adb shell cmd package install-existing com.microsoft.surface.camera
  ```
- The camera lines above are still present in the v2026.11.18 image (`phh-on-data.sh` lines 50
  and 55), so the workaround is still needed. A separate test build,
  `v2026.11.09-test-surface-camera-fix`, exists for Duo 1 testers.
- Screen lock does not engage when closing a Duo 1 (issue 305, open).
- Play Store crashing the system on app install or update (issue 273) was fixed in v2026.10.28;
  do not use v2026.10.23 on a Duo 1.
- No pen charging options apply.
- Fingerprint is listed as "should work"; one reporter found the option missing on v2026.10.23.

### 5.3 Duo 2 specifics

- Touch lockup when moving away from the left screen and the 66 px touch dead zones were fixed in
  the Oct 17 build. If touch dies after a posture change, the Active Screen tile usually recovers it;
  so does the pen.
- Slim Pen inductive charging was reported broken on this build (Nov 3). The software path is
  intact (verified against the shipped image and Microsoft's kernel source); cause unknown.
- 90 Hz refresh is set by the Duo 2 overlay.

### 5.4 ADB after flashing

From v2026.11.18 the build is `user`, not `userdebug` (`build.sh` now lunches `-bp2a-user`).
Verified in the shipped image: `/system/build.prop` carries `ro.build.type=user`,
`ro.build.tags=release-keys`, `ro.debuggable=0`, `ro.secure=1` and `ro.adb.secure=1`. ADB host
authorization is therefore set at build time, and the `rw-system.sh` boot script still sets the
same values at runtime as a second layer. Consequences: `adb root` is not available, and USB
debugging has to be enabled in Developer options before `adb` works at all. Confirm once:
```
adb shell getprop ro.adb.secure     # expect 1
```
If it prints nothing or 0, treat USB debugging as unauthenticated and keep it switched off except
when you are using it. See fork issue 1.

---

## 6. OTA updates afterwards

- The Treble updater polls `https://raw.githubusercontent.com/Archfx/duo-de/main-16/config/ota.json`
  and offers an update when the JSON `date` is newer than the installed build date and a variant
  with your exact flavour (`treble_arm64_bgN` for GApps, `treble_arm64_bvN` for vanilla) is listed.
- Since v2026.10.23 the updater verifies the SHA-256 of the download and of the written image before
  switching slots. Earlier updaters do not, so the first OTA *from* an older build is unverified.
  (In v2026.11.18 this check moved from a duo-de patch into the Treble app repository itself; the
  behaviour is unchanged.)
- It needs about **4.5 GB free** on `/data`. The new system is written to a slot image under
  `/data/gsi/phh`; the originally flashed `system` partition is never modified.
- There is **no rollback**. If the new slot does not boot, see section 8.1.
- **Back up before every OTA.** Release notes have required data wipes in the past.
- "Delete OTA files" in the updater menu drops the OTA slot and boots the flashed image again;
  apps installed since the OTA may need reinstalling.

---

## 7. Verification checklist (copy the output into a note)

```
adb shell getprop ro.hardware                 # surfaceduo2 or surfaceduo
adb shell getprop ro.build.display.id         # BP4A.251205.006
adb shell getprop ro.build.type               # user
adb shell getprop ro.build.version.incremental  # 261118
adb shell getprop ro.system.build.date.utc    # 1794927546 for v2026.11.18
adb shell getprop ro.build.version.security_patch
adb shell getprop ro.vendor.build.security_patch
adb shell getprop ro.adb.secure               # expect 1 (see 5.4)
adb shell getprop ro.system.ota.json_url
adb shell pm list packages | grep -i "thain.duo\|surface.camera\|me.phh"
adb shell df -h /data
```

---

## 8. Recovery paths

### 8.1 An OTA produced a slot that does not boot

Symptom: after the updater's reboot the device sits on the logo, then drops into the bootloader by
itself (about 35 seconds in the maintainers' test). It does not go back to the old system on its
own. Two ways out; **both lose user data**:

Option A, keep the flashed system, drop the OTA pointer:
```
fastboot reboot fastboot
fastboot erase metadata
fastboot reboot
```
The pointer to the OTA slot lives in `/metadata/phh/img`; erasing `metadata` also erases the keys
that encrypt `/data`, so the phone asks for a factory reset on the next boot.

Option B, reflash the system image:
```
fastboot reboot fastboot
fastboot -S 128M flash system aosp-arm64-ab-gapps-16.0-20261118.img
fastboot -w
fastboot reboot
```
`fastboot gsi wipe` does **not** help here; this OTA is not a standard DSU install.

### 8.2 Back to stock Android 12L

Tested by the maintainers on a Duo 2 (README, discussion 51). You lose all data.

```
adb reboot fastboot
fastboot delete-logical-partition system_ext_a
fastboot delete-logical-partition system_ext_b
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product_b
fastboot delete-logical-partition system_b
fastboot delete-logical-partition system_a
fastboot reboot recovery
```
In recovery, use the volume keys to choose **Apply update from ADB**, then:
```
adb sideload <path to the Microsoft recovery zip>
```
Then **Wipe data / factory reset** in the recovery menu, and reboot.

One pass is often not enough; users report a boot loop that clears after two or three sideloads.
To get back into recovery from a loop: hold Power, and as soon as the phone vibrates hold Volume
Down; choose Recovery Mode; at the "No command" robot, hold Power and press Volume Up once.

Afterwards, if you want the bootloader locked again (discussion 51, Feb 2025 report): factory
reset, set the phone up with a working SIM, enable USB debugging, `adb reboot bootloader`,
`fastboot flashing lock`, confirm on screen, set up again, then turn OEM unlocking off. Locking
with a non-stock image installed will not boot.

### 8.3 The device shows up only as "QUSB_BULK"

That is Qualcomm emergency download mode (issue 210, after a failed A15 update). It is beyond this
runbook; the WOA (Windows on Surface Duo) community has EDL tooling for these devices, and the
Microsoft recovery image does not apply from EDL. Stop and ask on the project's discussions before
doing anything else.

---

## 9. Where to report problems

- Hardware or GSI behaviour: https://github.com/Archfx/duo-de/issues (note the issue template
  wants `adb logcat -b all -d > my_issue.log`, and `adb pull /sys/fs/pstore` if the device does not
  boot).
- Flashing questions: https://github.com/Archfx/duo-de/discussions.
- Findings from the November 2026 code review of this project live on the `RmSnwBrdr/*` forks
  (duo-de issues 1 and 3; duoPosture 1 to 5; duoVendor 1; duoTreble 1 to 4) with proposed fixes
  on `fix/*` branches.

---

### Sources

Project README and `tools/ota/README.md`; releases v2026.10.17, v2026.10.23, v2026.10.28,
v2026.11.18 (image inspected 2026-11-18);
discussions 36, 51, 52, 54, 81; issues 66, 76, 130, 134, 135, 136, 172, 200, 210, 254, 273, 298, 301, 303, 305; discussion 302;
Microsoft Surface Duo 2 update history; Microsoft `surface-duo-oss-kernel.msm-5..4` branch
`surfaceduo2/11/2023.501.541` (`drivers/firmware/surface/pen_charger.c`).
