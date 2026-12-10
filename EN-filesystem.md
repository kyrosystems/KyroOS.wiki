[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-filesystem) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/filesystem.md)

# Live filesystem

[KyroFS](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/kyrofs.c) builds the live root in memory. The [VFS](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/vfs.c) resolves names and dispatches operations to nodes. Rebooting loses changes. The [disk installer](https://github.com/kyrosystems/KyroOS/wiki/EN-installer) is a separate path.

| Location | Role |
|---|---|
| `/bin`, `/etc` | Programs and configuration imported from Limine |
| `/usr/local/bin`, `/usr/bin` | First two directories of the [default PATH](https://github.com/kyrosystems/KyroOS/wiki/EN-shell) |
| `/usr/local/sbin`, `/usr/sbin`, `/sbin` | Additional command search directories |
| `/etc/kpm`, `/var/lib/kpm`, `/var/cache/kpm` | Available manifests, installed records and temporary downloads |
| `/lib/modules`, `/dev/lkm` | Native module files and privileged loader control |
| `/tmp` | Temporary files with sticky-directory protection |

Normalized paths are limited to 255 bytes. Relative paths start at the calling process's working directory. The kernel handles dot components and rejects oversized paths. Regular RAM files support rename and resizing. Extending a file fills the gap with zeroes. An open file survives removal of its name until its final reference closes. See [I/O coverage](https://github.com/kyrosystems/KyroOS/wiki/POSIX).

## Installed system

[After installation](https://github.com/kyrosystems/KyroOS/wiki/EN-installer) KyroFS checkpoints changes on the second IDE partition. The [recovery code](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/kyrofs_root.inc) implements alternating banks, CRC checks and exclusions for volatile trees.
