# Plan para compilar OpenPencil en Haiku

**Autor:** Lisa (Hermes) para el responsable Matsufuji
**Fecha:** 2026-12-06
**Estado:** propuesta para revisión cruzada por Antigravity
**Base:** mediciones hechas en el propio Haiku (un portátil x86_64, R1/beta6 `hrev59866+101`, x86_64), no estimaciones.

---

## 0. Resumen para decidir en 30 segundos

OpenPencil no se puede compilar hoy en Haiku. No falla una cosa: fallan **tres**, y en cadena.

| Muro | Qué es | Estado medido | Salida |
|---|---|---|---|
| **1. Skia** | rasterizador C++ (formas, texto, imágenes) | `KeyError: 'haiku'` en `skia/bin/fetch-gn`; se detiene antes de compilar C++ | **tiny-skia** (port puro Rust) — probado: 1,72 ms/frame |
| **2. Ventana** | `winit`/`casement` (fork propio de winit) | `wayland-backend` no compila; winit no tiene backend Haiku | crate `haiku` compila pero **sin `BWindow`/`BView`**; hay que usar `haiku-sys` o FFI propio |
| **3. GPU** | Metal / D3D / GL | no hay Metal ni D3D; sin ICD de Vulkan, solo GL por software (llvmpipe) | rasterizado en CPU con tiny-skia (*software rendering*) |

Lo que **sí** funciona ya: `rustc`/`cargo` 1.94.1 nativo, `serde_json`, `tokio`, `tiny-skia`, `fontdue`, `rustybuzz`, `haiku` 0.2.0.

**La conclusión incómoda:** el editor completo es un proyecto de meses. Un **visor/exportador `.op`** —leer el documento y pintarlo, sin edición ni agentes— es un proyecto de semanas y usa exactamente las mismas piezas ya probadas. Empieza por el visor; el editor se decide después de tener el visor funcionando.

---

## 1. Línea base medida (Fase 0, ya hecha)

Equipo: ThinkPad un portátil x86_64, Haiku R1/beta6 `hrev59866+101`, x86_64, acceso `ssh -i <clave-ssh> -p 2225`.

| Prueba | Resultado real |
|---|---|
| `cargo new` + `cargo run` | `Hello, world!` |
| `serde_json` (registro crates.io) | compila |
| `tokio 1.54.1` + `mio 1.2.5` (`features full`) | compila en 15,74 s |
| `winit` | **falla**: `could not compile wayland-backend`, `dispatch_all_clients not found` |
| `skia-safe` | **falla**: `KeyError: 'haiku'` en `skia/bin/fetch-gn` línea 22 |
| `tiny-skia 0.11.4` | **compila sin parches**; 1280×720 con 600 formas + 2 paths: **1,72 ms** de mediana (~581 FPS) |
| `fontdue 0.9` | 31 glifos (ñ á é ü ¿) en **0,12 ms** |
| `rustybuzz 0.20` | shaping latino + árabe, 21 glifos en **0,26 ms** |
| crate `haiku 0.2.0` | **compila en 2,8 s**; expone `Application`, `Looper`, `Message`, `Messenger`, `Roster`; **no** `BWindow`/`BView` |
| `haiku-sys 0.2.0` | compila (bindings al C-API) |

Cadena del sistema: gcc 15.3.0, make, cmake, ninja, git, python3 3.14.7, binutils, Mesa/libGL, SDL2, cairo 1.18.6 instalado.
Falta: **clang/clang++**, binario **pkg-config**, Skia, ICD de Vulkan.

---

## 2. Anatomía del upstream (lo que hay que tocar)

OpenPencil 0.8.6, Rust 1.94 (`rust-version`), edition 2021 → **el compilador del un portátil x86_64 sirve tal cual**.

| Pieza | Dato |
|---|---|
| Crates en el workspace | 55 |
| Crates que nombran `skia` en su `Cargo.toml` | **15** |
| `vendor/jian` → `jian-skia` | 43 archivos, 28 `.rs`, ~5.800 líneas (sin tests) |
| Backends de `jian-skia` | `metal` (macOS), `d3d` (Windows), `gl` (Linux vía `khronos-egl`) — **ninguno para Haiku** |
| Ventana | `vendor/casement`, fork de `winit` (rama `op-file-open`) |
| Rutas con «haiku» en openpencil/jian/casement | **0** de 7.460 / 895 / 287 |
| Crates que producen binarios | `op-host-desktop` (app), `op-cli` (`op`), `op-host-web-server` (headless «GL-free»), `op-mcp` |

---

## 3. Tres rutas posibles

### Ruta A — Visor/exportador `.op` nativo (recomendada para empezar)
Leer `.op` (JSON) y pintarlo con tiny-skia en una `BWindow`, sin edición, sin agentes, sin MCP.
- **Toca:** `op-pen-loader` (parseo) + un binario nuevo de ~2.000 líneas + FFI de ventana.
- **No toca:** jian, casement, los 15 crates con Skia.
- **Riesgo:** bajo. Si el visor sale, se gana el 60% del valor («ver mis diseños en Haiku»).
- **Duración estimada:** 3–6 semanas de trabajo efectivo.

### Ruta B — Editor nativo completo
Reemplazar Skia por tiny-skia en `jian-skia` y escribir backend de ventana y de input.
- **Toca:** los 15 crates, ~5.800 líneas de adaptador, más input/IME/clipboard/drag&drop.
- **Riesgo:** alto (pierde funciones que Skia da gratis: filtros, blend avanzados, codecs).
- **Duración estimada:** 4–8 meses de una persona, y mantenimiento de un fork permanente.

