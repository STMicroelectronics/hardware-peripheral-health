# hardware-health #

This module contains the STMicroelectronics source code for the android.hardware.health service binary.
The STM32MPU reference devices pretend to be a device with a battery. For that purpose, a dummy-battery driver is available.

It is part of the STMicroelectronics delivery for Android.

## Description ##

This module implements android.hardware.health AIDL version 1.
Please see the Android delivery release notes for more details.

## Documentation ##

* The [release notes][] provide information on the release.
[release notes]: https://wiki.st.com/stm32mpu/wiki/Android-based_OpenSTDroid_ecosystem_release_note_-_v6.2.11

## Dependencies ##

This module can't be used alone. It is part of the STMicroelectronics delivery for Android.

```
PRODUCT_PACKAGES += \
    android.hardware.health-service.stm32mpu.emmc \
    android.hardware.health-service.stm32mpu_recovery.emmc
```

## Contents ##

This directory contains the sources and associated Android build files to generate the health binary.

## License ##

This module is distributed under the Apache License, Version 2.0 found in the [LICENSE](./LICENSE) file.
