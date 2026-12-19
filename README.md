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
      "version_code": 107593,
      "version_name": "0.17.11-chain-test-106007-notifications",
      "bytes": 18750662,
      "sha256": "0ba67fb2e837afcb39b6b5edb1ace4a7dc7e8f8c648219d825c498a42d69d03a",
      "parts": [
        {
          "path": "builds/900000000000027-1/android/part-001",
          "bytes": 18750662,
          "sha256": "0ba67fb2e837afcb39b6b5edb1ace4a7dc7e8f8c648219d825c498a42d69d03a"
        }
      ],
      "changelog": [
        "Refresh P2P notification with peer count, mining state and wallet balance",
        "Incoming chat notifications with sender and conversation shortcut",
        "Confirmed incoming ECO notifications in background"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107593,
      "version_name": "0.17.11-chain-test-106007-notifications",
      "bytes": 18750662,
      "sha256": "0ba67fb2e837afcb39b6b5edb1ace4a7dc7e8f8c648219d825c498a42d69d03a",
      "parts": [
        {
          "path": "builds/900000000000027-1/android8plus/part-001",
          "bytes": 18750662,
          "sha256": "0ba67fb2e837afcb39b6b5edb1ace4a7dc7e8f8c648219d825c498a42d69d03a"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107593-0ba67fb2e837",
        "filename": "EasyMiner-testnet-107593.apk",
        "bytes": 18750662,
        "sha256": "0ba67fb2e837afcb39b6b5edb1ace4a7dc7e8f8c648219d825c498a42d69d03a"
      },
      "changelog": [
        "Refresh P2P notification with peer count, mining state and wallet balance",
        "Incoming chat notifications with sender and conversation shortcut",
        "Confirmed incoming ECO notifications in background"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
