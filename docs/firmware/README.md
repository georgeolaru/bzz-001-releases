# The install page's firmware

Written by `tools/release/publish.sh` in the firmware repository: one folder per release (`r<n>/`: the
bootloader, the partition table, the empty update record, the signed app and an ESP Web Tools manifest), and
`latest.json`, which the page reads. The same signed app is attached to the GitHub release `r<n>`.
