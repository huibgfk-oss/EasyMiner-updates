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
      "version_code": 107597,
      "version_name": "0.17.11-chain-test-106011-final",
      "bytes": 18767038,
      "sha256": "ae0852061bec8fae9145dec617431fb867d7efe9cc8b097770acf46c0aef7d14",
      "parts": [
        {
          "path": "builds/900000000000032-1/android/part-001",
          "bytes": 18767038,
          "sha256": "ae0852061bec8fae9145dec617431fb867d7efe9cc8b097770acf46c0aef7d14"
        }
      ],
      "changelog": [
        "Batched proof synchronization",
        "Indexed blockchain hash lookup",
        "Compact INV and GET_DATA block relay",
        "QUIC backpressure and queue optimization",
        "Optimized SQLite blockchain storage",
        "Native SQLite database export",
        "Preserved adaptive synchronization limits",
        "Legacy peer compatibility"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107597,
      "version_name": "0.17.11-chain-test-106011-final",
      "bytes": 18767038,
      "sha256": "ae0852061bec8fae9145dec617431fb867d7efe9cc8b097770acf46c0aef7d14",
      "parts": [
        {
          "path": "builds/900000000000032-1/android8plus/part-001",
          "bytes": 18767038,
          "sha256": "ae0852061bec8fae9145dec617431fb867d7efe9cc8b097770acf46c0aef7d14"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107597-ae0852061bec",
        "filename": "EasyMiner-testnet-107597.apk",
        "bytes": 18767038,
        "sha256": "ae0852061bec8fae9145dec617431fb867d7efe9cc8b097770acf46c0aef7d14"
      },
      "changelog": [
        "Batched proof synchronization",
        "Indexed blockchain hash lookup",
        "Compact INV and GET_DATA block relay",
        "QUIC backpressure and queue optimization",
        "Optimized SQLite blockchain storage",
        "Native SQLite database export",
        "Preserved adaptive synchronization limits",
        "Legacy peer compatibility"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
