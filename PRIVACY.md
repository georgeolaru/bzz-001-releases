# Privacy: what a BZZ-001 sends

A BZZ-001 has no account, no app login, no camera, no microphone and no analytics. What the child watches, when,
and for how long stays on the TV and its card. Nothing about it is sent anywhere.

## When the TV goes online

Only if its card holds a `wifi.txt` with a home network, and only while it **charges with the screen dark**.
It switches the radio on for at most 20 seconds, at most once an hour, then switches it off. While the screen
is on, the radio is off, except in the setup mode (below). Without `wifi.txt`, the TV never joins a network.

## What it contacts

| What for | Where | What that server sees |
|---|---|---|
| The time | `pool.ntp.org`, then `time.google.com` (or the server named by `ntp=` in `wifi.txt`) | your home's public IP address and a time request |
| Updates, at most once a day | `github.com/georgeolaru/bzz-001-releases` (GitHub, which may redirect the download to its own servers) | your home's public IP address, the time, and the user agent `BZZ-001`; nothing else: no serial number, no device ID, no firmware version |

The update check downloads a three-line list and, if there is a newer release, the firmware image. The TV sends
nothing back. GitHub's own privacy statement covers what GitHub does with its server logs; we see only the
download totals GitHub shows every repository owner, nothing per device. `update=off` in `wifi.txt` turns the check off; `update=https://…` points it
somewhere else.

Your home network's router sees the TV join like any other device: its hardware (MAC) address and a generic
name.

## The setup page

A parent opens the setup mode with a key chord; the TV then shows a QR code and opens its own Wi-Fi access
point, with a password, for the phone. The setup page runs there, between the TV and your phone. It does not go
through the internet, and nothing typed there leaves the TV.

## Firmware other than ours

A TV running someone else's firmware does what that firmware does. This page describes the official firmware,
whose source is GPL-3.0.
