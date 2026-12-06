# OpenPencil en Haiku

Plan de trabajo para llevar [OpenPencil](https://github.com/ZSeven-W/openpencil) a Haiku OS.

## Estado

Fase 0 (línea base medida) completada: ver `docs/PLAN.md`.

Medido dentro de Haiku R1/beta6 x86_64 con `rustc 1.94.1`:

| Pieza | Resultado |
|---|---|
| Rust puro (`cargo new` + `cargo run`) | ✅ compila y ejecuta |
| `serde_json`, `tokio` | ✅ compilan |
| `tiny-skia` 0.11 | ✅ 1280×720 con 600 formas: 1,72 ms/frame |
| `fontdue` + `rustybuzz` | ✅ texto con acentos y shaping |
| `winit` | ❌ `wayland-backend` no compila |
| `skia-safe` | ❌ `KeyError: 'haiku'` en `skia/bin/fetch-gn` |
| crate `haiku` 0.2.0 | ⚠️ compila, pero sin `BWindow`/`BView` |

## Documentos

- `docs/PLAN.md` — plan por fases, riesgos y decisiones abiertas.
- `docs/viabilidad-medida.md` — informe con los errores literales de compilación y la anatomía del upstream.
- `docs/revision-antigravity.md` — revisión cruzada del plan (se añade al recibirla).

## Licencia

Documentación bajo CC BY 4.0. El código que se derive de OpenPencil queda sujeto a su licencia MIT.
