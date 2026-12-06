# tiny-skia como opción de respaldo para el GUI de OpenXTalk-Beyond en Haiku

**Estado:** opción condicionada — *usabilidad por determinar*
**Fecha:** 2026-12-06

## Qué se decidió

Se registra `tiny-skia 0.11` como **opción de pared** para el GUI de OpenXTalk-Beyond en Haiku: no es
la vía principal, y solo se activa si el camino actual se bloquea. Su utilidad real en ese proyecto
**queda por determinar** con una prueba, no por opinión.

## Lo que ya está medido

| Hecho | Evidencia |
|---|---|
| `tiny-skia 0.11.4` compila en Haiku x86_64 **sin parches** | `cargo check` + binario ejecutado |
| Rinde 1280×720 con 600 formas en **1,72 ms** (mediana, ~581 FPS) | sonda propia, 60 frames |
| Texto con acentos: `fontdue` 31 glifos en **0,12 ms**; shaping `rustybuzz` 21 glifos en **0,26 ms** | sonda propia, PNG verificado |
| OpenXTalk-Beyond **ya compila Skia** en Haiku para el motor server | `libskia.a` 264.795.020 B y `server-community` 224.073.472 B, con la prueba `<?lc put 6*7 ?>` → `42` |
| …pero es **Skia m57** (`SK_MILESTONE 57` en `thirdparty/libskia/include/core/SkMilestone.h`), ~2017 | no es la **m148** que exige `skia-safe 0.97` (`skia = "m148-0.95.2"` en su `Cargo.toml`) |

**Consecuencia importante:** esa `libskia.a` **no se puede reutilizar** para OpenPencil. No es solo la versión
(91 hitos de diferencia): los bindings de `skia-safe` se generan con `bindgen` contra las cabeceras de
m148 y el ABI no coincide. Lo que sí aporta OpenXTalk es un **precedente y sus parches** para compilar
Skia en Haiku (gyp, `SkPreConfig.h`, `SkSmallAllocator.h`), no la librería.

## Por qué no es la vía principal

El proyecto ya tiene un Skia que funciona en Haiku (`thirdparty/libskia`, con parches en
`SkPreConfig.h` y `SkSmallAllocator.h`). Sustituir por tiny-skia sería cambiar algo que compila por un
subconjunto que no lo cubre todo, y añadir un puente entre C++ (el motor LiveCode) y Rust.

## Cuándo se activaría (criterio, no deseo)

Solo si se cumple **una** de estas condiciones, medida:

1. El render de Skia sobre `app_server`/`BBitmap` no alcanza **30 FPS** con una ventana de trabajo real.
2. El tamaño o el tiempo de compilación de Skia bloquea el build del GUI de forma insostenible.
3. Aparece un muro de licencia o de plataforma en Skia que no se pueda rodear.

## Si se activa: qué costaría

- Puente C ABI: un `cdylib` en Rust con `extern "C"` (~200–300 líneas) + cabecera C para el motor.
- Reimplementar en ese backend lo que Skia daba: degradados, clips apilados, composición,
  imágenes y texto (con `fontdue` + `rustybuzz`).
- Una capa de dibujo `hk*` nueva, equivalente a las `lnx*` del backend Linux.
- Estimación: **semanas**, no días; y queda un segundo motor que mantener.

## Prueba mínima antes de comprometerse (1 día)

`BWindow` + `BBitmap` pintado por Skia (camino actual) vs el mismo contenido por tiny-skia, con el
mismo documento y el mismo equipo; medir FPS y uso de CPU. Sin ese número, la opción no se activa.
