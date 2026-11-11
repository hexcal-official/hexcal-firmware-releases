# Hexcal firmware releases

Signed firmware images and update manifests for Hexcal devices.

Each release carries, for every device target (`rgb`, `bridge`, `lamp_app`), a `manifest-<target>.json`
and the image it describes. Devices fetch `manifest-<target>.json` over HTTPS, check the image's
SHA-256 and signature, and only then install it. The Hexcal desktop app ships the same images.

This repository holds release artifacts only. No source code, credentials or private keys live here.
