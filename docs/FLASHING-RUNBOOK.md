# DUO-DE flashing runbook: Surface Duo 2 (primary) and Surface Duo 1

Target release: **v2026.11.25** (Android 16, AOSP `android-16.0.0_r4`, GApps variant, `user` build).
Revised 2026-11-30 for that release; both published checksums below were re-verified against the
downloaded image on that date. Run the pre-flight checks in section 1.0 before anything else.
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

### 1.0 Pre-flight: establish what state the phone is in

Do this first on every unit. It matters most for a second-hand phone, one that has been unlocked
or flashed before, or any phone whose software history you do not know for certain. This runbook
assumes Microsoft's final stock firmware. A GSI replaces only `system` and inherits everything
else, so an unexpected kernel, `vendor` or partition layout is inherited too, and nobody upstream
has tested such a combination.

**A. In Android** (USB debugging on):
```
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.type               # stock: user
adb shell getprop ro.build.tags               # stock: release-keys
adb shell getprop ro.build.version.release    # final stock: 12
adb shell getprop ro.build.version.incremental
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.vendor.build.security_patch   # Duo 2 final stock: 2024-10-01
adb shell getprop ro.boot.verifiedbootstate   # green = locked, orange = unlocked
adb shell getprop ro.boot.flash.locked        # 1 = locked, 0 = unlocked
adb shell getprop ro.boot.slot_suffix
adb shell dumpsys device_policy | grep -i -A2 "owner"
```
Settings, About, Build number should read **2023.501.541** on a Duo 2 on final stock firmware.

Accept the "Allow USB debugging?" prompt on the phone before the first command, or `adb` answers
`device unauthorized`. On Windows PowerShell there is no `grep` or `tee`; use these instead:
```
adb shell dumpsys device_policy | findstr /i "owner admin"
cmd /c "fastboot getvar all > duo2-getvar.txt 2>&1"
```
No management is present when the "Enabled Device Admins" list is empty and no line mentions a
Device Owner or Profile Owner.

**B. In the bootloader:**
```
adb reboot bootloader
fastboot getvar unlocked
fastboot getvar current-slot
fastboot getvar all 2>&1 | tee duo2-getvar.txt
fastboot oem device-info          # Qualcomm bootloaders; ignore if "unknown command"
fastboot reboot
```
In the saved output look at: `unlocked`, `secure`, any `critical` unlock line, and for **both**
slots `slot-successful`, `slot-unbootable` and `slot-retry-count`. Save the file. It is the only
record of the starting state.

**C. Decide:**

| What you found | What to do |
|---|---|
| `user`, `release-keys`, build 2023.501.541, locked | Standard path: sections 1.1 onward. |
| `user`, `release-keys`, build 2023.501.541, already unlocked | Skip section 3 (do not unlock again, do not relock). Everything else is unchanged. |
| Anything else: `userdebug` or `eng`, `test-keys` or `dev-keys`, another build number, Android 11 or 13, a vendor patch date other than 2024-10-01, or a slot marked unbootable | **Stop.** Return the phone to final stock firmware with Microsoft's recovery image, following Microsoft's own steps (link in section 1.2; the sideload part of section 8.2 is the same procedure, without the `delete-logical-partition` lines, which are for a phone that already runs DUO-DE). Then repeat A and B before continuing. |

Points to settle before going further, whatever the table says:

- **Prove the way back before you depend on it.** Download the recovery image now (section 1.2).
  It is the only supported restore path: Microsoft confirms there is no public factory image,
  fastboot image set or EDL package for the Duo 2. If you cannot get it, make your own backup
  first (section 8.4). On a phone with unknown history, sideloading the recovery image once
  *before* flashing DUO-DE is worth the extra wipe: it gives both slots and the `super` layout a
  known state and shows the restore works on this phone.
