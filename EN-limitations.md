[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/limitations.md)

# Current limits

| Area | Tested or available | Still needed |
|---|---|---|
| Boot | QEMU x86-64, Limine, text login | Physical hardware, persistent root and additional disk controllers |
| Processes | Selected [POSIX interfaces](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Signal delivery, job control, shared mappings, pthreads, complete libc |
| Scripts | [Native script subset](https://github.com/kyrosystems/KyroOS/wiki/EN-shell) | GNU Bash, substitutions, arrays and general shell grammar |
| Graphics | [Software gears](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics) | Gallium, accelerated drivers and API conformance testing |
| Networking | [IPv4 tests](https://github.com/kyrosystems/KyroOS/wiki/EN-networking) | IPv6, loss recovery, trusted certificates and lossy networks |
| Packages | [Manifest and one payload](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) | Dependencies, signed releases, persistent state and concurrent operations |
| Modules | [Native examples](https://github.com/kyrosystems/KyroOS/wiki/EN-lkm) | Stable driver ABI, robust removal and trust policy |

Run [the checks](https://github.com/kyrosystems/KyroOS/wiki/EN-testing) after changing any of these paths. A smaller ISO measures the artifact size only. Compare boot time, CPU use and memory independently.
