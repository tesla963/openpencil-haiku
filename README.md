# OpenPencil en Haiku

Plan de trabajo para llevar [OpenPencil](https://github.com/ZSeven-W/openpencil) (editor vectorial AI-native en Rust) a Haiku OS.

## Estado

**Fase 0 completada** — línea base medida dentro de Haiku R1/beta6 x86_64 con `rustc 1.94.1`.
**Plan v2** publicado tras revisión cruzada independiente.

| Pieza | Resultado |
|---|---|
| Rust puro (`cargo new` + `cargo run`), `serde_json`, `tokio` | ✅ compilan y ejecutan |
| `tiny-skia` 0.11 (1280×720, 600 formas) | ✅ **1,72 ms/frame** |
| `fontdue` + `rustybuzz` (texto con acentos, shaping) | ✅ 31 glifos en 0,12 ms |
| **SDL2 + tiny-skia por FFI directo** | ✅ ventana 1280×720, presentación en **0,37 ms** |
| `winit` | ❌ `wayland-backend` no compila |
| `skia-safe` | ❌ `KeyError: 'haiku'` en `skia/bin/fetch-gn` |
| `haiku-sys` / `haiku` 0.2.0 | ⚠️ compilan, pero **sin `BWindow`/`BView`** |

## Arquitectura decidida

```
.op → op-pen-loader (sin Skia) → op-editor-ui (trait RenderBackend) → op-backend-tiny-skia → SDL2
```

No se toca `jian-skia` ni los 15 crates que dependen de Skia: el backend nuevo se enchufa al trait que ya existe.

## Documentos

- [`docs/PLAN.md`](docs/PLAN.md) — plan v2 por fases, riesgos, sondas pendientes.
- [`docs/sonda-1-compila.md`](docs/sonda-1-compila.md) — **sonda 1 superada**: `op-pen-loader` y `op-editor-ui` compilan en Haiku sin Skia (verificado con recompilación limpia).
- [`docs/revision-antigravity.md`](docs/revision-antigravity.md) — revisión cruzada del plan v1, con la verificación independiente de cada objeción.
- [`docs/viabilidad-medida.md`](docs/viabilidad-medida.md) — errores literales de compilación y anatomía del upstream.
- [`docs/opcion-tiny-skia-openxtalk.md`](docs/opcion-tiny-skia-openxtalk.md) — tiny-skia como opción de pared para el GUI de OpenXTalk-Beyond.

## Licencia

Documentación bajo CC BY 4.0. El código que se derive de OpenPencil queda sujeto a su licencia MIT.
