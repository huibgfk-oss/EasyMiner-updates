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
      "version_code": 107592,
      "version_name": "0.17.11-chain-test-106006-updater-refinement",
      "bytes": 18750666,
      "sha256": "56f53bb48296ed21764f3861761a2cd62125f81b33f4ca4002f1b764c5adedf5",
      "parts": [
        {
          "path": "builds/900000000000026-1/android/part-001",
          "bytes": 18750666,
          "sha256": "56f53bb48296ed21764f3861761a2cd62125f81b33f4ca4002f1b764c5adedf5"
        }
      ],
      "changelog": [
        "Build-specific APK filenames with collision protection",
        "Compact Emerald update form",
        "Side-by-side installed and available build numbers",
        "VersionCode in technical details",
        "Clear disabled download button state",
        "Collapsible release notes"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107592,
      "version_name": "0.17.11-chain-test-106006-updater-refinement",
      "bytes": 18750666,
      "sha256": "56f53bb48296ed21764f3861761a2cd62125f81b33f4ca4002f1b764c5adedf5",
      "parts": [
        {
          "path": "builds/900000000000026-1/android8plus/part-001",
          "bytes": 18750666,
          "sha256": "56f53bb48296ed21764f3861761a2cd62125f81b33f4ca4002f1b764c5adedf5"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107592-56f53bb48296",
        "filename": "EasyMiner-testnet-107592.apk",
        "bytes": 18750666,
        "sha256": "56f53bb48296ed21764f3861761a2cd62125f81b33f4ca4002f1b764c5adedf5"
      },
      "changelog": [
        "Build-specific APK filenames with collision protection",
        "Compact Emerald update form",
        "Side-by-side installed and available build numbers",
        "VersionCode in technical details",
        "Clear disabled download button state",
        "Collapsible release notes"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
