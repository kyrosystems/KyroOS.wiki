[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-build-and-run-dev) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/build_and_run_dev.md)

# Development builds

Follow [build prerequisites](https://github.com/kyrosystems/KyroOS/wiki/EN-build). Use a new build number if the current ISO is attached to a running VM. Keep a fixed number only for repeated tests of an unused image. Pass `KPM_REPO` to select a separate manifest checkout. Check generated module paths and inspect segments before booting. Expect separate RX and RW segments for normal programs.

Use [console tests](https://github.com/kyrosystems/KyroOS/wiki/EN-testing) for BIOS and UEFI. For UEFI supply a matched OVMF code and variable template. The test copies the variable file. Capture exceptions with `--trace` and check the first fault alongside serial output.

```sh
make -j4 KEEP_BUILD=1 all
grep module_path build/isodir/boot/limine/limine.conf
readelf -lW build/isodir/bin/gears
python3 tests/console_smoke.py --user user --uefi-code "$OVMF_CODE" --uefi-vars "$OVMF_VARS"
```
