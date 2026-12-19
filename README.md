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
      "version_code": 107595,
      "version_name": "0.17.11-chain-test-106009-mining-recovery",
      "bytes": 18750666,
      "sha256": "0a4df45144ac2a098688cf1d8493eff0c8a25c31506f6069b77abeaf634ba6c2",
      "parts": [
        {
          "path": "builds/900000000000029-1/android/part-001",
          "bytes": 18750666,
          "sha256": "0a4df45144ac2a098688cf1d8493eff0c8a25c31506f6069b77abeaf634ba6c2"
        }
      ],
      "changelog": [
        "Candidate stage 1: bounded replay of verified pending transaction proofs",
        "Wallet RPC timeout increased to 10 seconds",
        "Unmatched RPC responses distinguished from peer mismatches",
        "DTS not activated; not for public release",
        "Verify self-certifying Android reward signers for known native blocks without requiring a direct connection",
        "Use locally accepted block metadata when signing reward confirmations"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107595,
      "version_name": "0.17.11-chain-test-106009-mining-recovery",
      "bytes": 18750666,
      "sha256": "0a4df45144ac2a098688cf1d8493eff0c8a25c31506f6069b77abeaf634ba6c2",
      "parts": [
        {
          "path": "builds/900000000000029-1/android8plus/part-001",
          "bytes": 18750666,
          "sha256": "0a4df45144ac2a098688cf1d8493eff0c8a25c31506f6069b77abeaf634ba6c2"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107595-0a4df45144ac",
        "filename": "EasyMiner-testnet-107595.apk",
        "bytes": 18750666,
        "sha256": "0a4df45144ac2a098688cf1d8493eff0c8a25c31506f6069b77abeaf634ba6c2"
      },
      "changelog": [
        "Candidate stage 1: bounded replay of verified pending transaction proofs",
        "Wallet RPC timeout increased to 10 seconds",
        "Unmatched RPC responses distinguished from peer mismatches",
        "DTS not activated; not for public release",
        "Verify self-certifying Android reward signers for known native blocks without requiring a direct connection",
        "Use locally accepted block metadata when signing reward confirmations"
      ]
    }
  }
}
```
<!-- EASYMINER_UPDATE_END -->
