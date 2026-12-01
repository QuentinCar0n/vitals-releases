# Vitals

A menu bar system monitor for macOS, with a disk cleaner.

![Vitals](images/release-hero.png)

CPU, GPU, memory, network, disk, battery and sensors, each with its own menu bar item and dropdown. The Cleaner finds what takes space in your home folder and moves what you pick to the Trash.

This repository holds the downloads only. Get the latest zip from [Releases](https://github.com/QuentinCar0n/vitals-releases/releases/latest).

## Install

Requires macOS 15 or later. Universal binary, tested on Apple silicon only.

1. Download `Vitals-<version>.zip` and unzip it.
2. Move `Vitals.app` to Applications.
3. The app is ad-hoc signed, not notarized. On first launch, go to System Settings > Privacy & Security and click Open Anyway, or run:

   ```
   xattr -dr com.apple.quarantine /Applications/Vitals.app
   ```

The Cleaner reads more folders with Full Disk Access (System Settings > Privacy & Security > Full Disk Access). Without it, protected folders are skipped and shown as such.

Changes per version are in [CHANGELOG.md](CHANGELOG.md). Privacy policy: [PRIVACY.md](PRIVACY.md). Support: [issues](https://github.com/QuentinCar0n/vitals-releases/issues).
