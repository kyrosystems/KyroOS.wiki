[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-limitations) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/limitations.md)

# Текущие ограничения

| Область | Проверено или доступно | Что осталось |
|---|---|---|
| Загрузка | QEMU x86-64, Limine, текстовый вход | Реальное оборудование, постоянный корень и тесты других контроллеров |
| Процессы | Часть [интерфейсов POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) | Сигналы, управление заданиями, общая память, pthreads и полная libc |
| Скрипты | [Встроенный интерпретатор](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) | GNU Bash, подстановка команд, массивы и полная грамматика |
| Графика | [Программный gears](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) | Gallium, ускорение и проверка соответствия API |
| Сеть | [Тесты IPv4](https://github.com/kyrosystems/KyroOS/wiki/RU-networking) | IPv6, потери пакетов, сертификаты и проверка нестабильных сетей |
| Пакеты | [Манифест и один файл](https://github.com/kyrosystems/KyroOS/wiki/RU-kpm) | Зависимости, подписи релизов, постоянное хранение и параллельные операции |
| Модули | [Нативные примеры](https://github.com/kyrosystems/KyroOS/wiki/RU-lkm) | Стабильный ABI драйверов, безопасная выгрузка и политика доверия |

После изменений выполни [проверки](https://github.com/kyrosystems/KyroOS/wiki/RU-testing). Уменьшение ISO измеряет только размер образа. Скорость загрузки, расход CPU и памяти нужно измерять отдельно.
