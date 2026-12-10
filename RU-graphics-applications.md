[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-applications) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/graphics_applications.md)

# Графическое приложение

Начни со [сборки программы](https://github.com/kyrosystems/KyroOS/wiki/RU-writing-applications) и исходников [gears](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/gears/main.c). Подключи `GL/gl.h`, `GL/glu.h` и `kyroos_gfx.h`. При ненулевом результате `glInitKyroOS()` заверши программу с ошибкой. До вызова `glViewport` получи размеры через `gfx_get_width()` и `gfx_get_height()`.

Настрой проекцию, переключись на матрицу модели и вида, включи `GL_DEPTH_TEST`. Каждый кадр очищай цвет и глубину. Начинай преобразования объекта с единичной матрицы. Передавай геометрию между `glBegin` и `glEnd`, затем вызывай `glSwapBuffers`. Читай события `gfx_poll_event` и предоставь выход с клавиатуры. При прямой записи учитывай шаг строки в байтах, включая выравнивание.

Проверь несколько разрешений. При сравнении кадров исключай строку счётчика времени, которая может меняться и при остановке сцены.
