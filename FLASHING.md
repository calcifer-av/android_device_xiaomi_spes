# MistOS 17.0 – Redmi Note 11 (spes/spesn) Flashing Guide

**Read first**
- The bootloader must be **unlocked**. **Never relock** it on a custom ROM: that bricks the phone.
- Firmware must be **V816.0.11.0** (Android 13 MIUI). If you are on it already, don't flash it again.
- Not sure? Check in fastboot: `fastboot getvar anti` (don't flash firmware with a lower anti-rollback value).
- Recovery errors like "failed to mount /system" during the first install are normal on Virtual A/B; ignore them.
- Install Android **platform-tools** (adb/fastboot) on your PC.

---

## Clean flash (from MIUI/HyperOS or another ROM)
1. Download the ROM zip, plus `boot.img`, `vendor_boot.img` and `dtbo.img` from the same release.
2. Reboot to the bootloader (Power + Vol Down) and flash:
   ```
   fastboot flash boot boot.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash dtbo dtbo.img
   fastboot reboot recovery
   ```
3. In MistOS recovery: **Factory reset → Format data/factory reset**. This erases everything; back up first.
4. Go back, then **Apply update → Apply from ADB**, and on the PC run:
   ```
   adb sideload MistOS-5.2-Stable-17.0-VANILLA-<date>-spes-UNOFFICIAL.zip
   ```
   If it says "Signature verification failed", choose **Yes** to continue.
5. **GApps (optional, vanilla builds only):** after the ROM finishes, go to **Advanced → Reboot to recovery**, then **Apply from ADB** and sideload a GApps package (MindTheGapps 17.0 arm64). Do this **before** the first boot.
6. **Reboot system now.** The first boot takes 3–5 minutes.

---

## Update to a new version (dirty flash)
0. Always back up important data first.
1. Reboot to recovery: `adb reboot recovery` (or Power + Vol Up).
2. **Apply update → Apply from ADB** → `adb sideload <new zip>`
3. If you use GApps: **Advanced → Reboot to recovery**, then sideload the **same** GApps package again.
4. Reboot. No wipe is needed. Your apps, data and SukiSU root are kept.

---

## Switch to another ROM
1. Flash that ROM's recovery or boot images, per its own guide.
2. Sideload the ROM (and GApps if vanilla).
3. **Format data.**
4. Reboot.

---

## Root (SukiSU Nova)
Root is **built into the kernel**; there's nothing to flash.
1. Install the **SukiSU Nova manager** APK: https://github.com/SukiSU-Nova/SukiSU-Nova/releases/latest
2. Open it. It should show "Working" with **Manual Hook**.
3. Grant root to apps from the **Superuser** tab. Modules (e.g. NoMount) go in the **Modules** tab.

## Droidspaces
The kernel has the namespace and cgroup support built in. Install Droidspaces from https://github.com/ravindu644 and follow its guide.

---

## Bug reports
Include a logcat (`adb logcat -b all -d > log.txt`) and say what you were doing. Reports without logs may be ignored.
