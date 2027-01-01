# Katito 1.2.2 release checks

**Android package** `com.katito.tv` · **Version code** `102002999`

The official APK uses one signer. Verify the APK using the Android SDK command `apksigner verify --verbose --print-certs Katito.apk`. Check that the signing certificate SHA-256 matches the following fingerprint.

```text
d8f91ebb3d0b4f5099ecc4ad9112ae61b3e9095c47b9cb89cadbd1a3f20a76bc
```

The APK SHA-256 for this release is `bdcfcd5ea16cedbe68203319174936faacc660276f7c3feba28e914d6b5b6332`. Both source archive hashes are also in [SHA256SUMS.txt](https://github.com/katito0720-lab/Katito-Releases/releases/download/v1.2.2/SHA256SUMS.txt).

## What was checked

- Reviewed the app’s update, extension loading, HTTP client, phone setup, sharing, backup and account configuration paths. The full release disables app-managed updates and downloaded plug-in execution. Android's package installation permissions are absent. Automatic Android backup and debugging are off.
- Removed permissive certificate retries in the reviewed networking paths, restricted shared files to cached subtitles and restricted the IPTV pairing page to a short-lived foreground session. Phone backup downloads have been removed.
- Updated nine Java library coordinates with matches in the [OSV Maven advisory database](https://google.github.io/osv.dev/data/). Rechecking the 374 resolved external coordinates found no exact matches in the listed affected versions. This check can miss ranges, unlisted builds, vendor components and recently published advisories.
- Verified the upstream ARM packages against the GitHub release hashes. All 42 native libraries for each architecture matched the corresponding upstream executable and loaded data sections. Checked the final Android package, alignment, v2 and v3 signatures, signer, architecture list and version.
- All 575 selected automated checks passed. These included 7 provider login tests using simulated responses, 536 sports checks and 32 playback, network, subtitle and updater checks. The sports parser comparison used recorded public ESPN data for the Premier League, La Liga, NBA and NFL. Channel availability and the match shown by a given provider are outside these tests.
- Windows Defender reported no threats in the final release folder, which contained the signed APK, two source archives and checksums.

## Limits and safe setup

The review found no clear evidence of a deliberate backdoor in the paths examined. No scan can prove the absence of malicious behavior. Several components come prebuilt. Their original source and build chains were not independently audited. This review did not cover every device, stream, provider, optional service or network interaction. On an NVIDIA Shield, the in-place update retained a configured TV guide, and the sign-in screen was accessible in settings. A separate test installation verified first-run navigation, the TV keyboard and empty-form validation. A successful new login with an actual subscription was not tested.

On a new device, use only a TV account issued for vpn.trxdnscloud.ru or line.trxdnscloud.ru. The sign-in check sends your login to those preconfigured providers, checks the account status before saving and refuses redirects. Existing 1.2.1 playlists stay on the device. Login data is kept in the app's provider store and can appear in exported backups. The app can offer a separate HTTP option if secure connections fail. That option persists for subsequent requests and playback. Your provider, online metadata services and any connected services you choose can receive network requests. Use trusted HTTPS providers. [HTTP traffic can expose credentials](https://developer.android.com/privacy-and-security/risks/cleartext-communications). Phone setup uses local HTTP. Use it only on trusted private networks. Never share pairing URLs, provider details, crash reports or backups publicly. Review any file before sending it to someone.

Only grant optional permissions for features you use. Microphone access is for voice functions. Broad file access can be requested for recording and external storage. VPN setup requires Android approval. Future updates require manual installation from this repository. Check that the signer matches before installing.
