# DOSBox for iOS

This is a DOS emulator for iOS and iPadOS, allowing you to run classic MS-DOS games and programs on your Apple devices. 

This repository is a customized fork of [nturley3/ndos](https://github.com/nturley3/ndos), which itself is based on the original iDOS/DOSPad project but updated to use the latest code from the DOSBox SVN source tree.

## Customizations
This specific fork (`dosbox-ios`) includes the following local modifications:
* **Unique App Identifiers:** Configured with custom bundle identifiers to allow deployment and signing on physical, non-jailbroken iOS devices.
* **Performance Tuning:** Pre-configured `dospad.cfg` optimized for demanding 3D DOS games (like DOOM 2), enabling `xms`, `ems`, `umb`, `dpmi`, and `max` CPU cycles.
* **Compatibility Fixes:** Resolved legacy Xcode build warnings for modern deployment targets.

## Original nDOS Features
* Merged with recent DOSBox SVN source revisions
* Code updated to utilize non-deprecated iOS functions and methods
* UI tweaks for improved touch experiences
* IMGMAKE patch allowing creation of floppy and hard disk images within DOSBox
* Support for up to 383MB of max memory
* Apple Pencil gesture support

## Acknowledgements
* Thanks to the **DOSBox team** for creating a great platform to relive DOS gaming memories. More information can be found at the [DOSBox Project Page](https://www.dosbox.com/).
* Thanks to **@litchiedev (iDOS)** for building the foundational version of DOSBox that works on iOS/iPadOS. 
* Thanks to **@nturley3 (nDOS)** for maintaining the modern port and Apple Silicon architecture updates.