### Ruta C — Servidor web headless + navegador
Compilar `op-host-web-server` (dice ser «GL-free») y usar el bundle wasm en un navegador.
- **A favor:** no toca render ni ventanas.
- **En contra:** hay que verificar que sus dependencias (hyper/axum, TLS) compilen en Haiku; y en Haiku el navegador es WebPositive (WebKit), donde WASM + CanvasKit es dudoso. Brave no existe para Haiku.
- **Duración estimada:** 1–2 semanas de sondeo, resultado incierto.

**Orden propuesto:** A (valor real) → C en paralelo como sondeo barato → B solo si A demuestra que el render y la ventana aguantan.

---

## 4. Fases del proyecto (Ruta A primero)

### Fase 1 — Puente de ventana (la que decide todo)
Objetivo: una `BWindow` que muestre un `BBitmap` con píxeles generados por tiny-skia, a ≥30 FPS.
- 1.1 Probar `haiku-sys 0.2.0`: ¿expone `BWindow`, `BView`, `BBitmap`, `BMessage`? ¿Se puede crear un `BBitmap` sobre memoria propia (`B_BITMAP_ACCEPT_NON_CONTIGUOUS` / `SetBits`)?
- 1.2 Si no alcanza: escribir un wrapper C de ~300 líneas (`haiku_bridge.c`) compilado con gcc y enlazado desde Rust (`build.rs` + `cc` crate). Los headers están en `/boot/system/develop/headers/interface`.
- 1.3 Entregable: `visor-haiku` que abre ventana, pinta el pixmap, responde a resize y a `B_QUIT_REQUESTED`. Medir FPS real.
- **Criterio de aceptación:** ventana 1280×720 con 5.000 formas, ≥30 FPS sostenidos, sin fugas al cerrar.

### Fase 2 — Carga del documento `.op`
- 2.1 Aislar el parseo de `.op` (PenDocument) de las dependencias gráficas.
- 2.2 Entregable: `op-inspect` que imprime la estructura (nodos, estilos, jerarquía) sin dibujar.
- **Criterio:** un `.op` real de OpenPencil se parsea sin pérdida (comparar conteo de nodos).

### Fase 3 — Render del documento
- 3.1 Mapear cada primitiva del formato a tiny-skia: rect, elipse, path, gradientes, stroke, opacidad, clip, imágenes.
- 3.2 Texto: `rustybuzz` (shaping) + `fontdue` (rasterizado) + caché de glifos. Ojo: sin hinting/subpixel como Skia; decidir política.
- 3.3 Degradaciones explícitas para lo que tiny-skia no tiene (desenfoques, filtros, blend exóticos): dibujar sin el efecto y avisar, nunca fallar.
- **Criterio:** un documento de referencia se ve «igual a ojo» contra la captura de la versión macOS; medir diferencia por píxel donde se pueda.

### Fase 4 — Empaquetado y uso
- 4.1 `.hpkg` con `hpkg`/`haikuporter` (o script propio de empaquetado).
- 4.2 Icono, `rdef`, asociación de archivos `.op`.
- **Criterio:** doble clic en un `.op` abre el visor.

### Fase 5 — Decisión sobre el editor
Con el visor funcionando y números en mano, decidir si se acomete Ruta B (edición) o se queda como visor + exportador (PNG/SVG/PDF) que es útil por sí solo.

---

## 5. Decisiones abiertas (para Antigravity)

1. **¿Backend nuevo `jian-haiku` o reemplazo de Skia en `jian-skia`?** Mi propuesta: backend nuevo detrás del trait `RenderBackend` que `op-editor-ui` ya define, para no romper macOS/Windows/Linux.
2. **¿`haiku-sys`, wrapper C propio, o los dos?** El wrapper C tiene menos riesgo de bloqueo por un crate de 4.000 descargas.
3. **Filtros y desenfoques:** ¿implementar en CPU (costoso) o degradar explícitamente?
4. **Ruta C:** ¿qué dependencias de `op-host-web-server` pueden impedir la compilación en Haiku (TLS, `ring`, `aws-lc`)? ¿Vale una sonda?
5. **¿Se justifica el editor completo** o el producto Haiku es visor + exportador?
6. **GPU:** ¿hay alguna vía real de aceleración en Haiku (Vulkan por software como lavapipe dentro de Haiku, GL por llvmpipe) que cambie el cálculo de FPS?

---

## 6. Riesgos y mitigaciones

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| `BWindow` desde Rust es más caro de lo previsto | media | wrapper C de por medio; el C siempre compila con gcc 15.3 |
| tiny-skia no alcanza 30 FPS con documentos grandes | media | medir con 10.000 nodos antes de prometer; si falla, `BView` + `DrawBitmap` por regiones |
| Texto de calidad insuficiente (sin hinting) | media | probar `swash` (usa hinting y subpixel) antes de escribir el render de texto |
| El upstream cambia y rompe el adaptador | alta | rama propia, sin tocar `main`, con `git rebase` periódico; documentar el punto de enganche |
| Faltan `clang` y `pkg-config` y algún `build.rs` los exige | media | `pkgman install clang pkgconfig` (verificar nombres exactos en el depósito) |

---

## 7. Lo que NO se va a hacer en este proyecto

- Portar Blender, OpenXTalk u otro proyecto dentro de este árbol.
- Tocar `main` de ningún fork ajeno, ni abrir PRs al upstream sin autorización de el responsable.
- Prometer fechas: los rangos son de trabajo efectivo, no de calendario.
- Instalar nada en el Haiku sin que quede escrito en el informe qué se instaló y por qué.
