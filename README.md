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
      "version_code": 107594,
      "version_name": "0.17.11-chain-test-106008-notification-energy",
      "bytes": 18750674,
      "sha256": "7e28c00f034a511da7c71758899cde67e2d69eee3bb55f23f2f4b1b14f446c0d",
      "parts": [
        {
          "path": "builds/900000000000028-1/android/part-001",
          "bytes": 18750674,
          "sha256": "7e28c00f034a511da7c71758899cde67e2d69eee3bb55f23f2f4b1b14f446c0d"
        }
      ],
      "changelog": [
        "Mining hashrate in P2P notification every five seconds",
        "Update availability notification",
        "Allow mining while charging setting; thermal safeguards retained"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107594,
      "version_name": "0.17.11-chain-test-106008-notification-energy",
      "bytes": 18750674,
      "sha256": "7e28c00f034a511da7c71758899cde67e2d69eee3bb55f23f2f4b1b14f446c0d",
      "parts": [
        {
          "path": "builds/900000000000028-1/android8plus/part-001",
          "bytes": 18750674,
          "sha256": "7e28c00f034a511da7c71758899cde67e2d69eee3bb55f23f2f4b1b14f446c0d"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107594-7e28c00f034a",
        "filename": "EasyMiner-testnet-107594.apk",
        "bytes": 18750674,
        "sha256": "7e28c00f034a511da7c71758899cde67e2d69eee3bb55f23f2f4b1b14f446c0d"
      },
      "changelog": [
        "Mining hashrate in P2P notification every five seconds",
        "Update availability notification",
        "Allow mining while charging setting; thermal safeguards retained"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
