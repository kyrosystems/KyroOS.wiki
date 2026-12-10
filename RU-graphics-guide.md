[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [English](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-guide) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_ru/graphics_guide.md)

# Диагностика программного рендеринга

Проверь [цикл отрисовки](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-applications). При пустом экране начни с `glInitKyroOS`, размеров области вывода, отсечения и обмена буферов. При искажении геометрии проверь порядок матриц в [gl.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libgl/gl.c). При пропадании граней проверь очистку и индексацию глубины в [vulkan.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libvulkan/vulkan.c). При сдвиге строк сравни шаг и видимую ширину.

Запусти `python3 tests/console_smoke.py`. Открой оба PPM в `build/test/console/std/`, проверь положение зубьев, перекрытие поверхностей и выход с клавиатуры. Эта проверка относится к [gears](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics).

Для [аппаратного режима](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics) сравни вывод `gpuinfo` и `gears --long`. Если GPU определяется, но счётчик кадров равен нулю, проверь сообщения о тайм-ауте и прямое обращение к буферу. Отдельно запусти `python3 tests/test_host_gpu.py` на хосте.
