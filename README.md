# Terminus

Terminus is an iOS security research project that investigates kernel memory access through the Apple Neural Engine. The repository includes a main Xcode project and a separate demo. The app displays the device identifier, iOS build, and the result of each test stage.

> **Research use only.** Kernel-level experiments can destabilize a device or cause data loss. Limit testing to dedicated devices you own or have explicit permission to assess. Keep personal data off test devices.

## Repository overview

| Path | Purpose |
| --- | --- |
| [Terminus.xcodeproj](Terminus.xcodeproj) | Main Xcode project |
| [demo/Demo.xcodeproj](demo/Demo.xcodeproj) | Separate demonstration project |
| [LICENSE.txt](LICENSE.txt) | License terms and attribution |

The source includes Objective-C, C, C++, and Swift. The source archive contains no prebuilt iPhone app or IPA.

## Reading a test result

Opening the app confirms that the interface launched. Kernel access is a separate result. Check the last completed stage before drawing conclusions from a log.

### Example of an unsupported target

| Field | Observed value |
| --- | --- |
| Device identifier | `iPhone16,1` |
| iOS build | `24A446` |
| Stage | 1 of 2 — Initialize |
| Status | `KRW_API FAIL status=-4` |
| Message | `unsupported exact target` |

In this session, Terminus rejected the device and build combination during initialization. The session ended before verification. **Kernel access remains unverified.** This result alone cannot establish whether the underlying vulnerability is present or patched.

## Reporting issues

For a compatibility report, include the project revision if known, device identifier, exact iOS build, last completed stage, and error message. Describe what you expected and what you observed.

Remove session IDs, serial numbers, account details, and personal file paths before sharing logs or screenshots. Report new security findings privately through the affected vendor’s security reporting channel.

## License

See [LICENSE.txt](LICENSE.txt) for the terms that apply to this project. Preserve the original license and attribution when sharing a modified copy.
