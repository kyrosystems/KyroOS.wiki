[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/limitations.md)

# Текущие ограничения

| Область | Проверено или доступно | Что осталось |
|---|---|---|
| Загрузка | QEMU x86-64, Limine, [KyroFS v3 на IDE](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) | Проверки обрыва записи, AHCI, VirtIO Block, физические диски |
| Процессы | Часть [интерфейсов POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Псевдотерминалы, сигналы реального времени, обработчики siginfo, общая память, pthreads и полная libc |
| Скрипты | [GNU Bash, Readline, управление заданиями, trap, подстановка процессов и перенаправления TCP/UDP](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) | Таймеры для trap и остальные тесты GNU |
| Графика | [Mesa OSMesa/softpipe, Vulkan хоста, нативный VirtIO GPU 3D и аппаратная консоль ATI](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) | Нативные 3D-драйверы современных GPU, Vulkan ICD и проверка соответствия API |
| Сеть | [IPv4, маршрутизация IPv6, RA и SLAAC](https://github.com/kyrosystems/KyroOS/wiki/RU-networking), [проверка X.509](https://github.com/kyrosystems/KyroOS/wiki/RU-tls-https-status) | TCP по IPv6, DHCPv6, определение MTU пути, восстановление TCP при потерях и автоматическое обновление доверия |
| Пакеты | [Зависимости и атомарная замена каталога](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm) | Подписи, выбор версии и восстановление установки после сбоя |
| Модули | [ABI v1 и запрет выгрузки занятого модуля](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) | Подписи, автоматический учёт IRQ, DMA и открытых устройств |

После изменений выполни [проверки](https://github.com/kyrosystems/KyroOS/wiki/RU-testing). Уменьшение ISO измеряет только размер образа. Скорость загрузки, расход CPU и памяти нужно измерять отдельно.
