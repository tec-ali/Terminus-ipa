<div align="center">

# Terminus (kRW)

### Compiled by tec-ali

![Platform](https://img.shields.io/badge/Platform-iOS-black?logo=apple)
![Research](https://img.shields.io/badge/Security-Research-blue)
![Build](https://img.shields.io/badge/Compiled_by-tec--ali-purple)

<a href="https://ibb.co/FLPMykWc">
<img src="https://i.ibb.co/XrwgKf46/Whats-App-Image-2026-12-26-at-14-01-43.jpg" width="320" alt="Terminus Preview">
</a>

**Apple Neural Engine Security Research**

[Original Source](https://github.com/Revealer-team/Terminus) • [Website](https://tecali.de)

</div>

---

## Overview

Terminus is an Apple Neural Engine (ANE) kernel read/write
research project for iOS, designed for developers and
security researchers.

Includes a SpringBoard RemoteCall demonstration featuring
an animated overlay that remains active after the demo exits.

> [!WARNING]
> Kernel-level exploits can cause kernel panics,
> boot loops or data loss.
> Only use a device you own and can restore.
> Use at your own risk.

## Reported Compatibility

| Category | Details |
|:---------|:--------|
| iOS | 27.0 – 27.2.1 |
| Processors | A13 – A20 Pro |
| Devices | iPhone 11 – iPhone Duo |
| Reported fix | iOS 27.3 Beta 1 |
| Reported unaffected | iOS 26.x and 18.x |

> [!IMPORTANT]
> Compatibility depends on the exact device model
> and operating system build.

## Research Overview

Terminus investigates a bounds-checking vulnerability
within the Apple Neural Engine parser and its implications
for kernel memory security.

The project explores kernel memory access, system
security mechanisms and SpringBoard interaction.

## Source Code

Compiled from the original source code by Revealer Team.

**Repository:** [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus)

## Credits

| Contributor | Contribution |
|:------------|:-------------|
| **tec-ali** | Compilation |
| 0xjohnny | ANE kernel exploit |
| ecc521 | KASLR resolver |
| forcequit | RemoteCall |
| htrowii | ANE research |
| weezerOSINT | Team / Zword |
| Alfie CG | libgrabkernel2 |
| opa334 | XPF & Dopamine |
| wh1te4ever | darksword-kexploit-fun |
| Siguza | libkrw |

---

<div align="center">

### Compiled by tec-ali

[🌐 tecali.de](https://tecali.de)

All credit for the original research goes to its respective authors.

</div>
