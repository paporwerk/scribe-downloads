# PAPORWERK Scribe downloads

Test installers of PAPORWERK Scribe for Windows and Android, and the small signed file Scribe reads when it checks for updates.

- `latest.json` and `latest.json.sig`: what the newest version is, signed. Scribe refuses anything that is not signed or was changed.
- `PAPORWERK-Scribe_*_x64-setup.exe`: the installers.
- `android.json` and `PAPORWERK-Scribe_android_*.apk`: the newest phone build. Android installs it only over a Scribe with the same signing key.

These are **test builds**, not a public release. The installers are not signed with a Windows certificate, so Windows may say the publisher is unknown.
