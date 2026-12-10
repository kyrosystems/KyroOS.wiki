[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-ipc) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/ipc.md)

# Каналы и готовность дескрипторов

Вызови `pipe(fds)` до `fork()`. Чтение идёт через `fds[0]`, запись через `fds[1]`. Закрой лишние копии в обоих процессах, в том числе после `dup2`. Пока открыт пишущий конец, читатель может бесконечно ждать EOF. Сначала вычитай вывод, затем дождись дочернего процесса. [Оболочка](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/sh/main.c) поддерживает конвейер из двух команд.

`poll` принимает до 16 дескрипторов. Нулевой таймаут проверяет готовность сразу. Проверки различаются для обычных файлов, каналов и сокетов. Для устройств модель упрощена. Проверяй `revents`, обрабатывай короткие передачи и EOF. См. [тесты](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/posixcheck/main.c).
