### What is NOT included (and why)
- **Kernel source** — must come from Huawei's open source release or boot.img extraction. Not in vendor/system partitions.
- **vendor/bin executables** — read-only on this device, could not be extracted. will need to either extract these from a different firmware method or pull from a similar device (P Smart 2019 / marie).
- **vendor/firmware** — Wi-Fi (hi1102) and BT firmware blobs. Read-only
## Hardware Quick Reference

| Component | Details |
|-----------|---------|
| SoC | HiSilicon Kirin 710 |
| CPU | 4x Cortex-A73 + 4x Cortex-A53 |
| GPU | ARM Mali-G51 MP4 |
| Display | 720x1560 HD+ |
| RAM | 3/4GB |
| Storage | 64/128GB (eMMC) |
| Wi-Fi | HiSilicon Hi1102 (+ BCM43455 on some variants) |
| Bluetooth | Hi1102 integrated |
| NFC | Yes (on some variants) |
| IR Blaster | Yes (only in software) |
| Fingerprint | Side-mounted |
| Face unlock | Yes (software) |
| DRM | Widevine L1 + ClearKey |
| TEE | HiSilicon TrustZone (libteec @3.0) |
| Encryption | FBE (File-Based Encryption) |

All provided info, firmware files, and extracted binaries are intended solely for research, educational, and development purposes. All intellectual property rights, copyrights, and trademarks belong to their respective original owners. Redistribution of these materials for commercial gain is prohibited. By utilizing or modifying these files, you assume all risks and responsibility for any potential device damage or data loss.
