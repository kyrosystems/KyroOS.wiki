[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-Handbook) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/README.md)

# Руководство по KyroOS Carbon

[English](https://github.com/kyrosystems/KyroOS/wiki/EN-Handbook) · [Проект](https://github.com/kyrosystems/KyroOS/wiki/Project) · [Справочник ABI](https://github.com/kyrosystems/KyroOS/wiki/ABI) · [Матрица POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX)

Для первого запуска собери ISO через `make all`, открой его через `make run` и войди как `user`. Пароль live-образа пустой. Проверь `posixcheck`, затем `gears`. Для выхода из графики нажми Q или Esc. Для пакетов и модулей нужен `root`. После перезагрузки изменения в ОЗУ пропадут.

## Первые шаги

- [Первый сеанс от сборки до запуска команд](https://github.com/kyrosystems/KyroOS/wiki/RU-first-session)
- [KyroOS: Техническая спецификация](https://github.com/kyrosystems/KyroOS/wiki/RU-overview)
- [Сборка live-образа](https://github.com/kyrosystems/KyroOS/wiki/RU-build)
- [Сборка для разработки](https://github.com/kyrosystems/KyroOS/wiki/RU-build-and-run-dev)
- [Воспроизведение проверок](https://github.com/kyrosystems/KyroOS/wiki/RU-testing)
- [Установка на диск](https://github.com/kyrosystems/KyroOS/wiki/RU-installer)

## Работа в системе

- [Публикация и установка из kpm-stable](https://github.com/kyrosystems/KyroOS/wiki/RU-registry)
- [Оболочка и скрипты](https://github.com/kyrosystems/KyroOS/wiki/RU-shell)
- [Каталог манифестов KPM](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm)
- [Файловая система live-образа](https://github.com/kyrosystems/KyroOS/wiki/RU-filesystem)
- [IPv4 в QEMU](https://github.com/kyrosystems/KyroOS/wiki/RU-networking)
- [Ограничения HTTPS](https://github.com/kyrosystems/KyroOS/wiki/RU-tls-https-status)
- [Графика и gears](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics)

## Программы и драйверы

- [Языки с примерами](https://github.com/kyrosystems/KyroOS/wiki/RU-languages)
- [Портирование компиляторов, Git и JDK](https://github.com/kyrosystems/KyroOS/wiki/RU-toolchains)
- [Добавление команды](https://github.com/kyrosystems/KyroOS/wiki/RU-writing-applications)
- [Портирование приложений на KyroOS](https://github.com/kyrosystems/KyroOS/wiki/RU-porting-applications)
- [Пользовательские процессы](https://github.com/kyrosystems/KyroOS/wiki/RU-userspace)
- [Системные вызовы](https://github.com/kyrosystems/KyroOS/wiki/RU-syscalls)
- [Каналы и готовность дескрипторов](https://github.com/kyrosystems/KyroOS/wiki/RU-ipc)
- [Драйверная модель](https://github.com/kyrosystems/KyroOS/wiki/RU-drivers)
- [Сборка и подключение модуля](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm)
- [Графическое приложение](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-applications)
- [Диагностика программного рендеринга](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-guide)

## Устройство ядра

- [Загрузка системы](https://github.com/kyrosystems/KyroOS/wiki/RU-boot)
- [Ядро (Kernel)](https://github.com/kyrosystems/KyroOS/wiki/RU-kernel)
- [Управление памятью](https://github.com/kyrosystems/KyroOS/wiki/RU-memory)
- [Прерывания и исключения](https://github.com/kyrosystems/KyroOS/wiki/RU-interrupts)

## Диагностика и планы

- [Диагностика по симптомам](https://github.com/kyrosystems/KyroOS/wiki/RU-troubleshooting)
- [Задачи развития](https://github.com/kyrosystems/KyroOS/wiki/TODO)
- [Отладка и логирование](https://github.com/kyrosystems/KyroOS/wiki/RU-debug)
- [Kernel Panic](https://github.com/kyrosystems/KyroOS/wiki/RU-kernel-panics)
- [Границы безопасности](https://github.com/kyrosystems/KyroOS/wiki/RU-security)
- [Текущие ограничения](https://github.com/kyrosystems/KyroOS/wiki/RU-limitations)
- [Дальнейшая разработка](https://github.com/kyrosystems/KyroOS/wiki/RU-future-plans)
- [Проверка загрузки и рабочего стола](https://github.com/kyrosystems/KyroOS/wiki/RU-desktop-boot-validation)
- [VMware: triple fault до входа в ядро](https://github.com/kyrosystems/KyroOS/wiki/RU-vmware-triple-fault)
