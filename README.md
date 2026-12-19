# EasyMiner updates

Public binary downloads. Application source code is maintained separately.

Channel: **chain-test**. GitHub build: **38902073001**, attempt **1**.

These are EasyMiner Test builds, not the stable application.
The data below is the machine-readable update manifest. Parts are immutable; verify each SHA256 and the reconstructed executable/APK before installation.

<!-- EASYMINER_UPDATE_BEGIN -->
```json
{
  "schema": 1,
  "channel": "chain-test",
  "platforms": {
    "windows": {
      "schema": 1,
      "status": "success",
      "platform": "windows",
      "channel": "chain-test",
      "version_code": 107544,
      "bytes": 59090944,
      "sha256": "5424da7391944364500f010e7660b899ef7f3d9dd2dceb281b6d4f7d68651dc5",
      "parts": [
        {
          "path": "builds/48078979835-1/windows/part-001",
          "bytes": 59090944,
          "sha256": "5424da7391944364500f010e7660b899ef7f3d9dd2dceb281b6d4f7d68651dc5"
        }
      ],
      "version_name": "0.17.11-chain-test-105957-official-onedir",
      "package": ""
    },
    "android": {
      "schema": 1,
      "status": "success",
      "platform": "android",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107596,
      "version_name": "0.17.11-chain-test-106010-blockchain-storage-logging-stability",
      "bytes": 18750686,
      "sha256": "e187a06d75f9ad4e907097588e69c87e27935a24c91395275f8bf9c46115dda3",
      "parts": [
        {
          "path": "builds/900000000000030-1/android/part-001",
          "bytes": 18750686,
          "sha256": "e187a06d75f9ad4e907097588e69c87e27935a24c91395275f8bf9c46115dda3"
        }
      ],
      "changelog": [
        "SQLite storage, rollback, single writer and WAL stability",
        "Bounded rotating logs and verified streaming diagnostic ZIP",
        "Signed ECO reward recovery and bounded QUIC blockchain synchronization",
        "Stage 7: recovery sync guard, gzip diagnostics, v3 interoperability and payload accounting",
        "DTS remains disabled; Android build and device validation required"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107596,
      "version_name": "0.17.11-chain-test-106010-blockchain-storage-logging-stability",
      "bytes": 18750686,
      "sha256": "e187a06d75f9ad4e907097588e69c87e27935a24c91395275f8bf9c46115dda3",
      "parts": [
        {
          "path": "builds/900000000000030-1/android8plus/part-001",
          "bytes": 18750686,
          "sha256": "e187a06d75f9ad4e907097588e69c87e27935a24c91395275f8bf9c46115dda3"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107596-e187a06d75f9",
        "filename": "EasyMiner-testnet-107596.apk",
        "bytes": 18750686,
        "sha256": "e187a06d75f9ad4e907097588e69c87e27935a24c91395275f8bf9c46115dda3"
      },
      "changelog": [
        "SQLite storage, rollback, single writer and WAL stability",
        "Bounded rotating logs and verified streaming diagnostic ZIP",
        "Signed ECO reward recovery and bounded QUIC blockchain synchronization",
        "Stage 7: recovery sync guard, gzip diagnostics, v3 interoperability and payload accounting",
        "DTS remains disabled; Android build and device validation required"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
