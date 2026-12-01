# WuWaROM

## Getting Started

WuWaROM uses [Git and Repo](https://source.android.com/docs/setup/download) to manage its source code.

Initialize the `lily` branch in an empty directory.

```bash
repo init -u https://github.com/WuWa-ROM/android_manifest.git -b lily --git-lfs
```

Sync the source tree.

```bash
repo sync
```

## Building the System

Load the build environment from the root of the source tree.

```bash
source build/envsetup.sh
```

With the device sources in place, select the build target. Replace `devicecodename` with your device's codename.

```bash
lunch wuwa_devicecodename cp2a userdebug
```

Build the ROM.

```bash
m wuwa
```