- **Recovery signature check.** Stock recovery verifies a sideloaded package against keys baked
  into the build it came from. A recovery from a test-keys build may reject Microsoft's
  release-keys package with a signature error. This is standard Android behaviour; it has not been
  tested on a Duo. If it happens, do not improvise: note the exact text on screen and stop.
- **Critical unlock.** If the bootloader reports critical partitions unlocked, bootloader and
  firmware partitions are writable. Flash nothing except `system`, and only from `fastbootd`.
- **Management and accounts.** If `dumpsys device_policy` shows a device or profile owner, or
  Settings lists a work profile or device admin app, remove it before wiping. Remove every Google
  and work account and the screen lock as well. Factory-reset protection survives `fastboot -w`,
  and an account you can no longer sign in to will lock you out of the GApps setup wizard.
- **Do not publish raw device data.** Property dumps, logs and `getvar all` output contain the
  serial number and other identifiers. Post only the lines a report needs.
- **Do not relock the bootloader** at any point while anything other than complete stock software
  is installed.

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

1. **Stock recovery image.** Open https://support.microsoft.com/en-us/surface-recovery-image (it
   redirects to Microsoft's "Creating and using a USB recovery drive for Surface" article). Scroll
   to **Download factory recovery files for your Surface device**, sign in with a personal
   Microsoft account, choose **Surface Duo 2** (or Surface Duo) and enter the serial number
   (Settings, About, or on the SIM tray). Pick the model carefully; a user bricked a unit by
   mistyping it (discussion 51). Keep the `.zip` unmodified.
   - Checked 2026-11-30: the link in Microsoft's own Duo article
     (`support.microsoft.com/en-us/surfacerecoveryimage`) returns 404. Use the address above.
   - The download tool was broken for Duo 2 for about a week in September 2025 (Microsoft Q&A
     5565034). If the product is missing or the download errors, try another browser, a personal
     rather than work account, and another network before concluding it is gone.
   - Expected SHA-256 of the Duo 2 `2023.501.541` zip, as recorded by the unofficial LineageOS
     port (one maintainer's value, not published by Microsoft):
     `8e695f5e7d4a88ee76d06d4457fd6f203f4c65f35aa0c3e0a87961e24ec5c302`.
     Check with `certutil -hashfile <file> SHA256` (Windows) or `sha256sum`.
   - **Do not delete or flash any partition until you hold either this file or the self-made
     backup from section 8.4.** Unlocking alone is reversible while the phone is still stock;
     deleting the stock partitions is not.
   - If you cannot get the file (the tool has been broken before, and may not offer an image
     for every unit), use section 8.4 instead.
   Microsoft's install steps: https://support.microsoft.com/en-us/surface/recover-surface-duo-if-it-won-t-start
2. **Android platform-tools** version 34 or newer, from
   https://developer.android.com/tools/releases/platform-tools. Older `fastboot` cannot reach
   `fastbootd`, which the partition commands need. On Windows also install the Google USB driver.
3. **The DUO-DE image**:
   ```
   wget https://github.com/Archfx/duo-de/releases/download/v2026.11.25/aosp-arm64-ab-gapps-16.0-20261125.img.xz
   ```
   Verify before extracting. Expected values are in this repository's `config/ota.json`:
   ```
   sha256sum aosp-arm64-ab-gapps-16.0-20261125.img.xz
   # 934bce4313b3c8a23d4a362d02703d4a1797dda26777bf4d8732ab5957442b3a
   xz -d -k aosp-arm64-ab-gapps-16.0-20261125.img.xz
   sha256sum aosp-arm64-ab-gapps-16.0-20261125.img
   # e7eba9f9f2355e8650d7c1e7388664347eb52da75013648e14f3ecdaeb015efc
   ```
   (Windows: 7-Zip extracts `.xz`; `certutil -hashfile <file> SHA256` prints the hash.)
   The vanilla (no Google apps) variant is `aosp-arm64-ab-vanilla-16.0-20261125.img.xz`; its hashes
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
people brick these.

**Check the names first** (reported upstream as issue 321). List what actually exists before
deleting anything:
```
fastboot getvar snapshot-update-status      # must be "none"; stop on anything else
fastboot getvar all 2>&1 | findstr /i "is-logical partition-size:system partition-size:product"
```
(`grep` instead of `findstr` on Linux or macOS.) On a Duo 2 that reached final firmware by OTA
(checked on one unit, 2026-11-30) the logical partitions are `system_b`, `system_ext_b`,
`product_b`, `vendor_b`, `odm_b` plus five `*_b-cow` leftovers from the last update, or the `_a`
equivalents. There is no `system_ext`, `product` or other-slot `system_a` on that layout. Android
12L `fastbootd` removes a partition only on an exact name match and answers "Partition deleted"
either way (`DeletePartitionHandler` in `fastboot/device/commands.cpp`), so the three commands
above do nothing there. That is harmless:

- The GSI ships `/system/system_ext/etc/init/config/skip_mount.cfg` listing `/product` and
  `/system_ext`, so first-stage init never mounts the stock copies whether they exist or not.
- Leaving them in place does **not** work for space, though. On that unit `super` had 5.2 GiB
  physically free, yet the flash failed with "Not enough space to resize partition": the stock
  partitions share a group with its own size cap (about half of `super`), and `system` cannot grow
  to the GSI's 3.8 GiB while stock `product` (3.8 GiB) is still in the group. The `-cow` leftovers
  sit in a separate group and are normal after a completed update.

So on that layout the deletes that matter are the **suffixed** names for the current slot, for
example on slot `b`:
```
fastboot delete-logical-partition product_b
fastboot delete-logical-partition system_ext_b
```
Confirm with the listing command above that both are gone before flashing. From this point stock
no longer boots until `super` is restored (section 8.2 or 8.4).

**Duo 1 layout** (checked on one unit with stock 2022.902.48, 2026-12-10): no `-cow` partitions,
`snapshot-update-status` is `none`, and **both** slots hold a full stock set (`system`,
`system_ext`, `product`, `vendor`, `odm` with `_a` and `_b`). The same two deletes for the current
slot were enough: on slot `b`, deleting `product_b` and `system_ext_b` let `system_b` grow from
1.2 to 4.07 GB and the flash succeeded. The other slot was left untouched as stock 12L. That does
not affect OTA: the DUO-DE updater does not use the bootloader's A/B slots or `super` at all. It
writes the new system to an image under `/data/gsi/phh` and boots it through a pointer in
`/metadata/phh/img` (section 6), so the stock partitions in the other slot are never needed or
touched.

Flash and wipe:
```
fastboot flash system aosp-arm64-ab-gapps-16.0-20261125.img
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
fastboot flash system aosp-arm64-ab-gapps-16.0-20261125.img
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
4. Home screen: nothing to set on v2026.11.25. Older guidance (discussion 81) said to enable
   **Allow home screen rotation** and the **Tablet / Phone Mode Floating Windows** toggles in Home
   settings. On this build neither is shown: Launcher3 hides the rotation toggle on tablet-sized
   displays because rotation is always allowed there (`SettingsActivity`, AOSP 16 r4), and the
   current Launcher3 patches read the floating-window preferences but add no switches for them
   (defaults: floating windows on while spanned, off on a single screen).
5. Quick settings: add the posture tile. In the tile editor it is listed under the app's name,
   **DUO-DE Posture Processor**; the label changes to **Active Screen** once it is in the panel.
   If it is hard to find, add it from the computer:
   ```
   adb shell cmd statusbar add-tile com.thain.duo/.PostureTileService
   ```
   Tapping it cycles Automatic and the manual left, right and both-screens modes.
6. When asked which app should handle system updates, choose **PHH Treble Updater, always**.
7. Peek notifications (since v2026.11.18): after a clean flash with `fastboot -w` the posture
   service is granted notification-listener access automatically. If the Peek clock shows no
   notification icons, grant it by hand:
   ```
   adb shell cmd notification allow_listener com.thain.duo/.PeekNotificationListenerService
   ```
   The listener only reads each notification's app icon and a per-app count; it does not read
   content and has no network code. Peek can be switched off in the DUO-DE settings.
8. Optional, Gboard (GApps build): Gboard opens in pen handwriting mode when you tap a text box, because
   the Duo's touch screen reports pen support. To get the traditional on-screen keyboard instead, open
   Gboard's settings and turn off **Write in text fields**. The setting can reset after a reinstall or a
   clean flash, and with it off, pen handwriting no longer turns into text (drawing with the pen is
   unaffected). Microsoft SwiftKey from the Play Store is another option, reported working on DUO-DE
   (upstream issue 99, discussion 106).

### 5.1 Known issues at v2026.11.25 you should expect

- Play Integrity fails even the Basic verdict (issue 254). Banking apps and Google Wallet tap-to-pay
  are unreliable or refused. There is no fix on the way.
- Only the right screen's light and proximity sensors are used (issue 298).
- SIM support is described as "spotty" by the maintainers; eSIM does not work. Outgoing calls
  dropping and SMS failing in both directions were reported on a Duo 2 with the Oct 28 build
  (issue 303, open, no fix; installing the IMS APK registered IMS but did not restore calls).
  Do not move your only SIM to this phone until you have tested calls and texts.
- **OTA is broken on every build before v2026.11.25** (issues 315 and 318: the updater reports "not
  enough storage" because SELinux blocks the update slot). The fix is in v2026.11.25 but only takes
  effect once that build is installed, so it has to be flashed by hand. See section 6.
- Fingerprint unlocking a **closed** Duo 2 (issue 310, open). On a clean install of v2026.11.25
  it was seen once, right after first setup, with **Touch to unlock anytime** shown as off. It
  could not be reproduced afterwards: with the setting cleared
  (`adb shell settings delete secure sfps_performant_auth_enabled_v2`, reboot) the system writes
  `0` by itself and the closed phone stays locked, and `ro.hardware` / `ro.boot.hardware` both
  read `surfaceduo2`. Treat the first sighting as unexplained. After setup, check once:
  `adb shell settings get secure sfps_performant_auth_enabled_v2` should print `0`, and a closed,
  locked phone should stay locked when the sensor is touched. If either is not the case, switch
  the toggle on and off again and report it on issue 310.
- Standby drain on the Duo 2: the cause (touch-pen HAL holding a wakelock) was fixed in v2026.11.19
  and the reporter confirmed about 1 percent per hour or less when closed (issues 306 and 130).
- The opt-in two-panel mode cannot be switched on in `user` builds: the documented `setprop` is
  refused (issue 311, open). A settings toggle is planned.
- One Duo 2 user reported a bootloop after flashing `system_a` directly on v2026.11.19 (issue 130
  comments). Flash `system` with no slot suffix from `fastbootd`, exactly as section 4 shows.
- The ultrawide camera is not recognised on the Duo 2 (discussion 302); 1x and 2x work.
- Freeform window snapping does not re-snap to the same target until the window is moved.
- Fingerprint handling was reworked twice in November (retry limit in v2026.11.18, Android 14-style
  handling restored in v2026.11.25). Enrol a finger and test unlock after a reboot.
- System dialogs can land on the hinge.

### 5.2 Duo 1 specifics

- Surface Camera opens but shows a dark preview and never takes a picture (upstream issue 301,
  open). Checked on a Duo 1 with v2026.11.25, 2026-12-10:
  - The camera hardware works: **Pixel Camera** and **Open Camera** from the Play Store both take
    photos and video. Use one of them until a fix ships.
  - Not the cause: the app is installed and all its permissions are granted by default. The
    `pm uninstall` lines for it in `phh-on-data.sh` never take effect, because that script runs at
    `early-boot`, before the package manager starts. (An earlier version of this runbook, and fork
    issue 3, said the app was uninstalled on every boot. That was wrong.)
  - The cause: the app waits for the pane layout from the clean-room `PaneManager` (patch 0013)
    before it opens the camera. On the Duo 1 it expects one pane when folded or three when spanned,
    but 0013 returns two, so it stops with `ArrayIndexOutOfBoundsException` and never opens the
    camera. Details and the expected format are in issue 301.
  - The `v2026.11.09-test-surface-camera-fix` test build only changed permissions and did not fix
    it (tester report in issue 301).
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

**Status at v2026.11.25:** OTA did not work on earlier builds (issue 315). A phone clean-flashed
with v2026.11.25 is the first that should be able to take the next OTA; that is untested until
the next release ships. If the updater fails, update by hand: `adb reboot fastboot`, then
`fastboot flash system <new image>`, then `fastboot reboot` (no wipe), as the release notes give.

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
adb shell getprop ro.build.version.incremental  # 261125
adb shell getprop ro.system.build.date.utc    # 1795531275 for v2026.11.25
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
fastboot -S 128M flash system aosp-arm64-ab-gapps-16.0-20261125.img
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

### 8.4 Your own stock backup, without Microsoft's recovery image

Use this in addition to Microsoft's recovery image, or instead of it when the image cannot be
downloaded. It copies the stock partitions off the phone before DUO-DE is flashed. The backup half
has been run successfully on a Duo 2 (2026-11-30) and a Duo 1 (2026-12-10). **The restore half
has not been run**; it is written down so that it exists before it is needed.

**Duo 1 differences.** Use the Duo 1 image instead:
https://github.com/WOA-Project/SurfaceDuo-Guides/raw/main/Files/surfaceduo1-headless.img
(SHA-256 of the copy used: `eb7508c64e11e39d2add028017116ef864c175797bae0c40dbc393404ceea94b`).
That recovery has no `/dev/block/by-name`; the names are under
`/dev/block/platform/soc/1d84000.ufshc/by-name/`. Replace `/dev/block/by-name/` with that path in
the commands below. List the layout first with
`adb shell 'cat /sys/class/block/sd*/uevent'` (DEVNAME and PARTNAME lines). On the unit checked,
`super`, `vbmeta_system_a` and `vbmeta_system_b` are on their own disk (`sdg1` to `sdg3`), `persist`
is on `sda`, and `sdb` to `sdf` are the firmware and modem disks as on the Duo 2. Sizes there:
`super` 15,032,385,536 bytes; `sde` 1,061,158,912; `persist` 33,554,432; `sdd` 29,360,128; `sdb` and
`sdc` 20,971,520 each; `sdf` 8,388,608; `vbmeta_system_a` 65,536; `vbmeta_system_b` 4,083,712.
About 16.2 GB in total.

It relies on the WOA-Project's headless recovery image for the Duo 2 (TWRP-based, root ADB),
started in memory with `fastboot boot`, which writes nothing to the phone:
https://github.com/WOA-Project/SurfaceDuo-Guides/raw/main/Files/surfaceduo2-headless.img
SHA-256 of the copy inspected for this runbook:
`d38809648d423b9700e1f2db7d810a9f406b2d0c08f47b9e9461617a5c317bef`. Keep this file next to the
backup; the restore needs it. Stock fastboot cannot read partitions back on a `user` build.

**Backup** (bootloader already unlocked, phone still stock, about 17 GB and 10 to 20 minutes):

1. Reach the bootloader (power off, hold Volume Down, press Power), then:
   ```
   fastboot boot surfaceduo2-headless.img
   adb devices                      # wait about a minute; expect "recovery"
   adb shell setenforce 0
   ```
   The phone shows a static message and no menu. On Windows the recovery may need the
   "Android ADB Interface" driver assigned in Device Manager.
2. Copy. `super` holds everything DUO-DE changes; the rest is insurance and per-device calibration.
   ```
   adb pull /dev/block/by-name/super super.img
   adb pull /dev/block/by-name/vbmeta_system_a vbmeta_system_a.img
   adb pull /dev/block/by-name/vbmeta_system_b vbmeta_system_b.img
   adb pull /dev/block/sde sde-firmware.img
   adb pull /dev/block/sdb sdb-xbl_a.img
   adb pull /dev/block/sdc sdc-xbl_b.img
   adb pull /dev/block/sdd sdd.img
   adb pull /dev/block/sdf sdf-modem-nv.img
   adb pull /dev/block/by-name/persist persist.img
   ```
   Sizes on a 256 GB Duo 2: `super` 15,032,385,536 bytes; `sde` 2,365,587,456; `sdf` and
   `persist` 33,554,432 each. Check the names first with `adb shell ls -al /dev/block/by-name/`.
3. Prove the copies are exact. Compare each pair; case does not matter.
   ```
   adb shell sha256sum /dev/block/by-name/super /dev/block/sde /dev/block/sdf /dev/block/by-name/persist
   ```
   ```
   Get-FileHash super.img, sde-firmware.img, sdf-modem-nv.img, persist.img      # PowerShell
   sha256sum super.img sde-firmware.img sdf-modem-nv.img persist.img            # Linux, macOS
   ```
   Write the four hashes into a text file beside the images.
4. Copy the folder to a second drive. Keep it private: it contains identifiers unique to the phone
   and Microsoft's firmware. Do not commit, upload or share it.

**Restore to stock** (untested; loses all data):

1. Reach the bootloader with the buttons. It lives outside `super` and DUO-DE never touches it, so
   it is available even when Android does not boot.
2. Start the same recovery image and write `super` back. On Windows run this from `cmd`, or through
   `cmd /c` as shown, never through a PowerShell pipe or redirect, which corrupts binary data:
   ```
   fastboot boot surfaceduo2-headless.img
   adb shell setenforce 0
   cmd /c "adb exec-in dd of=/dev/block/by-name/super bs=4M < super.img"
   ```
3. Verify before rebooting. The hash must equal the one recorded at backup time. If it does not,
   repeat step 2; do not reboot on a mismatch.
   ```
   adb shell sync
   adb shell sha256sum /dev/block/by-name/super
   ```
4. Wipe user data, which belongs to DUO-DE and is unreadable by stock, then boot:
   ```
   adb reboot bootloader
   fastboot -w
   fastboot reboot
   ```
   If `fastboot -w` is refused in the bootloader, run `fastboot reboot fastboot` first and repeat it
   there, or accept the factory-reset prompt stock Android shows on first boot.

Alternative for step 2, also untested: from the bootloader, `fastboot flash super super.img`.
`fastboot` splits a raw image this large into sparse chunks by itself. Prefer the `dd` route,
because its result can be hash-checked before the phone is rebooted.

Only `super` needs restoring to undo DUO-DE. Do not write the firmware, `sdf` or `persist` images
back unless that specific partition is known to be damaged, and never onto a different phone.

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
v2026.11.18, v2026.11.19, v2026.11.25 (image inspected 2026-11-30);
discussions 36, 51, 52, 54, 81; issues 66, 76, 130, 134, 135, 136, 172, 200, 210, 254, 273, 298, 301, 303, 305, 306, 310, 311,
315, 318, 321; discussions 36, 302; Microsoft "Recover Surface Duo if it won't start" and Microsoft Q&A
5816582 (no public factory image for Duo 2);
Microsoft Surface Duo 2 update history; Microsoft `surface-duo-oss-kernel.msm-5..4` branch
`surfaceduo2/11/2023.501.541` (`drivers/firmware/surface/pen_charger.c`).
