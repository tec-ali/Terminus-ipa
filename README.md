## Download
- Prebuilt IPA: https://loot-link.com/s?wJqIca6S

Compiled from source: https://github.com/Revealer-team/Terminus

# Terminus (kRW) compiled by tec-ali
<a href="https://ibb.co/FLPMykWc"><img src="https://i.ibb.co/XrwgKf46/Whats-App-Image-2026-12-26-at-14-01-43.jpg" alt="Whats-App-Image-2026-12-26-at-14-01-43" border="0"></a>

An Apple Neural Engine (ANE) **kernel read/write primitive** for iOS, for
**developers and security researchers**. Includes a demo that uses the
primitive for SpringBoard RemoteCall access (installs an animated overlay
that stays active after the demo exits).

> ⚠️ Kernel-level exploit. Can cause panics, boot loops or data loss.
> Only run on a device you own and can restore. Use at your own risk.

## Supported
- **iOS:** 27.0 – 27.2.1 (fixed by Apple in 27.3 beta 1; iOS 26.x and 18.x are not affected)
- **Devices:** tested on A13–A20 Pro (iPhone 11 → iPhone Duo).
  Support is tied to an exact device model + build, not just the iOS version:
  - Socket route: iPad mini (A17 Pro, `iPad16,1`) and iPhone SE 2 (`iPhone12,8`) on `24B156` — SE route still needs a hardware run
  - Demo routes: iPhone SE 2 on 27.2.1 (`24B156`), iPhone Duo on 27.1 (`24A94425`, `arm64e.x1`)
  - iPhone 18 Pro (`iPhone19,2` / `24A446`) runtime-validated
  - Other machine/build pairs fail before init.



## How it works
- **Bug:** up to 27.2.1 the HWX parser trusted the `PlanarMap` plane ID (`0x581`).
  Only 0–3 are valid, but the ID was used as a table index → out-of-bounds 32-bit
  writes. Apple's fix rejects IDs above 3.
- **Primitive:** redirects a `host_statistics64` cache for kernel reads, composes
  kernel writes, then restores the cache state.
- **Carrier:** `krw_init` sets up a Unix socket + a locked 16 KiB page with a
  synthetic `mbuf` header; each op copies ≤8 bytes at a caller-supplied kernel
  address (writes verified, public writes capped at 1 MiB).
- **KASLR:** resolver uses freed kernel-stack pages from a truncated LZFSE stream.




# socket-route targets:
xcodebuild ARCHS=arm64e
# self-test: runs a kernel read, an 8-byte write+restore, extra reads, and krw_deinit
./terminus --auto     # or: RUN TESTS
\`\`\`
A cold run downloads the exact kernelcache from Apple's firmware CDN via the
vendored libgrabkernel2 path; a bundled kernelcache can be used for offline runs.
If `Documents/bulk_session.open` survives a run, reboot before retrying.

## API
Public API: `sources/krw/krw.h` — `krw_init`, `krw_kreadbuf`, `krw_kwritebuf`, `krw_deinit`.
Device records live in `device_profiles/`, helpers in `tools/`.

## Credits
0xjohnny (ANE kernel exploit) · ecc521 (freed-page KASLR resolver) ·
forcequit (RemoteCall) · htrowii (ANE research) · weezerOSINT (team / Zword).
Also: libgrabkernel2 (Alfie CG), XPF & Dopamine (opa334), darksword-kexploit-fun
(wh1te4ever), libkrw (Siguza).