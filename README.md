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
      "version_code": 107598,
      "version_name": "0.17.11-chain-test-106012-rollback-no-auto-chain-backup",
      "bytes": 18750682,
      "sha256": "7b2fdf670b81c6949a98d84ae5510daf70b05e27ef4967b769b45b48e76c6f3b",
      "parts": [
        {
          "path": "builds/900000000000034-1/android/part-001",
          "bytes": 18750682,
          "sha256": "7b2fdf670b81c6949a98d84ae5510daf70b05e27ef4967b769b45b48e76c6f3b"
        }
      ],
      "changelog": [
        "Based on 106010; automatic blockchain export disabled",
        "Manual blockchain backup and automatic wallet/profile backup retained",
        "Existing SQLite WAL and single writer retained",
        "Limit requested synchronization batches to eight blocks",
        "Pause QUIC application reads at high water and resume after queue drain"
      ]
    },
    "android8plus": {
      "schema": 1,
      "status": "success",
      "platform": "android8plus",
      "channel": "chain-test",
      "package": "net.easyminer.app.chaintest",
      "version_code": 107598,
      "version_name": "0.17.11-chain-test-106012-rollback-no-auto-chain-backup",
      "bytes": 18750682,
      "sha256": "7b2fdf670b81c6949a98d84ae5510daf70b05e27ef4967b769b45b48e76c6f3b",
      "parts": [
        {
          "path": "builds/900000000000034-1/android8plus/part-001",
          "bytes": 18750682,
          "sha256": "7b2fdf670b81c6949a98d84ae5510daf70b05e27ef4967b769b45b48e76c6f3b"
        }
      ],
      "direct_apk": {
        "tag": "android8plus-107598-7b2fdf670b81",
        "filename": "EasyMiner-testnet-107598.apk",
        "bytes": 18750682,
        "sha256": "7b2fdf670b81c6949a98d84ae5510daf70b05e27ef4967b769b45b48e76c6f3b"
      },
      "changelog": [
        "Based on 106010; automatic blockchain export disabled",
        "Manual blockchain backup and automatic wallet/profile backup retained",
        "Existing SQLite WAL and single writer retained",
        "Limit requested synchronization batches to eight blocks",
        "Pause QUIC application reads at high water and resume after queue drain"
      ]
    }
  },
  "network_notices": {
    "alg": "ES256",
    "payload": "eyJzY2hlbWEiOjEsImNoYW5uZWwiOiJjaGFpbi10ZXN0IiwicGFja2FnZSI6Im5ldC5lYXN5bWluZXIuYXBwLmNoYWludGVzdCIsInJldmlzaW9uIjoxLCJnZW5lcmF0ZWRfYXQiOjE3OTc4NTY0ODAsIm5vdGljZXMiOlt7ImlkIjoidGVzdC0xMDYwMjciLCJraW5kIjoid2hhdHNfbmV3IiwidGl0bGUiOiJXZWxjb21lIHRvIEVhc3lNaW5lciAxMDYwMjciLCJib2R5IjoiVGhlIG9mZmljaWFsIG5ldHdvcmsgbm90aWZpY2F0aW9uIHN5c3RlbSBpcyBub3cgYWN0aXZlLiIsInJlY29tbWVuZGF0aW9uIjoiIiwiYWN0aW9uIjoibm9uZSIsIm1pbl92ZXJzaW9uX2NvZGUiOjEwNzYxMywibWF4X3ZlcnNpb25fY29kZSI6MjA5OTk5OTk5OSwiaXNzdWVkX2F0IjoxNzk3ODU2NDgwLCJleHBpcmVzX2F0IjoxNzk3OTQyODgwfV19",
    "signature": "MEQCIH+XtKR4dVs+mlzn8b+POB4VzH7HF6I0rYyhsbBU1eN4AiBCybfoqIqlfs6x5VLFBHvnIKrxSy1jkZmxJTKWE25mKg=="
  }
}
```
<!-- EASYMINER_UPDATE_END -->
