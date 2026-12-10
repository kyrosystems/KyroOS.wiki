[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-filesystem) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/filesystem.md)

# Файловая система live-образа

[KyroFS](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/kyrofs.c) создаёт корень в ОЗУ. [VFS](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/vfs.c) разрешает имена и передаёт операции узлам. Перезагрузка удаляет изменения. [Установка на диск](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) рассматривается отдельно.

| Путь | Назначение |
|---|---|
| `/bin`, `/etc` | Программы и настройки, загруженные через Limine |
| `/usr/local/bin`, `/usr/bin` | Первые два каталога в [стандартном PATH](https://github.com/kyrosystems/KyroOS/wiki/RU-shell) |
| `/usr/local/sbin`, `/usr/sbin`, `/sbin` | Дополнительные каталоги команд |
| `/etc/kpm`, `/var/lib/kpm`, `/var/cache/kpm` | Доступные манифесты, учёт установленных пакетов и временные загрузки |
| `/lib/modules`, `/dev/lkm` | Файлы модулей и привилегированное управление загрузчиком |
| `/tmp` | Временные файлы с защитой sticky bit |

Нормализованный путь занимает до 255 байт. Относительные пути отсчитываются от рабочего каталога процесса. Ядро обрабатывает компоненты с точками и отклоняет слишком длинные пути. Обычные файлы в ОЗУ можно переименовывать и менять в размере. При расширении промежуток заполняется нулями. После удаления имени открытый файл живёт до закрытия последней ссылки. См. [поддержку ввода-вывода](https://github.com/kyrosystems/KyroOS/wiki/POSIX).

## Установленная система

[После установки](https://github.com/kyrosystems/KyroOS/wiki/RU-installer) KyroFS сохраняет изменения на втором разделе IDE-диска. В [коде восстановления](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/kyrofs_root.inc) описаны две копии состояния, проверка CRC и исключения для временных каталогов.
