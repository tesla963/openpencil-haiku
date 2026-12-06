# Revisión cruzada del plan (Antigravity)

**Autor:** Antigravity — sesión de chat Orca `9d22006e`, modelo Gemini 4 Neon, effort Medium
**Encargo:** evaluar el plan v1 y decir dónde está mal, sin implementar ni commitear
**Fecha:** 2026-12-06

---

### 1. Veredicto

**El plan no es ejecutable tal cual; requiere replanteamiento arquitectónico antes de escribir código.** El diagnóstico base de Lisa sobre los muros en Haiku es sólido, pero el plan tiene tres errores materiales que cambian la ruta: (1) `op-host-web-server` (Ruta C) **sí** enlaza `skia-safe` y falla igual; (2) el puente de ventana no puede ser un `.c` con `gcc` ni salir de `haiku-sys`, mientras que **SDL2 ya está instalado** y no se evaluó; y (3) el upstream **ya tiene desacoplado** el renderizado y el parseo sin Skia (`op-pen-loader` sin `default-features` + `op-editor-ui` sobre el trait `RenderBackend`), por lo que reescribir un visor desde cero en Ruta A es trabajo duplicado e innecesario.

---

### 2. Errores y omisiones

1. **Ruta C (`op-host-web-server`) NO es Skia-free — el plan confunde «GL-free» con «sin Skia».**
   - *Respaldo:* [PLAN-OpenPencil-Haiku.md]( afirma que `op-host-web-server` «no toca render ni ventanas». Sin embargo, en el upstream `crates/op-host-web-server/Cargo.toml` enlaza incondicionalmente `op-host-services`, y `crates/op-host-services/Cargo.toml` declara `skia-safe = { version = "0.97.0", default-features = false, features = ["binary-cache", "textlayout", "pdf"] }` (además de `op-render-export` y `op-pen-loader` con `default` features = `skia-measure`). Solo evita `skia-safe/gl` y `winit`; en Haiku chocará con el mismo `KeyError: 'haiku'` en `skia/bin/fetch-gn`.

2. **Error técnico en Fase 1.1 y 1.2: `haiku-sys 0.2.0` no tiene Interface Kit y un puente a `BWindow`/`BView` no puede ser C (`haiku_bridge.c` + `gcc`).**
   - *Respaldo:* [PLAN-OpenPencil-Haiku.md]( propone consultar `haiku-sys 0.2.0` por `BWindow`/`BView`/`BBitmap`/`BMessage` y, como plan B, escribir `haiku_bridge.c` con `gcc`.
   - *Realidad:* `haiku-sys 0.2.0` solo cubre el Kernel Kit (C-API: areas, ports, threads, attributes, images). Los headers de `/boot/system/develop/headers/interface` (`Window.h`, `View.h`, `Bitmap.h`) y `app` (`Application.h`, `Message.h`) son **C++** (`class BWindow`, herencia virtual). Un `.c` compilado con `gcc` no puede incluirlos: el puente debe ser **C++** (`haiku_bridge.cpp`, compilado con `g++` / `cc::Build::new().cpp(true)` y enlazado con `-lbe` y `-lstdc++`) exponiendo una API `extern "C"` a Rust, además de gestionar `LockLooper()`/`UnlockLooper()` y el hilo propio de `BApplication`.

3. **Omisión del atajo más obvio para el muro de ventana: SDL2 ya está instalado en el portátil de pruebas.**
   - *Respaldo:* [00-viabilidad-medida.md]( y [PLAN-OpenPencil-Haiku.md]( confirman que `SDL2` está instalado en el sistema, pero el plan ni lo menciona en la Fase 1.
   - *Impacto:* El backend Haiku de SDL2 ya implementa `BApplication`, `BWindow`, `BView`, `BBitmap`, resize, teclado con `SDL_TEXTINPUT` (UTF-8 / tildes / ñ), ratón, rueda, portapapeles de texto y *drag & drop* (`SDL_DROPFILE`). Escribir un wrapper C++ propio del Interface Kit antes de validar el producto añade semanas de riesgo innecesario.

4. **Omisión arquitectónica mayor en el upstream: el desacople sin Skia ya existe.**
   - *Respaldo:* [PLAN-OpenPencil-Haiku.md]( propone en Ruta A «aislar el parseo de `.op` (`op-pen-loader`)» y escribir un visor nuevo de ~2.000 líneas que mapee primitivas a `tiny-skia`, y en Ruta B «tocar los 15 crates con Skia y ~5.800 líneas de `jian-skia`».
   - *Realidad verificada en los `Cargo.toml` del upstream:*
     - `crates/op-pen-loader/Cargo.toml` **ya** tiene `default-features = false` (desactiva `skia-measure` y usa el backend de estimación de `jian-core`, sin enlazar `jian-skia` ni `skia-safe`). Así lo consumen `op-cli`, `op-host-web` y `op-web-sdk`. La Fase 2.1 ya está resuelta upstream.
     - `crates/op-editor-core/Cargo.toml` y `crates/op-editor-ui/Cargo.toml` son **Rust puro / `wasm32-clean`** (cero Skia, cero winit; en targets no-wasm `op-editor-ui` añade solo `resvg = "0.48"` con `default-features = false`, que es Rust puro sobre `tiny-skia`).
     - `op-editor-ui` ya contiene `CanvasViewport`, `LayoutScene`, `layout_scene_hit`, `svg_export` y todos los widgets del editor, pintando a través del trait `RenderBackend` (que en `crates/op-editor-core/src/render_backend.rs` es un re-export de `jian_widgets::painter::Painter`). Implementar ese trait sobre `tiny-skia` evita reescribir un renderizador paralelo de `.op` y sirve directamente para Ruta A **y** para un eventual editor.

5. **El benchmark de `tiny-skia` (1,72 ms) mide solo rasterizado sintético en memoria y omite cuellos reales.**
   - *Respaldo:* [00-viabilidad-medida.md]( y [PLAN-OpenPencil-Haiku.md](
   - *Qué falta:*
     - `tiny-skia::Pixmap` usa **RGBA premultiplicado**; Haiku `BBitmap` (`B_RGBA32` en x86_64 little-endian) usa **BGRA**, lo que implica swizzle por píxel cada frame (~3,7 MB en 1280×720) más la copia hacia `app_server`.
     - Documentos `.op` reales usan capas con opacidad/blend (que en `tiny-skia` requieren asignar y componer `Pixmap` intermedios), clips anidados, imágenes escaladas y texto. 600 rectángulos planos no predicen ese coste.
     - En `crates/op-editor-core/src/render_backend.rs` los autores documentan que `RenderBackend::measure_text` es ciego a la familia de fuente y que el UI mide con familias nombradas (`system-ui`); sin resolución real de fuentes del sistema en Haiku (`/boot/system/data/fonts`), los textos se medirán mal y se recortarán.

6. **Dependencia del entorno rota no reflejada en la ruta crítica: falta el binario `pkg-config`.**
   - *Respaldo:* [00-viabilidad-medida.md]( reporta que `pkgconfig` figura instalado pero **no hay binario en `/boot/system/bin`**. Cualquier `build.rs` que invoque `pkg-config` (p. ej. bindings a `SDL2` o `fontconfig`) fallará antes de compilar si no se arregla o se enlaza sin `pkg-config`.

7. **Crítica a la estimación de esfuerzo (visor 3–6 semanas; editor 4–8 meses):**
   - **Visor (3–6 semanas):** *Optimista* si se ejecuta el plan literal (puente C++ `BWindow` desde cero + reimplementar todo el render `.op` a mano + texto + `.hpkg` → más cerca de **5–8 semanas**). *Creíble o incluso holgada* (**2–4 semanas**) si se adopta el atajo correcto: SDL2 + `op-pen-loader` (`--no-default-features`) + `op-editor-ui` sobre un `TinySkiaBackend` implementando `RenderBackend`.
   - **Editor (4–8 meses):** *Depende del alcance.* Si se intenta paridad total con `op-host-desktop` (exportación PDF vía Skia, `op-host-services`, agentes/TLS, IME completo, filtros Skia, fork de `casement`/`jian-skia`), 4–8 meses se queda **corto** y deja un fork insostenible. En cambio, un **editor local funcional** (canvas + paneles + guardar `.op`, sin daemon AI ni exportación Skia-PDF) reutilizando `op-editor-core` + `op-editor-ui` sobre `RenderBackend` + SDL2 es viable en **2–4 meses**, porque la lógica del editor ya es Rust puro.

---

### 3. Salidas por muro

| Muro | Atajo concreto | Coste | Qué se pierde | Sonda mínima (qué probar primero) |
|---|---|---|---|---|
| **Skia → tiny-skia** | No tocar `jian-skia` ni reescribir el parser/escena: implementar `RenderBackend` (`jian_widgets::painter::Painter`) sobre `tiny-skia` y consumir `op-pen-loader` (`default-features = false`) + `op-editor-ui`. | 1–2 semanas (primitivas base) + 1–2 semanas (fidelidad/casos borde) | Blur gaussiano real, filtros/shaders avanzados, blend modes exóticos, exportación PDF de Skia, paridad exacta de AA. | En el portátil de pruebas, compilar `op-pen-loader --no-default-features` + `op-editor-ui` con un `RenderBackend` vacío (stub) que cargue un `.op` real y cuente llamadas de pintado (1–2 días). |
| **Ventana Haiku** | Usar **SDL2** (ya instalado en el portátil de pruebas) con un binding mínimo a `libSDL2` (`SDL_CreateWindow` + textura/superficie software) en lugar de escribir un puente C++ propio a `BWindow`/`BView`. | 2–4 días (vs. 2–3 semanas con puente C++ nativo) | Integración nativa fina del Interface Kit (`BMenuBar` nativa, `BFilePanel` nativo — invocables aparte si hace falta). | Binario Rust de ~80 líneas enlazado a `libSDL2` que abre ventana 1280×720, vuelca un `tiny_skia::Pixmap` en bucle con `resize` y cierre limpio, midiendo FPS reales (1 día). |
| **GPU / CPU** | Rasterizado 100% CPU con `tiny-skia` + **repintado bajo demanda** (*dirty flag*, sin bucle a 60 FPS en reposo) + caché del framebuffer del lienzo durante pan/zoom. Descartar GL por `llvmpipe` y Vulkan software. | 0 días (dirty-repaint) / 3–5 días (caché de pan/zoom) | 60 FPS sostenidos en pan/zoom continuo sobre documentos muy densos o animaciones constantes del canvas. | Medir tiempo *end-to-end* en el portátil de pruebas con un `.op` real (render `tiny-skia` + swizzle RGBA→BGRA si aplica + blit SDL2) para conocer los ms reales antes de optimizar (1–2 días). |
| **Texto** | `rustybuzz` (shaping) + `swash` (rasterizado con mejor soporte de hinting que `fontdue`) + `fontdb` leyendo `/boot/system/data/fonts` + caché de glifos. Implementar `jian_core::MeasureBackend` con el mismo motor. | 1–2 semanas | Paridad exacta de *line-breaking*, *font fallback* y scripts bidi/CJK/emoji a color respecto a Skia `Paragraph`. | Compilar `fontdb` + `swash` + `rustybuzz` en Haiku cargando fuentes reales del sistema, medir y pintar un bloque multilínea con acentos/ñ y comparar contra captura macOS (2 días). |
| **Input** | Traducir `SDL_Event` directamente a `jian_core::gesture` (`PointerEvent`, `WheelEvent`, `KeyEvent`, `ImeEvent`, `Modifiers`) que `op-editor-ui` ya consume; usar `SDL_TEXTINPUT`, `SDL_GetClipboardText` y `SDL_DROPFILE`. | 3–5 días (1–2 días si es solo navegación del visor) | IME CJK *in-place* con ventana de candidatos posicionada, portapapeles de imágenes PNG crudas (requeriría micro-helper `BClipboard` C++), gestos nativos de trackpad. | En la misma ventana SDL2 de prueba, registrar ratón, rueda, modificadores, `ñ`/`á`/`ü` vía `SDL_TEXTINPUT`, pegar texto y soltar un `.op` en la ventana (1 día). |

---

### 4. Las 6 decisiones

1. **¿Backend nuevo `jian-haiku` o reemplazo de Skia en `jian-skia`?**
   - **Recomendación:** Ninguno en `jian-skia`. Crear un backend nuevo (p. ej. `op-backend-tiny-skia`) que implemente directamente **`RenderBackend` (`jian_widgets::painter::Painter`)** y `jian_core::MeasureBackend`. No toca `jian-skia`, no toca los 15 crates con Skia, no rompe macOS/Windows/Linux y reutiliza `op-editor-ui` intacto.

2. **¿`haiku-sys`, wrapper C propio, o los dos?**
   - **Recomendación:** **Ninguno para empezar: usar SDL2** (ya instalado). `haiku-sys 0.2.0` no expone `BWindow`/`BView`, y un wrapper propio tendría que ser **C++** (`g++` + `-lbe`), no C. Solo añadir un micro-wrapper C++ después si falta algo concreto que SDL2 no dé (como `BFilePanel` o portapapeles de imágenes).

3. **Filtros y desenfoques: ¿implementar en CPU (costoso) o degradar explícitamente?**
   - **Recomendación:** **Degradar explícitamente** desde el día 1 (renderizar sin el efecto y registrar un aviso no bloqueante). Solo implementar aproximaciones rápidas en CPU (como *box blur* de 3 pasadas para sombras) si los `.op` reales de uso diario resultan ilegibles sin ellas.

4. **Ruta C (`op-host-web-server`): ¿qué dependencias impiden compilar en Haiku y vale una sonda?**
   - **Recomendación:** **No hacer sonda tal cual.** El primer muro no es TLS (`reqwest` usa `rustls-tls`, que además puede arrastrar `ring` o `aws-lc-rs`), sino que `op-host-web-server` → `op-host-services` **enlaza `skia-safe 0.97.0` incondicionalmente** (`binary-cache`, `textlayout`, `pdf`). Sin arrancar `skia-safe` de `op-host-services` no compila, y aun si compilara, WebPositive con WASM + CanvasKit es un riesgo alto sin verificar.

5. **¿Se justifica el editor completo o el producto Haiku es visor + exportador?**
   - **Recomendación:** **Visor + exportador (PNG/SVG) primero, construido sobre `op-editor-ui` + `TinySkiaBackend` + SDL2.** La ventaja clave de corregir la arquitectura es que el visor **no es código desechable**: si rinde bien en el portátil de pruebas, activar la edición local sobre `op-editor-core` + `op-editor-ui` es una extensión incremental, no un proyecto aparte de 6 meses.

6. **GPU: ¿hay alguna vía real de aceleración en Haiku (lavapipe, llvmpipe) que cambie el cálculo de FPS?**
   - **Recomendación:** **No.** Tanto `llvmpipe` (OpenGL) como `lavapipe` (Vulkan, sin ICD instalado) corren **en CPU**. Meter una capa de shaders por software encima de CPU para gráficos vectoriales 2D añade sobrecarga de compilación/copia frente a rasterizar directo con `tiny-skia` + repintado bajo demanda. Sin aceleración GPU real por hardware en Haiku, CPU directo con `tiny-skia` es la opción más rápida y predecible.

---

### 5. Lo que no lograste determinar

1. **Superficie exacta del trait `jian_widgets::painter::Painter` (`RenderBackend`):** `vendor/jian` es un submódulo que no está presente localmente en este workspace y no se inspeccionó su código fuente. No sé cuántos métodos tiene exactamente `Painter` ni cuán complejos son sus contratos de texto/imágenes/efectos; eso puede mover la estimación de `TinySkiaBackend` en ±1–2 semanas.
2. **Compilación real de `op-editor-ui` y `op-pen-loader --no-default-features` en `x86_64-unknown-haiku`:** No tengo acceso al portátil de pruebas para ejecutar `cargo check`. Aunque por sus `Cargo.toml` son Rust puro (`wasm32-clean` + `resvg`), no pude verificar que ninguna dependencia transitiva (como `accesskit 0.24` o `taffy`) tenga `cfg` de SO que excluyan Haiku.
3. **Estado del paquete `pkgconfig` y enlace real de `libSDL2` desde Rust en el portátil de pruebas:** No pude inspeccionar por qué falta el binario `pkg-config` en `/boot/system/bin` ni probar si el crate `sdl2` (o FFI directo contra `-lSDL2`) enlaza sin fricción en ese Haiku.
4. **Compilación de `swash`, `fontdb` y la pila TLS (`rustls` / `ring` / `aws-lc-rs`) en Haiku:** No se han medido en el portátil de pruebas; `ring` y `aws-lc-rs` suelen ser problemáticos en targets Tier 3 como Haiku.
5. **Rendimiento real *end-to-end* en el portátil de pruebas con un `.op` real:** No hay mediciones con texto mezclado, capas con opacidad, clips anidados, conversión RGBA→BGRA y presentación en pantalla; todo cálculo actual parte de la sonda sintética de 600 rectángulos en memoria.

---

## Verificación independiente de esta revisión

Cada objeción se comprobó contra el árbol del upstream y contra el Haiku de pruebas. Resultado:

| Objeción | Veredicto | Evidencia |
|---|---|---|
| `op-host-web-server` enlaza Skia | **CONFIRMADO** | `op-host-services/Cargo.toml` declara `skia-safe = { version = "0.97.0", default-features = false, features = ["binary-cache","textlayout","pdf"] }`, y `op-host-web-server` depende de `op-host-services` |
| `haiku-sys` no trae Interface Kit y el puente debe ser C++ | **CONFIRMADO** | `haiku-sys 0.2.0`: 566 líneas, solo Kernel Kit; 0 menciones a `Window`/`View`/`Bitmap`. `BWindow`/`BView` son clases C++ |
| SDL2 ya está instalado | **CONFIRMADO y ampliado** | `libsdl2_devel` presente, `SDL.h` en `/boot/system/develop/headers/SDL2`, `libSDL2-2.0.so.0.3200.10` (2.32.0). **Sonda propia**: Rust enlaza por FFI directo con `-lSDL2-2.0` sin crate `sdl2`; ventana 1280×720 y presentación de un `Pixmap` de tiny-skia en **0,37 ms** de mediana |
| No pudo medir `swash`, `fontdb`, el trait `Painter` ni el rendimiento end-to-end | **CIERTO** | son las sondas 1–5 del plan v2, pendientes por diseño |

Conclusión: sus tres objeciones materiales se sostienen y el plan v2 las incorpora. Sus datos de estado sobre el sistema (versiones, rutas) no se usaron sin comprobar.
