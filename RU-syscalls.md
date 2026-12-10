[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-syscalls) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/syscalls.md)

# Системные вызовы

В [таблице ABI](https://github.com/kyrosystems/KyroOS/wiki/ABI) перечислены 93 нативных вызова. В [матрице POSIX](https://github.com/kyrosystems/KyroOS/wiki/POSIX) описаны ограничения. Вход в ядро через `int 0x80`. RAX содержит номер вызова и результат. Аргументы передаются по порядку в RDI, RSI, RDX, R10, R8 и R9. Используй [обёртки libc](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libc/kyroolib.h) и проверяй способ возврата ошибки у конкретной функции.

Сохраняй закреплённые номера. Добавь запись в [syscalls.def](https://github.com/kyrosystems/KyroOS/blob/dev/abi/syscalls.def), обработчик в [syscall.c](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/syscall.c), обёртку и гостевой тест. Проверяй адреса и длины пользовательских буферов, включая вложенные указатели. Для обновления и проверки таблицы выполни команды ниже.

```sh
python3 tools/gen_abi.py
python3 tests/test_abi.py
```
