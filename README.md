# Device Guard

Device Guard is a Flutter helper library that helps you detect:

- Android emulators
- iOS simulators
- Rooted Android devices
- Jailbroken iOS devices

This allows your app to **prevent running on non-physical or compromised devices**, which is useful for security-sensitive apps such as banking, enterprise, or high-value apps.

---

## Features

- **Cross-platform**: Works on both Android and iOS.
- **Emulator detection**: Checks device fingerprints, CPU architecture, sensors, and network information.
- **Root/Jailbreak detection**: Detects common root/jailbreak indicators and writable system files.
- **Paranoid mode**: Optional extra checks for hardware integrity like accelerometer, carrier presence, and Secure Enclave on iOS.
- **Easy to integrate**: Single helper class with a simple API.

## Usage : 

import 'package:device_guard/device_guard.dart';
import 'dart:io';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  if (await DeviceSecurityHelper.isDeviceCompromised()) {
    // Exit app if emulator, rooted, or jailbroken
    exit(0);
  }

  runApp(MyApp());
}
