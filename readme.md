<div align="center">

<img src="assets/cx-detector-mark.png" alt="CX Detector emblem" width="132">

# CX DETECTOR

### ANDROID SECURITY · DEVICE INTEGRITY · ENVIRONMENT ANALYSIS

A focused inspection toolkit for examining Android device environments and surfacing security-relevant indicators.

<br>

<a href="https://developer.android.com/">
  <img src="https://img.shields.io/badge/Platform-Android-34A853?style=flat-square&logo=android&logoColor=white" alt="Android">
</a>
<a href="https://kotlinlang.org/">
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
</a>
<a href="https://source.android.com/docs/security">
  <img src="https://img.shields.io/badge/Focus-Device%20Security-263238?style=flat-square" alt="Device Security">
</a>

<br><br>

[Overview](#overview) · [Inspection Areas](#inspection-areas) · [Result States](#result-states) · [Technical Notes](#technical-notes)

</div>

---

## Overview

**CX Detector** is an Android device inspection application that organizes security-related checks into a single, readable assessment workflow.

It is designed to surface observable indicators associated with root environments, system configuration changes, runtime modification frameworks, and other device-environment anomalies. Findings are presented with clear status labels and supporting details so users can understand what was—and was not—checked.

> CX Detector reports inspection evidence. It does not claim to certify a device as completely secure.

## Inspection Areas

The application is organized around several inspection domains:

- **Root environment** — indicators associated with root management tools and privileged access.
- **System integrity** — selected system properties and configuration signals.
- **Boot state** — available bootloader and verified-boot indicators.
- **Runtime environment** — indicators associated with runtime modification or injection frameworks.
- **Device environment** — selected signs of custom, virtualized, or otherwise unusual environments.
- **Inspection availability** — whether a check could run and produce a meaningful result.

The exact checks available depend on the Android version, device implementation, application permissions, and native inspection methods.

## Result States

| State | Interpretation |
|:--|:--|
| **PASS** | The check completed and its targeted indicator was not observed. |
| **FOUND** | The check identified the targeted indicator. |
| **WARNING** | The result requires attention or cannot be interpreted conclusively. |
| **UNAVAILABLE** | The check could not be completed in the current environment. |

A `PASS` result is limited to the scope of that individual check. It is not a guarantee that the device is free from every security issue.

## Design Principles

- **Clarity** — findings are grouped and labelled consistently.
- **Context** — results should be interpreted with the check description and its limitations.
- **Practicality** — the interface prioritizes readable results over decorative scan effects.
- **Transparency** — unavailable or inconclusive checks are not presented as successful checks.

## Technical Notes

- **Target platform:** Android
- **Application language:** Kotlin
- **Application type:** Native Android
- **Inspection model:** Multi-category, indicator-based checks

Some security signals are restricted by Android sandboxing, OS version differences, OEM customization, or required privileges. CX Detector should report such limitations rather than infer results it cannot verify.

## Android Platform References

The following official Android resources provide background on platform security and application architecture:

- [Android Security Overview](https://source.android.com/docs/security/overview)
- [Android Security Features](https://source.android.com/docs/security/features)
- [Android Platform Architecture](https://developer.android.com/guide/platform)

<div align="center">
  <img src="https://developer.android.com/static/images/brand/android-head_flat.png" width="54" alt="Android robot">
  <br>
  <sub>Android robot reproduced from artwork created and shared by Google, used under the Creative Commons Attribution 3.0 License. Android is a trademark of Google LLC.</sub>
</div>

## Disclaimer

CX Detector is an independent project and is not affiliated with, endorsed by, or sponsored by Google LLC or the Android Open Source Project.

Detection output is based on observable indicators and the inspection methods available to the application. Results may be affected by device manufacturers, Android versions, system configuration, permissions, and security restrictions. No individual result should be treated as an absolute security certification.

---

<div align="center">

**CX DETECTOR**

*Inspect the environment. Understand the indicators.*

</div>
