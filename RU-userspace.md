[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-userspace) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/userspace.md)

# Пользовательские процессы

[Загрузчик ELF](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/elf.c) загружает статически скомпонованные программы x86-64. [Скрипт линковщика](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/linker.ld) разделяет страницы кода и изменяемых данных. При старте [crt0](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/crt0.asm) получает argc по RSP, указатель окружения по RSP+8 и массив argv по RSP+16. В программе доступен `getenv`.

Для запуска дочернего процесса с последующим ожиданием используй `kyro_spawn(path,argv,envp)`. Для замены образа текущего процесса с сохранением PID используй `execve`. При ошибке управление возвращается вызывающему коду. При успехе система закрывает дескрипторы с `FD_CLOEXEC`. См. [создание процесса](https://github.com/kyrosystems/KyroOS/blob/dev/src/kernel/thread.c) и [скрипты](https://github.com/kyrosystems/KyroOS/wiki/RU-shell).
