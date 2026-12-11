# Modbus Analyzer — Made by Asif Sial

Flutter Android source project for a generic Modbus RTU / Modbus TCP diagnostic tool.

## Included in this source revision

- USB serial / RS485 connection through Android USB OTG (`usb_serial_next`)
- TCP socket connection with selectable Modbus TCP (MBAP) or RTU-over-TCP framing
- Live TX and RX HEX frame events, plus ERROR events for protocol/timeout failures
- Function 01 Read Coils
- Function 02 Read Discrete Inputs
- Function 03 Read Holding Registers
- Function 04 Read Input Registers
- Function 05 Write Single Coil
- Function 06 Write Single Register
- Function 15 Write Multiple Coils
- Function 16 Write Multiple Registers
- Separate generic monitor pages for listed analyzer/inverter profile entries
- CRC16 validation for RTU and RTU-over-TCP responses
- Request timeout setting and simple 2-second polling for read requests
- App-wide footer: **Made by Asif Sial**

## Important engineering limits

This is a generic Modbus client, not a magic auto-decoder for every inverter or analyzer. Modbus standard functions are shared, but each manufacturer/model has its own register map, scaling, signedness, word order, and measurement units. The Device Profiles page currently contains navigation placeholders; verified vendor register maps and per-device electrical dashboards still need the exact model manuals.

The current UI includes generic register/coil read/write and polling. Each listed analyzer/inverter profile opens a separate page, but these pages still use the universal tester rather than a verified manufacturer register map. It does not yet include: register-map editor/import, CSV export, persistent session history, configurable polling interval, multi-device simultaneous polling, automatic baud/slave scanning, custom function-code editor, or fully decoded vendor-specific electrical dashboards.

**Write operations can alter equipment settings.** Do not write to an unknown register. Confirm the exact device manual, address base, data format, scaling, and write permissions before using FC05/06/15/16.

## Create the Android platform folder

This ZIP contains the Flutter `lib/` source and package configuration. The original uploaded project did not contain Flutter's generated `android/` platform folder. On a computer with Flutter installed, open a terminal in this folder and run:

```bash
flutter create --platforms=android --org com.asifsial.modbus .
flutter pub get
```

Then verify `android/app/src/main/AndroidManifest.xml` contains:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-feature android:name="android.hardware.usb.host" android:required="false" />
```

Keep the generated Flutter activity and application entries in the manifest.

## Build and run

```bash
flutter analyze
flutter test
flutter run
```

Build a release APK:

```bash
flutter build apk --release
```

Windows users can run `tooling\\build_release_apk.bat`; Linux/macOS users can run `bash tooling/build_release_apk.sh`.

APK output:

`build/app/outputs/flutter-apk/app-release.apk`

After Android scaffolding is generated, set the Android application label in `android/app/src/main/AndroidManifest.xml` to `Modbus Analyzer` if Flutter's generated label is different.

## Hardware validation checklist

1. Use an Android phone with USB host/OTG support and a supported USB-to-RS485 serial adapter.
2. Confirm A/B polarity, common reference/ground where required, termination, and biasing.
3. Match baud rate, data bits, parity, and stop bits with the slave device.
4. Confirm the slave/unit ID and zero-based vs one-based register addressing from the manual.
5. Test reads against a known Modbus slave or a safe test register before attempting writes.
6. For gateways, confirm whether the gateway expects Modbus TCP (MBAP) or RTU-over-TCP and the correct port.
7. Test timeout, CRC errors, Modbus exception responses, and disconnect/reconnect behavior on real hardware.

## Project status

Source changes are prepared, but this environment does not have Flutter/Dart SDK or Android SDK. Therefore this ZIP has **not** been compiled, `flutter analyze` has not been run, and no APK is included. Compile and hardware validation are required before field use.
