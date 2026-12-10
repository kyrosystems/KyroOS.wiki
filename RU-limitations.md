[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/limitations.md)

# Текущие ограничения

| Область | Проверено или доступно | Что осталось |
|---|---|---|
| Загрузка | QEMU x86-64, Limine, [KyroFS v3 на IDE](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) | Проверки обрыва записи, AHCI, VirtIO Block, физические диски |
| Процессы | Часть [интерфейсов POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Сигналы, управление заданиями, общая память, pthreads и полная libc |
| Скрипты | [Функции, подстановки, конвейеры и аргументы](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) | GNU Bash, local, массивы и полная грамматика |
| Графика | [Программный вывод и Vulkan хоста](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) | Gallium, нативные драйверы и проверка соответствия API |
| Сеть | [IPv4 и IPv6 link-local](https://github.com/kyrosystems/KyroOS/wiki/RU-networking), [проверка X.509](https://github.com/kyrosystems/KyroOS/wiki/RU-tls-https-status) | Маршрутизация IPv6, TCP по IPv6, восстановление TCP при потерях, автоматическое обновление доверия |
| Пакеты | [Зависимости и атомарная замена каталога](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm) | Подписи, выбор версии и восстановление установки после сбоя |
| Модули | [ABI v1 и запрет выгрузки занятого модуля](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) | Подписи, автоматический учёт IRQ, DMA и открытых устройств |

После изменений выполни [проверки](https://github.com/kyrosystems/KyroOS/wiki/RU-testing). Уменьшение ISO измеряет только размер образа. Скорость загрузки, расход CPU и памяти нужно измерять отдельно.
