[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/limitations.md)

# Текущие ограничения

| Область | Проверено или доступно | Что осталось |
|---|---|---|
| Загрузка | QEMU x86-64, Limine, [KyroFS v3 на IDE](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) | Проверки обрыва записи, AHCI, VirtIO Block, физические диски |
| Процессы | Часть [интерфейсов POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Сигналы, управление заданиями, общая память, pthreads и полная libc |
| Скрипты | [Вложенные подстановки, конвейеры и аргументы](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) | GNU Bash, функции, массивы и полная грамматика |
| Графика | [Программный вывод и Vulkan хоста](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) | Gallium, нативные драйверы и проверка соответствия API |
| Сеть | [IPv4 и локальный UDP по IPv6](https://github.com/kyrosystems/KyroOS/wiki/RU-networking) | Внешний IPv6, потери TCP, доверенные сертификаты |
| Пакеты | [Зависимости и откат при ошибке](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm) | Подписи, выбор версии и восстановление после сбоя |
| Модули | [ABI v1 и запрет выгрузки занятого модуля](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) | Подписи, автоматический учёт IRQ, DMA и открытых устройств |

После изменений выполни [проверки](https://github.com/kyrosystems/KyroOS/wiki/RU-testing). Уменьшение ISO измеряет только размер образа. Скорость загрузки, расход CPU и памяти нужно измерять отдельно.
