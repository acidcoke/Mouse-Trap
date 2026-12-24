# Mouse Trap

[![license](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![build](https://img.shields.io/github/actions/workflow/status/acidcoke/Mouse-Trap/apk.yml?label=build)](https://github.com/acidcoke/Mouse-Trap/actions/workflows/apk.yml)
[![release](https://img.shields.io/github/v/release/acidcoke/Mouse-Trap)](https://github.com/acidcoke/Mouse-Trap/releases)

**Mouse Trap** turns any Android device into a Bluetooth (Classic) HID keyboard, mouse, and trackpad designed for all platforms that accept generic Bluetooth input.

It is a fork of [jqssun's Bluetooth Remote](https://github.com/jqssun/android-bt-remote), which is built on top of the original [BT Remote designed for Android TV](https://gitlab.com/Atharok/BtRemote), and adds a lower-latency, faster touchpad mouse (pointer acceleration, sub-pixel tracking, and merged Bluetooth reports).

Unlike network remote-control tools, this does not require a companion application on the target. The Android device presents itself as a generic Bluetooth Human Interface Device (HID) and sends HID-compliant keyboard reports, media controls, and mouse input directly over Bluetooth.

[Download the latest APK](https://github.com/acidcoke/Mouse-Trap/releases/latest)

<video loop src='https://github.com/user-attachments/assets/9bddf132-a861-4693-b408-2539646b7e8b' alt="demo" width="1200" style="display: block; margin: auto;"></video>

## Compatibility

- HID device (controller): Android 9.0+ with Bluetooth
- HID host (target): 
    - Android 4 and later
    - Android TV, Google TV, and Fire OS
    - ChromeOS
    - iOS 13 (iPadOS 13) and later
    - iOS 4 and later (keyboard only)
    - tvOS 9.2 and later
    - Mac OS X 10.3 and later
    - Linux kernel 2.6 and later
    - SteamOS
    - Windows XP Service Pack 2 and later

## Trapping a mouse and keyboard

The mouse trap runs as an Android accessibility service, so it works on top of every app. Turn on **Mouse Trap** in the phone's accessibility settings. If Android refuses this for an APK you installed yourself, open the app's info page first and choose *Allow restricted settings* in its menu (Android 13 and later).

- **Trapped** (press the trap key, Ctrl by default): the mouse and keyboard attached to the phone control the connected device. This ends when the device disconnects or the phone locks.
- **Not trapped**: the mouse moves the app's own pointer on the phone, a circle with a dot. Left click taps, right click presses and holds, the wheel swipes, and the middle button goes to the home screen. The on-screen keyboard may not work in this mode; the pointer can be turned off in the app.
- **Screen off**: Android wakes the phone as soon as the mouse moves, and an app can't prevent that. The service covers the screen in black meanwhile and turns it off again once the mouse rests. A click, a key, a touch or the power button uncovers it. So does a call or alarm, even while the phone is muted. The cover may hide an always-on display.

The service sees the key presses of attached keyboards while it is on. It doesn't store them or read the content of the screen, and sends them only to the connected device while trapped. It checks new notifications only for being a call or an alarm.

## Implementation

**Mouse Trap** registers with Android's `BluetoothHidDevice` profile and sends HID reports for keyboard, mouse, and remote control actions. This build uses the upstream project as a submodule in [`src`](src) with additional modifications in [`patches`](patches).

```shell
git submodule update --init --recursive
./build.sh
cd src
./gradlew assembleDefaultDebug
```

Check out the [CI](.github/workflows/apk.yml) for more details on reproducible builds.

## Credits

- [Atharok](https://gitlab.com/Atharok/BtRemote) for the original BT Remote
- [jqssun](https://github.com/jqssun/android-bt-remote) for the cross-platform Bluetooth Remote this is forked from
