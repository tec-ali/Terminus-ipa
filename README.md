<div align="center">

# Terminus (kRW)

### Compiled from source by tec-ali

<img src="https://i.ibb.co/XrwgKf46/Whats-App-Image-2026-12-26-at-14-01-43.jpg" width="300" alt="Terminus Preview">

**Apple Neural Engine Security Research**

[iOS](https://developer.apple.com/ios/) •
[Source Code](https://github.com/Revealer-team/Terminus)

</div>

---

## Overview

Terminus is an Apple Neural Engine (ANE) kernel read/write
research project for iOS, intended for developers and
security researchers.

Includes a SpringBoard RemoteCall demonstration featuring
an animated overlay that remains active after the demo exits.

> [!WARNING]
> Kernel-level research can cause kernel panics,
> boot loops or permanent data loss.
> Only use devices you own and can restore.

## Reported Compatibility

| Category | Details |
|----------|---------|
| iOS | 27.0 – 27.2.1 |
| Chipsets | A13 – A20 Pro |
| Reported fix | iOS 27.3 Beta 1 |
| Reported unaffected | iOS 26.x and 18.x |

Compatibility depends on the exact device model and OS build.

## Research Overview

The project investigates a bounds-checking vulnerability
in the Apple Neural Engine parser and its implications
for kernel memory security.

## Source Code

Originally developed by Revealer Team.

https://github.com/Revealer-team/Terminus

## Credits

| Developer | Contribution |
|-----------|--------------|
| tec-ali | Compilation |
| 0xjohnny | ANE kernel exploit |
| ecc521 | KASLR research |
| forcequit | RemoteCall |
| htrowii | ANE research |
| weezerOSINT | Team / Zword |
| Alfie CG | libgrabkernel2 |
| opa334 | XPF & Dopamine |
| wh1te4ever | darksword-kexploit-fun |
| Siguza | libkrw |

---

<div align="center">

**Compiled with ❤️ by tec-ali**

[Website](https://tecali.de)

</div>
