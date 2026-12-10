# KyroOS Carbon · Documentation

[Русский справочник](https://github.com/kyrosystems/KyroOS/wiki/RU-Handbook) · [English handbook](https://github.com/kyrosystems/KyroOS/wiki/EN-Handbook) · [Исходники и сборка](https://github.com/kyrosystems/KyroOS/wiki/Project) · [KPM stable](https://github.com/kyrosystems/kpm-stable)

KyroOS — экспериментальная x86-64 ОС с ядром на C, загрузчиком Limine и текстовым входом. Документация описывает ветку **dev**, сборку 1856. Для первого опыта выбери QEMU без физических дисков. Содержимое live-корня хранится в ОЗУ. Для сохранения файлов и пакетов между запусками установи KyroFS v3 на отдельный виртуальный IDE-диск.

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

The handbook follows the **dev** branch, build 1856. Start with a disposable x86-64 VM. The live root is volatile. A fresh KyroFS v3 installation on a virtual IDE disk preserves files and packages.

- [First session](https://github.com/kyrosystems/KyroOS/wiki/EN-first-session), [building the ISO](https://github.com/kyrosystems/KyroOS/wiki/EN-build) and [disk installation](https://github.com/kyrosystems/KyroOS/wiki/EN-installer)
- [Shell](https://github.com/kyrosystems/KyroOS/wiki/EN-shell), [files](https://github.com/kyrosystems/KyroOS/wiki/EN-filesystem), [IPv4 and link-local IPv6](https://github.com/kyrosystems/KyroOS/wiki/EN-networking) and [TLS trust](https://github.com/kyrosystems/KyroOS/wiki/EN-tls-https-status)
- [KPM commands](https://github.com/kyrosystems/KyroOS/wiki/EN-kpm) and [stable registry publishing](https://github.com/kyrosystems/KyroOS/wiki/EN-registry)
- [Application ports](https://github.com/kyrosystems/KyroOS/wiki/EN-porting-applications), [language examples](https://github.com/kyrosystems/KyroOS/wiki/EN-languages) and [toolchains](https://github.com/kyrosystems/KyroOS/wiki/EN-toolchains)
- [KyroVK presentation](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics), [graphics clients](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-applications) and [native kernel modules](https://github.com/kyrosystems/KyroOS/wiki/EN-lkm)
- [Tests](https://github.com/kyrosystems/KyroOS/wiki/EN-testing), [troubleshooting](https://github.com/kyrosystems/KyroOS/wiki/EN-troubleshooting), [security](https://github.com/kyrosystems/KyroOS/wiki/EN-security) and [known limits](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations)

## Проверено в QEMU · Tested in QEMU

В сборках 1854–1856 проверены установка и холодная загрузка через BIOS и UEFI, восстановление KyroFS, 10 самопроверок ядра и 97 проверок posixcheck под root. Под обычным пользователем выполняется ещё одна проверка доступа. В реестре ABI 101 номер. Число номеров не измеряет соответствие POSIX.

Добавлены функции оболочки, восемь вызовов `*at`, проверка сервера TLS с корнями ISRG X1/X2 и замена сетевого каталога KPM одной операцией. В изолированной сети проверены IPv6 link-local, ICMPv6 и UDP на E1000 и VirtIO Net. Ограничения описаны в [плане](https://github.com/kyrosystems/KyroOS/wiki/TODO).

Builds 1854–1856 passed BIOS and UEFI disk boots, checkpoint recovery and 10 kernel checks. The POSIX regression program runs 97 checks as root and one additional access check as an ordinary user. New features include eight directory-relative calls, shell functions, authenticated TLS with ISRG X1/X2, atomic KPM catalog replacement and IPv6 link-local UDP on E1000 and VirtIO Net. See [current limits](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations).

![KyroOS gears, QEMU 1280×800](https://raw.githubusercontent.com/kyrosystems/KyroOS/dev/docs_assets/gears.png)
