[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/limitations.md)

# Current limits

| Area | Tested or available | Still needed |
|---|---|---|
| Boot | QEMU x86-64, Limine, [KyroFS v3 on IDE](https://github.com/kyrosystems/KyroOS/wiki/EN-installer) | Power-loss tests, AHCI, VirtIO Block and hardware |
| Processes | Selected [POSIX interfaces](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Signal delivery, job control, shared mappings, pthreads, complete libc |
| Scripts | [Functions, substitutions, pipelines and arguments](https://github.com/kyrosystems/KyroOS/wiki/EN-shell) | GNU Bash, local variables, arrays and general grammar |
| Graphics | [Software output and host Vulkan](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics) | Gallium, native GPU drivers and API conformance |
| Networking | [IPv4 and IPv6 link-local](https://github.com/kyrosystems/KyroOS/wiki/EN-networking), [X.509 verification](https://github.com/kyrosystems/KyroOS/wiki/EN-tls-https-status) | Routed IPv6, TCP over IPv6, packet loss handling and automatic trust updates |
| Packages | [Dependencies and atomic catalog replacement](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) | Signatures, version constraints and installation crash recovery |
| Modules | [ABI v1 and busy unload checks](https://github.com/kyrosystems/KyroOS/wiki/EN-lkm) | Signing, automatic IRQ, DMA and open device tracking |

Run [the checks](https://github.com/kyrosystems/KyroOS/wiki/EN-testing) after changing any of these paths. A smaller ISO measures the artifact size only. Compare boot time, CPU use and memory independently.
