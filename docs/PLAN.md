# Plan para correr OpenPencil en Haiku — versión 2

**Autora:** Lisa (Hermes Agent)
**Fecha:** 2026-12-06 · **v2**, tras la revisión cruzada de Antigravity (`docs/revision-antigravity.md`)
**Base:** mediciones hechas dentro de Haiku R1/beta6 `hrev59866+101` x86_64 con `rustc 1.94.1`.

---

## 0. Qué cambió respecto a la versión 1

La v1 tenía tres errores materiales. Los tres se verificaron contra el árbol real y contra el sistema:

| # | Lo que decía la v1 | Lo que es | Cómo se comprobó |
|---|---|---|---|
| 1 | La Ruta C (`op-host-web-server`) «no toca render» | **Falso**: `op-host-services` enlaza `skia-safe 0.97.0` **incondicionalmente** (`binary-cache`, `textlayout`, `pdf`) y también `jian-skia`; `op-host-web-server` depende de él. Es «GL-free», no «Skia-free» | `crates/op-host-services/Cargo.toml` y `crates/op-host-web-server/Cargo.toml` |
| 2 | El puente de ventana podía ser `haiku-sys` o un `.c` con `gcc` | **Falso**: `haiku-sys 0.2.0` son 566 líneas del **Kernel Kit** (areas, ports, threads, attributes, images) con **0** menciones a `Window`/`View`/`Bitmap`. Y `BWindow`/`BView` son **clases C++**: un `.c` no puede incluirlas | tarball del crate + cabeceras de `/boot/system/develop/headers/interface` |
| 3 | El visor había que escribirlo desde cero | **Desperdicio**: el upstream ya trae el desacople — `op-pen-loader` con `default-features = false` (apaga `skia-measure`) y `op-editor-ui` con el trait `RenderBackend`/`Painter` | `Cargo.toml` de ambos crates |

Y una omisión grave de la v1: **SDL2 ya está instalado** en el Haiku de pruebas, con cabeceras. Es el atajo para el muro de la ventana.

---

## 1. Arquitectura objetivo

```
.op  →  op-pen-loader (--no-default-features: sin Skia)
          ↓
      op-editor-ui  (widgets + RenderBackend/Painter + MeasureBackend)   [intacto]
          ↓
   op-backend-tiny-skia   (nuevo: 1–2 mil líneas)
          ↓ Pixmap RGBA
      SDL2  (ventana, presentación, eventos)   [FFI directo, sin crate sdl2]
```

Principios:

1. **No se toca `jian-skia`** ni los 15 crates que nombran `skia`. El backend nuevo se enchufa al trait existente: macOS/Windows/Linux siguen igual y el upstream se puede actualizar sin conflictos.
2. **La ventana es SDL2, no `BWindow`.** Evita escribir el puente C++ con `LockLooper()`/`UnlockLooper()` y el hilo de `BApplication`. Un micro-wrapper C++ con `-lbe` queda como recurso puntual (`BFilePanel`, portapapeles de imágenes).
3. **Rasterizado en CPU con repintado bajo demanda** (*dirty flag*), no un bucle a 60 FPS en reposo.
4. **Lo que no se pueda igualar se degrada y se avisa**: nunca fallar el render por un efecto ausente.

### Ruta descartada: reutilizar el Skia de OpenXTalk-Beyond

Tentadora, porque ese proyecto ya produce una `libskia.a` en Haiku. Pero es **Skia m57** (2017) y
`skia-safe 0.97` exige **m148**: 91 hitos de diferencia y bindings generados contra otras cabeceras.
La librería no se puede reutilizar; de OpenXTalk se aprovechan sus **parches y su receta de compilación**
(`thirdparty/libskia`, `SkPreConfig.h`, `SkSmallAllocator.h`), no el binario.

## 2. Lo medido hasta ahora (todo reproducible)

