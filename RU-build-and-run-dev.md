[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-build-and-run-dev) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/build_and_run_dev.md)

# Сборка для разработки

Проверь [инструменты](https://github.com/kyrosystems/KyroOS/wiki/RU-build). Если текущий ISO подключён к ВМ, собирай с новым номером. Фиксированный номер удобен для повторных тестов свободного образа. Через `KPM_REPO` можно подключить отдельный каталог манифестов. До загрузки проверь пути модулей и сегменты программ. У обычных программ ожидаются раздельные сегменты RX и RW.

Используй [консольные тесты](https://github.com/kyrosystems/KyroOS/wiki/RU-testing) для BIOS и UEFI. Передай совместимую пару файлов OVMF с кодом и шаблоном переменных. Тест скопирует файл переменных. Включи `--trace` и сопоставь первое исключение с последовательным выводом.

```sh
make -j4 KEEP_BUILD=1 all
grep module_path build/isodir/boot/limine/limine.conf
readelf -lW build/isodir/bin/gears
python3 tests/console_smoke.py --user user --uefi-code "$OVMF_CODE" --uefi-vars "$OVMF_VARS"
```
