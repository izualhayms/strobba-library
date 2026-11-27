# Strobba fixture library

The fixture library used by the Strobba light-show app: every unit of the
[Open Fixture Library](https://github.com/OpenLightingProject/open-fixture-library) and
[QLC+](https://github.com/mcallegari/qlcplus), converted into Strobba's profile format.

This repository is written only by Strobba's weekly build. It holds two files:

- `library.json.gz`: the converted library.
- `manifest.json`: its version, size, SHA-256 and an Ed25519 signature.

The app downloads the manifest, checks the signature with the public key built into the app,
checks the file's size and checksum, then checks every field of the library before it uses it.
A file that was changed here by anyone else is refused by the app.

## Licenses

The library is derived from the two projects above and keeps their licenses: see `NOTICE.md`.
Each unit links to its source file.