| Prueba | Resultado |
|---|---|
| Rust puro, `serde_json`, `tokio 1.54` | ✅ compilan |
| `winit` | ❌ `wayland-backend` no compila |
| `skia-safe` | ❌ `KeyError: 'haiku'` en `skia/bin/fetch-gn` |
| `tiny-skia 0.11.4`, 1280×720, 600 formas + 2 paths | ✅ **1,72 ms** de mediana (~581 FPS) |
| `fontdue` + `rustybuzz` | ✅ 31 glifos en 0,12 ms; shaping en 0,26 ms |
| **SDL2 + tiny-skia por FFI directo** (`-lSDL2-2.0`, sin crate `sdl2`) | ✅ ventana 1280×720, driver `dummy`; **presentación 0,37 ms** de mediana → ~2,1 ms por frame completo |
| `haiku 0.2.0` / `haiku-sys 0.2.0` | ⚠️ compilan; sin `BWindow`/`BView` |
| `cairocffi` (Python, para prototipos) | ✅ cairo 1.18.6, dibuja y guarda PNG |

## 3. Fases

### Fase 1 — Esqueleto que enciende (1 semana)
Ventana SDL2 + `TinySkiaBackend` con el trait implementado a medias y contando llamadas.
- **Criterio:** ventana que pinta 5.000 formas, responde a resize y a cierre, ≥30 FPS, sin fugas.

### Fase 2 — Carga del documento (3–5 días)
`op-pen-loader --no-default-features` sobre un `.op` real; contar nodos y ver qué features exige el formato.
- **Criterio:** el documento se parsea sin pérdida y `cargo tree` no muestra `skia-safe`.

### Fase 3 — Fidelidad de dibujo (2–4 semanas)
Primitivas, gradientes, clips, opacidad e imágenes; **texto** con `rustybuzz` + `swash` + `fontdb` leyendo `/boot/system/data/fonts` y caché de glifos.
- **Criterio:** comparación contra captura de la versión macOS; lo que difiera queda listado y aceptado.

### Fase 4 — Interacción (1 semana)
`SDL_Event` → `PointerEvent`/`WheelEvent`/`KeyEvent`/`Modifiers`; `SDL_TEXTINPUT` para ñ/á/ü; `SDL_GetClipboardText`; `SDL_DROPFILE` para soltar un `.op`.
- **Criterio:** navegar, acercar y desplazarse con ratón y teclado, y escribir acentos.

### Fase 5 — Producto (1 semana)
Empaquetado `.hpkg`, icono, asociación de `.op`, exportación PNG/SVG.
- **Criterio:** doble clic en un `.op` lo abre.

### Fase 6 — Decisión sobre edición
Solo si la Fase 4 quedó sólida; la edición se construye sobre `op-editor-core`, que ya existe. No es otro proyecto.

## 4. Sondas pendientes (≤ 1 día cada una, antes de comprometer una fase)

1. ✅ **HECHA** (`docs/sonda-1-compila.md`): `op-pen-loader --no-default-features` y `op-editor-ui` **compilan en Haiku** (1m 02s y 52,83s, exit 0) y el primero **no arrastra `skia-safe`**. Se necesita inicializar `vendor/jian`, `vendor/agent` y `vendor/casement`, porque Cargo resuelve todo el workspace antes de filtrar con `-p`.
2. Superficie exacta del trait `RenderBackend`/`Painter` (hay que clonar el submódulo `vendor/jian` para contarlo).
3. `swash` + `fontdb` en Haiku (calidad de texto con hinting).
4. `rustls`/`ring`/`aws-lc-rs` en Haiku — solo si hace falta red.
5. Rendimiento *end-to-end* con un `.op` real y texto mezclado, no solo la sonda sintética.

## 5. Riesgos

| Riesgo | Prob. | Mitigación |
|---|---|---|
| El trait `RenderBackend` es más grande de lo estimado | media | Fase 1 con stub que cuente llamadas antes de implementar |
| Texto sin la calidad de Skia | media | `swash` antes de escribir el motor de texto; criterio de aceptación acordado |
| `op-editor-ui` no compila por dependencias exóticas | media | la sonda 1 lo responde antes de empezar |
| El upstream cambia | alta | solo se añade un crate y se consume API pública; `rebase` periódico |

## 6. Fuera de alcance

- Portar Blender u OpenXTalk dentro de este árbol.
- Tocar `main` de repos ajenos o abrir PRs al upstream sin autorización.
- Prometer fechas de calendario: los rangos son de trabajo efectivo.
