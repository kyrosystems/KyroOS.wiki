[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-userspace) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/userspace.md)

# Userspace and process startup

The [ELF loader](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/elf.c) maps statically linked x86-64 programs. Build with the [native linker script](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/linker.ld) so executable and writable segments occupy separate pages. [crt0](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/crt0.asm) reads argc at RSP, the environment pointer at RSP+8 and argv at RSP+16. The C program may use `getenv`.

Use `kyro_spawn(path,argv,envp)` when the parent must continue and wait for a child. Use `execve` when the caller must keep its PID and replace the image. A failed replacement returns to the caller. A successful one closes descriptors marked `FD_CLOEXEC`. See [process setup](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/thread.c) and [scripts](https://github.com/kyrosystems/KyroOS/wiki/EN-shell).
