# My App — releases

Public release channel for the **My App** iOS app (Bundle ID `com.atrain.trainertracker`).
Only build artifacts and update metadata live here — no source code, no personal data, no certificates.

- Latest build: https://github.com/atraiin/trainer-tracker-releases/releases/latest/download/TrainerTracker.ipa
- AltStore source (all versions): https://raw.githubusercontent.com/atraiin/trainer-tracker-releases/main/altstore-source.json

## Versions (permanent links)

| Version | Build | Download | Size | SHA-256 |
|---|---|---|---|---|
| 0.9.0 | 11 | [TrainerTracker-0.9.0-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.9.0/TrainerTracker-0.9.0-unsigned.ipa) | 1 708 192 | `ca4913efe83c9c9704b312b54b75ede4561efd383d3497b1ca3ca91b966f92ae` |
| 0.8.1 | 10 | [TrainerTracker-0.8.1-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.8.1/TrainerTracker-0.8.1-unsigned.ipa) | 1 692 737 | `8a43584b311f020330ee0d9a5eb2c63c8efde267135d16b90deb172489c0fe59` |
| 0.8.0 | 9 | [TrainerTracker-0.8.0-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.8.0/TrainerTracker-0.8.0-unsigned.ipa) | 1 465 980 | `283b48f5402a04e7c1db2533d1a4299811fad2c839ce4e877e20a52f8f4ad59e` |
| 0.7.1 | 8 | [TrainerTracker-0.7.1-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.7.1/TrainerTracker-0.7.1-unsigned.ipa) | 1 252 752 | `ad868d03b11c54d81381eaebd52ab229aa14e6ea2d40c83904fabbd96596b6d7` |
| 0.7.0 | 7 | [TrainerTracker-0.7.0-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.7.0/TrainerTracker-0.7.0-unsigned.ipa) | 1 224 032 | `4f1b5eb69e14b102f3504983c6b17450ff2ebdd007fa9b274b0895d5c6c861f2` |
| 0.6.0 | 6 | [TrainerTracker-0.6.0-unsigned.ipa](https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.6.0/TrainerTracker-0.6.0-unsigned.ipa) | 990 766 | `47c4487827d5be4597007c157189a11452c7dbb4e67f9779b041cb1d9589c8fc` |

Every link above always points to that exact version's `.ipa` (it does not change when a newer release is published).
The AltStore source `altstore-source.json` lists the same versions, newest first; older versions can be installed from it too.

## Data compatibility

- 0.6.0 → 0.7.0 → 0.7.1 → 0.8.0 → 0.8.1 → 0.9.0: the database schema (SwiftData model layout) is unchanged. Data written by any of these versions opens in the others. Client pins and the text-size setting live outside the database.
- Before opening a database written by an earlier version, 0.7.1+ makes an automatic backup (`Documents/Backups/trainer-auto-backup-before-*.db`) and shows a note in the app.
- Older builds cannot read databases written after the schema changes in a later version (if the schema changes). The `altstore-source.json` entry and the release notes state when a release is not compatible with older builds.


- v0.9.1: https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.9.1/TrainerTracker-0.9.1-unsigned.ipa (sha256 `e8b712254dd9640494e934b11f6ce760ab890466d10a0db63dbe08e56a6c8036`)

- v0.9.2: https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.9.2/TrainerTracker-0.9.2-unsigned.ipa (sha256 `f2a6f34c1381f7ba4e7930aabb8b68bb5c034a3a84ef5e7850461ec47896edeb`)

- v0.9.3: https://github.com/atraiin/trainer-tracker-releases/releases/download/v0.9.3/TrainerTracker-0.9.3-unsigned.ipa (sha256 `87e8a86f0ae97607c7a6b1ec26050da8a7c58c25786bdcc86ebb026151a3fcb7`)
