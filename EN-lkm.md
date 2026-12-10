[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/lkm.md)

# Build and load a native module

Start with [pci_info.c](https://github.com/kyrosystems/KyroOS/blob/dev/modules/pci_info/pci_info.c) and its [Makefile](https://github.com/kyrosystems/KyroOS/blob/dev/modules/pci_info/Makefile). Create `modules/my_driver/` and change both filenames in the rule. Compile freestanding x86-64 ELF relocatable code into `my_driver.ko`. Declare a zero-on-success initializer with `LKM_INIT(fn)` and a cleanup function with `LKM_EXIT(fn)`. Use only symbols exported by [lkm.c](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/lkm.c). Inspect unresolved imports with `nm -u modules/my_driver/my_driver.ko`.

The root build collects module Makefiles. Alternatively install a [KPM](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) entry of type `module`. It places the file in `/lib/modules`. Loading requires root. Try the included read-only PCI example in the guest.

```sh
insmod pci_info
lsmod
rmmod pci_info
```

Look for device IDs and `pci_info: detached` on serial. `pci_visit_devices` calls the visitor synchronously. Release your resources and unregister every callback before unloading. The loader checks ELF bounds, symbols and supported relocations. There is no signature verification, stable Linux driver ABI or safe forced detach. Modules run with full kernel privilege.
