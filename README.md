## Device Configuration for Xiaomi Redmi Note 11

The Xiaomi Redmi Note 11 (codenamed _"spes/spesn"_) is a mid range smartphone from Xiaomi.

Redmi Note 11 was announced and released in January/February 2022.

## Device specifications

 Device       | Xiaomi Redmi Note 11
 -----------: | :-------------------------------------------------- 
 CPU | Quad-Core 2.4 GHz Kryo 265 Gold & Quad-Core 1.9 GHz Kryo 265 Silver
Chipset | Qualcomm SM6225 Snapdragon 680
GPU | Adreno 610
Memory | 4/6 GB RAM
Shipped Android Version | 11.0
Storage | 64/128 GB (UFS 2.2)
Battery | Non-removable Li-Po 5000 mAh
Display | 1080 x 2400 pixels, 6.43 inches (~409 ppi pixel density)
Camera | Main 50 MP f/1.8, ultrawide lens, macro lens, depth lens, LED flash

## Device picture ![Redmi Note 11](https://i01.appmifile.com/v1/MI_18455B3E4DA706226CF7535A58E875F0267/pms_1666350199.33692514.png "Redmi Note 11")

## MistOS 17.0 (Android 17)

Maintained by **Aldrin Vega** ([@calcifer-av](https://github.com/calcifer-av)).

Kernel: 4.19 with SukiSU Nova (built-in root, manual hooks), NoMount and Droidspaces support.

### Local manifest

Sync [Project Mist OS](https://github.com/Project-Mist-OS/manifest) branch `17.0`, then save this as `.repo/local_manifests/spes.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- vanilla build: GMS not needed -->
  <remove-project path="vendor/gms" />

  <remote name="calcifer" fetch="https://github.com/calcifer-av" />

  <project path="device/xiaomi/spes"        name="android_device_xiaomi_spes"        remote="calcifer" revision="17.0" />
  <project path="vendor/xiaomi/spes"        name="android_vendor_xiaomi_spes"        remote="calcifer" revision="17.0" />
  <project path="hardware/xiaomi"           name="android_hardware_xiaomi"           remote="calcifer" revision="17.0" />
  <project path="kernel/xiaomi/spes"        name="android_kernel_xiaomi_spes"        remote="calcifer" revision="17.0-next" />
  <project path="packages/apps/XiaomiParts" name="android_packages_apps_XiaomiParts" remote="calcifer" revision="17.0" />
</manifest>
```

### Build

```bash
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc)
. build/envsetup.sh
mistify spes userdebug
mist b
```

### Install

See the [flashing guide](FLASHING.md). Downloads are on the [Releases](https://github.com/calcifer-av/android_device_xiaomi_spes/releases) page.

### Screenshots

| Home | Mistify | Mistify | System info |
|---|---|---|---|
| ![](screenshots/01-home-screen.png) | ![](screenshots/02-mistify.png) | ![](screenshots/03-mistify-2.png) | ![](screenshots/04-system-info.png) |

## Credits

- [Shaddowalker-26](https://github.com/Shaddowalker-26): device, vendor and hardware trees, XiaomiParts
- [Shaddowalker-26](https://github.com/Shaddowalker-26) and [knyplaygrnd](https://github.com/knyplaygrnd): kernel source
- [SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova): SukiSU Nova
- [Sa-Sajjad](https://github.com/Sa-Sajjad): NoMount and manual hooks
- [ravindu644](https://github.com/ravindu644): Droidspaces
- [Project Mist OS](https://github.com/Project-Mist-OS), [LineageOS](https://github.com/LineageOS) and AOSP
