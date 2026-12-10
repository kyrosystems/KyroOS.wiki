[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-writing-applications) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/writing_applications.md)

# Добавление команды

Создай `userspace/greet/main.c`. [Сборка](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/Makefile) находит каталоги по `main.c`, добавляет стартовый код и библиотеки. Используй нативную libc. Команда `make -C userspace greet` проверит компиляцию. Затем пересобери ISO через `make all`, загрузи его и выполни `greet`. Уже запущенная ВМ продолжит использовать старый корень в ОЗУ.

```c
#include <kyroolib.h>

int main(int argc, char **argv) {
    printf("Hello, %s!\n", argc > 1 ? argv[1] : "KyroOS");
    print_flush();
    return 0;
}
```
