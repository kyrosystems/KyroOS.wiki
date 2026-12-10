[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-security) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/security.md)

# Security boundaries

Run untrusted experiments in a disposable VM with no shared folders, host disks, sensitive data or incoming port forwards. Both live accounts have empty passwords. Use `user` by default. Root can load arbitrary native code through `/dev/lkm` and modify system files. Credentials, path traversal checks and isolation are incomplete.

The SHA-256 implementation changed. Recreate any test credentials that used the earlier digest implementation before relying on them. A digest alone establishes integrity relative to a trusted value. Review [KPM](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) and [TLS](https://github.com/kyrosystems/KyroOS/wiki/EN-tls-https-status). Do not install untrusted modules even if their hashes match.
