# KyroOS Carbon · Documentation

[Русский справочник](https://github.com/kyrosystems/KyroOS/wiki/RU-Handbook) · [English handbook](https://github.com/kyrosystems/KyroOS/wiki/EN-Handbook) · [Исходники и сборка](https://github.com/kyrosystems/KyroOS/wiki/Project) · [KPM stable](https://github.com/kyrosystems/kpm-stable)

KyroOS — экспериментальная x86-64 ОС с ядром на C, загрузчиком Limine и текстовым входом. Документация описывает ветку **dev**, сборку 1853. Для первого опыта выбери QEMU без физических дисков. Содержимое live-корня хранится в ОЗУ. Для сохранения файлов и пакетов между запусками установи KyroFS v3 на отдельный виртуальный IDE-диск.

## С чего начать

| Задача | Руководства |
|---|---|
| Первый запуск | [Пошаговая инструкция](https://github.com/kyrosystems/KyroOS/wiki/RU-first-session) · [Сборка](https://github.com/kyrosystems/KyroOS/wiki/RU-build) · [Установка в ВМ](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) |
| Консоль и программы | [Скрипты](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) · [Файловая система](https://github.com/kyrosystems/KyroOS/wiki/RU-filesystem) · [Сеть](https://github.com/kyrosystems/KyroOS/wiki/RU-networking) |
| Управление пакетами | [Команды KPM](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm) · [Публикация в stable](https://github.com/kyrosystems/KyroOS/wiki/RU-registry) · [Безопасность TLS](https://github.com/kyrosystems/KyroOS/wiki/RU-tls-https-status) |
| Разработка приложений | [Первая команда](https://github.com/kyrosystems/KyroOS/wiki/RU-writing-applications) · [Портирование](https://github.com/kyrosystems/KyroOS/wiki/RU-porting-applications) · [C, C++, Rust, NASM](https://github.com/kyrosystems/KyroOS/wiki/RU-languages) |
| Разработка платформы | [Компиляторы и JDK](https://github.com/kyrosystems/KyroOS/wiki/RU-toolchains) · [Загрузка модулей](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) · [Внутреннее устройство ядра](https://github.com/kyrosystems/KyroOS/wiki/RU-kernel) |
| Графика | [KyroVK, GL и Mesa GLU](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) · [Графические приложения](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-applications) · [Ошибки вывода](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-guide) |
| Поиск проблемы | [Диагностика по симптомам](https://github.com/kyrosystems/KyroOS/wiki/RU-troubleshooting) · [Тесты](https://github.com/kyrosystems/KyroOS/wiki/RU-testing) · [Паника ядра](https://github.com/kyrosystems/KyroOS/wiki/RU-kernel-panics) |
| Состояние системы | [Ограничения](https://github.com/kyrosystems/KyroOS/wiki/RU-limitations) · [POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) · [ABI](https://github.com/kyrosystems/KyroOS/wiki/ABI) · [План развития](https://github.com/kyrosystems/KyroOS/wiki/TODO) |

## English quick links

The handbook follows the **dev** branch, build 1853. Start with a disposable x86-64 VM. The live root is volatile. A fresh KyroFS v3 installation on a virtual IDE disk preserves files and packages.

- [First session](https://github.com/kyrosystems/KyroOS/wiki/EN-first-session), [building the ISO](https://github.com/kyrosystems/KyroOS/wiki/EN-build) and [disk installation](https://github.com/kyrosystems/KyroOS/wiki/EN-installer)
- [Shell](https://github.com/kyrosystems/KyroOS/wiki/EN-shell), [files](https://github.com/kyrosystems/KyroOS/wiki/EN-filesystem), [IPv4 and local IPv6](https://github.com/kyrosystems/KyroOS/wiki/EN-networking) and [TLS trust](https://github.com/kyrosystems/KyroOS/wiki/EN-tls-https-status)
- [KPM commands](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) and [stable registry publishing](https://github.com/kyrosystems/KyroOS/wiki/EN-registry)
- [Application ports](https://github.com/kyrosystems/KyroOS/wiki/EN-porting-applications), [language examples](https://github.com/kyrosystems/KyroOS/wiki/EN-languages) and [toolchains](https://github.com/kyrosystems/KyroOS/wiki/EN-toolchains)
- [KyroVK presentation](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics), [graphics clients](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-applications) and [native kernel modules](https://github.com/kyrosystems/KyroOS/wiki/EN-lkm)
- [Tests](https://github.com/kyrosystems/KyroOS/wiki/EN-testing), [troubleshooting](https://github.com/kyrosystems/KyroOS/wiki/EN-troubleshooting), [security](https://github.com/kyrosystems/KyroOS/wiki/EN-security) and [known limits](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations)

## Проверено в QEMU · Tested in QEMU

Сборка 1853 прошла загрузку с диска через BIOS и UEFI, 10 самопроверок ядра и 88 проверок posixcheck. Проверены восстановление KyroFS после повреждения последней копии, установка из kpm-stable до первого обновления, локальный UDP по IPv6 и шесть приложений через Vulkan хоста. Полная совместимость POSIX, GNU Bash, внешний IPv6, нативные драйверы GPU и проверка сертификатов TLS остаются в [плане](https://github.com/kyrosystems/KyroOS/wiki/TODO).

Build 1853 passed BIOS and UEFI disk boots, 10 kernel checks and 88 posixcheck assertions. Other tests cover checkpoint recovery, the preinstalled registry, local IPv6 UDP and six applications on host Vulkan. See [current limits](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations) before using the system.

![KyroOS gears, QEMU 1280×800](https://raw.githubusercontent.com/kyrosystems/KyroOS/dev/docs_assets/gears.png)
