[Home](https://github.com/kyrosystems/KyroOS/wiki/Home) · [Русский](https://github.com/kyrosystems/KyroOS/wiki/RU-graphics-guide) · [Source](https://github.com/kyrosystems/KyroOS/blob/dev/docs_en/graphics_guide.md)

# Debugging software rendering

Follow [the frame loop](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics-applications). A blank frame usually warrants checking `glInitKyroOS`, viewport size, clipping and buffer swap in that order. For distorted geometry inspect the column-major multiplication in [gl.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libgl/gl.c). For disappearing faces check depth clearing and indexing in [rasterizer.c](https://github.com/kyrosystems/KyroOS/blob/dev/userspace/lib/libgl/rasterizer.c). For diagonal tearing compare pitch to visible width.

Run `python3 tests/console_smoke.py`. Open the two PPM files in `build/test/console/std/` and check gear positions, occlusion and keyboard exit. This is a rendering regression test for [gears](https://github.com/kyrosystems/KyroOS/wiki/EN-graphics).
