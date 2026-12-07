# BZZ-001 firmware releases

Signed firmware images for BZZ-001, a small screen for young children, and the update list the device reads.

**Install from the browser:** <https://georgeolaru.github.io/bzz-001-releases/>. Over USB-C, from Chrome or Edge
on a computer: the official firmware, or a file of your own.

Each [release](../../releases) carries two files:

- `petru_tv-r<n>.bin`: the app image, signed with RSA-3072 (ESP-IDF secure boot v2 signature format).
- `update.txt`: three lines the device reads: `release=`, `image=`, `size=`.

A device built as a release looks once a day, while it charges with its screen dark, at
`https://github.com/georgeolaru/bzz-001-releases/releases/latest/download/update.txt`.
It keeps a newer image only if it is signed by a key it trusts, restarts into it on trial, and goes back to its
previous firmware if the new one does not work.

What a device sends while it checks (your home's IP address to GitHub and to time servers; no device ID, nothing
about what is watched): [PRIVACY.md](PRIVACY.md).

## Keys

| Key | Fingerprint (`espsecure digest-sbv2-public-key`) |
|---|---|
| [release](keys/bzz-001-release.pub.pem) | `cdfb754857def8b0767759dca01ffd5ea7f5f35f944eb4a2e89605e409a3d995` |
| [spare](keys/bzz-001-spare.pub.pem), kept offline, for replacing the release key | `9824d397a520ced53a30ef687f80f028f9441f10e37183c069e123bbea90296a` |

Check an image yourself (ESP-IDF's `espsecure`):

```
espsecure verify-signature --version 2 --keyfile keys/bzz-001-release.pub.pem petru_tv-r<n>.bin
```

## Your own firmware

Nothing is locked: no secure boot, no flash encryption, no eFuse burned. A device flashed over USB runs any
image, and from then on trusts the key that image is signed with: a device running your own build takes updates
only from you. To go back, install the official firmware from the
[install page](https://georgeolaru.github.io/bzz-001-releases/); the device trusts our key again.

The install page is in [`docs/`](docs): ESP Web Tools 10.5.2 (Apache-2.0, unchanged, in `docs/vendor/`) and
one copy of each release in `docs/firmware/`, written by the release tool.

The firmware is licensed GPL-3.0.
