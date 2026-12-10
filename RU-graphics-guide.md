[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-guide) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/graphics_guide.md)

# Диагностика программного рендеринга

Проверь [цикл отрисовки](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-applications). При пустом экране начни с `glInitKyroOS`, размеров области вывода, отсечения и обмена буферов. При искажении геометрии проверь порядок матриц в [gl.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libgl/gl.c). При пропадании граней проверь очистку и индексацию глубины в [rasterizer.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libgl/rasterizer.c). При сдвиге строк сравни шаг и видимую ширину.

Запусти `python3 tests/console_smoke.py`. Открой оба PPM в `build/test/console/std/`, проверь положение зубьев, перекрытие поверхностей и выход с клавиатуры. Эта проверка относится к [gears](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics).
