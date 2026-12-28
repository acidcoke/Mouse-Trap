# Mouse Trap

[![license](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![build](https://img.shields.io/github/actions/workflow/status/acidcoke/Mouse-Trap/apk.yml?label=build)](https://github.com/acidcoke/Mouse-Trap/actions/workflows/apk.yml)
[![release](https://img.shields.io/github/v/release/acidcoke/Mouse-Trap)](https://github.com/acidcoke/Mouse-Trap/releases)

**Mouse Trap** turns any Android device into a Bluetooth Low Energy (BLE) HID keyboard, mouse, and trackpad designed for all platforms that accept generic Bluetooth input.

It is a fork of [jqssun's Bluetooth Remote](https://github.com/jqssun/android-bt-remote), which is built on top of the original [BT Remote designed for Android TV](https://gitlab.com/Atharok/BtRemote), and adds a lower-latency, faster touchpad mouse (pointer acceleration, sub-pixel tracking, and merged Bluetooth reports).

Unlike network remote-control tools, this does not require a companion application on the target. The Android device presents itself as a generic Bluetooth Human Interface Device (HID) and sends HID-compliant keyboard reports, media controls, and mouse input directly over Bluetooth.

[Download the latest APK](https://github.com/acidcoke/Mouse-Trap/releases/latest)

<video loop src='https://github.com/user-attachments/assets/9bddf132-a861-4693-b408-2539646b7e8b' alt="demo" width="1200" style="display: block; margin: auto;"></video>

## Compatibility

- HID device (controller): Android 14+ with Bluetooth Low Energy
- HID host (target): any device that supports Bluetooth Low Energy mice and keyboards (HID over GATT), such as current versions of Android, Android TV, ChromeOS, iOS, iPadOS, Linux, macOS, and Windows

## Trapping a mouse and keyboard

The mouse trap runs as an Android accessibility service, so it works on top of every app. Turn on **Mouse Trap** in the phone's accessibility settings. If Android refuses this for an APK you installed yourself, open the app's info page first and choose *Allow restricted settings* in its menu (Android 13 and later).

- **Trapped** (press the trap key, Ctrl by default): the mouse and keyboard attached to the phone control the connected device. With several devices connected, each press moves on to the next one, and after the last one back to the phone. The trap ends when no device is connected any more. It goes on while the phone is locked, so press the trap key before you type the password to unlock the phone, or it goes to the device.
- **Not trapped**: the mouse moves the app's own pointer on the phone, a circle with a dot. Left click taps, right click presses and holds, the wheel swipes, and the middle button goes to the home screen. A click on a text field opens the on-screen keyboard. The pointer can be turned off in the app.
- **Screen off**: Android wakes the phone as soon as the mouse moves, and an app can't prevent that. The app's pointer works on the lock screen too.

The service sees the key presses of attached keyboards while it is on. It doesn't store them, and sends them only to the connected device while trapped. It looks at the content of the screen only to notice text fields and the on-screen keyboard.

## Implementation

**Mouse Trap** acts as a BLE peripheral with the HID over GATT profile and sends HID reports for keyboard, mouse, and remote control actions. The host pairs with the phone from its own Bluetooth settings and reconnects by itself. This build uses the upstream project as a submodule in [`src`](src) with additional modifications in [`patches`](patches).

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
