# Rust en Haiku y viabilidad de compilar OpenPencil

**Fecha:** 2026-12-06
**Equipo medido:** ThinkPad un portátil x86_64 con Haiku R1/beta6 `hrev59866+101` (x86_64), `<IP-privada>:2225`
**Método:** sondas compiladas y ejecutadas en el propio Haiku (no estimaciones).

---

## 1. Veredicto en una línea

**Rust ya corre en Haiku** (compila y ejecuta binarios nativos hoy mismo). **OpenPencil no se puede compilar** en su estado actual: se detiene en Skia, y después le esperan winit y la GPU. No es un problema de Rust; es un problema de las bibliotecas C++ que OpenPencil usa para dibujar y abrir ventana.

---

## 2. Lo que sí funciona (medido hoy en el un portátil x86_64)

| Prueba | Resultado real |
|---|---|
| `cargo new` + `cargo run` (sin dependencias) | **`Hello, world!`** — compila y ejecuta |
| `serde_json` desde crates.io | compila sin errores |
| `tokio 1.54.1` + `mio 1.2.5` (features `full`) | **compila** en 15,74 s |
| `rustc` / `cargo` | **1.94.1** nativo, instalado con `pkgman install rust_bin` |
| Targets que declara el compilador | `x86_64-unknown-haiku`, `i686-unknown-haiku` |

Cadena de herramientas presente:

| Herramienta | Estado |
|---|---|
| gcc / g++ | **15.3.0** |
| make, cmake, ninja | presentes |
| binutils (`ld`, `ar`) | presentes |
| git, python3, perl | presentes |
| libGL (`/boot/system/lib/libGL.so.1`) | presente (Mesa) |
| SDL2 | instalado |
| **clang / clang++** | **NO instalado** |
| **binario `pkg-config`** | **NO** (el paquete `pkgconfig` figura instalado, pero no hay binario en `/boot/system/bin`) |
| **Skia** (cabeceras o `libskia`) | **ninguno** |
| ICD de Vulkan | **ninguno** |

**Conclusión parcial:** para programas Rust de consola, red o datos, Haiku hoy es un destino real, sin trucos. El `rustc` del depósito es nativo, así que no hace falta rustup ni cross-compilar desde la Mac.

---

## 3. Lo que falla (medido, con el error exacto)

### 3.1 winit (base de `casement`, el fork que usa OpenPencil)

```
error: could not compile `wayland-backend` (lib) due to 5 previous errors
  ... server_impl/common_poll.rs:31  method `dispatch_all_clients` not found
```

winit no tiene backend de ventanas para Haiku: `src/platform_impl/` solo contiene `android`, `ios`, `linux` (x11/wayland), `macos`, `windows`, `web`, `orbital`. En Haiku cae por el camino «unix» hacia Wayland y no compila.

### 3.2 Skia (`skia-safe`, del que depende `jian-skia`)

```
File ".../skia-bindings-0.158.0/skia/bin/fetch-gn", line 22
    OS = {'darwin':'mac','linux':'linux','linux2':'linux','win32':'windows','msys':'windows'}[sys.platform]
KeyError: 'haiku'
...
thread 'main' panicked: `skia/tools/git-sync-deps` failed
```

El propio script de Skia tiene una lista cerrada de sistemas operativos. Se detuvo **antes de compilar una sola línea de C++**, en la fase de descarga de dependencias.

En `skia-bindings` la detección de plataforma (`build_support/platform.rs:88-101`) también es una lista cerrada: emscripten, android, macOS, iOS, Windows (msvc/genérico), OpenHarmony, musl y Linux. Todo lo demás cae en `generic::Generic`, que pasa `target_os = haiku` a GN — un sistema que el build de Skia no conoce.

### 3.3 GPU

`jian-skia` ofrece tres backends gráficos por feature: `metal` (macOS), `d3d` (Windows) y `gl` (Linux, vía `khronos-egl`). **No existe backend para Haiku**, y no hay ICD de Vulkan instalado.

---

## 4. Anatomía de OpenPencil (0.8.6)

| Dato | Valor |
|---|---|
| Rust exigido | **1.94** (`rust-version`), edition 2021 — *compatible con el 1.94.1 del un portátil x86_64* |
| Crate que produce la app | `op-host-desktop`, descrito por sus autores como «winit + skia-safe binary … on **macOS / Linux / Windows**» |
| Framework de UI | `vendor/jian` → `jian-skia` → **`skia-safe 0.97.0`** |
| Ventana | `vendor/casement` = fork propio de **winit** (rama `op-file-open`) |
| Rutas con la palabra «haiku» en los tres repos | **0** (7.460 rutas en openpencil, 895 en jian, 287 en casement) |

Ninguno de los tres repositorios contempla Haiku: ni un `cfg(target_os = "haiku")`, ni una nota, ni un TODO.

---

## 5. Sí existe un precedente de Skia en Haiku (importante)

Búsqueda en el ecosistema: **no hay receta de Skia en haikuports** (revisado el árbol completo, 13.499 rutas: cero coincidencias).

Pero sí hay un trabajo reciente que compiló Skia **en Haiku arm64**:

- `felipedbene/Haiku-Graviton`, PR #816 (merged): «ports: build skia **m148** for Ladybird from args.gn».
- Describe cómo obtener `libskia.a` en Haiku: compilar con **clang**, `skia_use_fontconfig=true`, RTTI activado con `extra_cflags_cc += "-frtti"`, `-femulated-tls`, y ~776 objetos recompilados.

**Qué significa:** Skia en Haiku es posible, pero hoy es un trabajo de parcheo manual, sobre arm64, con clang y para Ladybird. No hay nada equivalente para x86_64 con `skia-safe` y bindgen. Es un donante de referencia, no una receta.

---

## 6. Qué haría falta para tener OpenPencil en Haiku

Son **tres** puertos, no uno:

| # | Puerto | Qué implica | Magnitud |
|---|---|---|---|
| 1 | **Skia → Haiku x86_64** | instalar clang, portar `fetch-gn`/`git-sync-deps`, enseñar Haiku a GN, resolver RTTI/TLS/fontconfig, empaquetar para `skia-safe` con bindgen | el más caro, y ya tiene precedente arm64 como guía |
| 2 | **Backend de ventana winit/casement** | event loop, `BWindow`, teclado (incluida ñ/acentos), IME, resize, DPI, monitores | meses; es exactamente lo que la skill de porting llama «la capa de plataforma» |
| 3 | **Superficie GPU** | no hay Metal ni D3D; habría que usar GL sobre Mesa (llvmpipe, software) o raster puro y medir FPS | semanas si el raster alcanza, más si se quiere GL |

Y después de eso: mantener un fork de Skia **y** un fork de winit para siempre, re-aplicando parches en cada actualización de OpenPencil (3.916 commits y subiendo).

---

## 7. Opciones ordenadas por coste/beneficio

| Opción | Qué da | Coste | Riesgo |
|---|---|---|---|
| **A. Usar OpenPencil en la Mac** (ya instalado / por MCP) y dejar Haiku para CLI | uso inmediato del producto | 0 | ninguno |
| **B. Probar `op-host-web-server` en Haiku** (host headless «GL-free» + bundle wasm en el navegador) | el editor, sin app nativa | días de sondeo: hay que verificar que sus dependencias (hyper/axum/tls) compilen en Haiku | WebPositive con WASM + CanvasKit/WebGL es improbable; Brave para Haiku no existe |
| **C. Portar solo `op-cli`** | el `op` de terminal | semanas | depende de `op-auth-bridge` y del stack HTTP/TLS |
| **D. Port nativo completo** | OpenPencil nativo en Haiku | meses de una persona + mantenimiento doble | alto: dos forks permanentes |

**Recomendación:** A para trabajar hoy; B como sondeo barato si el objetivo es «Haiku como estación de trabajo». C y D solo si Haiku es un objetivo estratégico y no una curiosidad: hoy ya hay dos ports grandes abiertos (OpenXTalk y Blender) y este sería el tercero, sobre una base que cambia cada semana.

---

## 8. Comandos usados (reproducibles)

```bash
# en el un portátil x86_64 (Haiku)
pkgman install -y rust_bin            # deja rustc/cargo 1.94.1 en /boot/system/bin
rustc --print target-list | grep haiku
cargo new base1 && cd base1 && cargo run
cargo add serde_json && cargo build
cargo add winit && cargo check        # falla en wayland-backend
cargo add tokio --features full && cargo check   # compila
cargo add skia-safe && cargo check    # falla: KeyError 'haiku' en fetch-gn
```

Acceso desde la Mac: `ssh -i <clave> -p <puerto> user@<host-haiku>`.
Nota: el sshd de Haiku rechaza conexiones de forma intermitente; reintentar es normal.
Nota 2: `scp` moderno falla contra este sshd (usa SFTP y no está disponible); hay que forzar `scp -O`.

---

# Anexo (misma fecha): ¿otro motor de dibujo en lugar de Skia?

## 9. Sí: tiny-skia, medido en el un portátil x86_64

**Skia no es «la ventana»: es el rasterizador** (formas, texto, imágenes, composición). Su sustituto
tiene que hacer lo mismo y ser llamable desde Rust.

`tiny-skia` 0.11.4 — port **puro en Rust** de un subconjunto de Skia, con la misma nomenclatura
(`Paint`, `Path`, `Transform`, `Pixmap`) — **compiló sin un solo parche** y se ejecutó:

| Prueba | Resultado real |
|---|---|
| Rasterizado 1280×720, 600 rectángulos + 2 paths con antialiasing | **1,72 ms de mediana → ~581 FPS** |
| Texto: `fontdue` 0.9, 31 glifos con ñ/á/é/ü/¿ | **0,12 ms** |
| *Shaping*: `rustybuzz` 0.20, texto latino + árabe | **0,26 ms**, 21 glifos |

Evidencia visual generada dentro de Haiku:

- `tiny_skia_haiku.png` — formas, rectángulos y curva.
- `tiny_skia_texto_haiku.png` — texto con acentos y signos, correctamente formados.

## 10. Los demás candidatos, con estado medido

| Motor | Estado en Haiku | Veredicto |
|---|---|---|
| **tiny-skia** | compila y corre (arriba) | **el sustituto real** |
| **fontdue + rustybuzz** | compilan y funcionan | resuelven el texto que tiny-skia no trae |
| **resvg/usvg** | sobre tiny-skia | importar/exportar SVG |
| **Cairo 1.18.6** | **ya instalado** en el sistema (`cairo`, con `cairo_devel`) | viable, pero binding en C |
| **AGG 2.7.0** | receta `x11-libs/agg` | es el rasterizador interno de `app_server`: no es API pública |
| **vello / wgpu** | necesita Vulkan/Metal/DX12 | **no**: Haiku no tiene ICD de Vulkan |
| **femtovg** | 2D sobre OpenGL | posible, pero solo GL por software (llvmpipe) |
| **Qt QPainter** | `qt6_base 6.10.3` en el depósito, **sin QPA** (plugin de plataforma) en haikuports | no para una app Rust |
| **Qt3D** | receta `qt6_3d 6.10.3` | **no es un sustituto**: es un grafo de escena 3D sobre OpenGL |
| **Excalidraw** | app web (TS + React sobre canvas 2D), 0 archivos Rust, 0 Skia | no es un motor de dibujo |

## 11. Lo que cuesta cambiar el rasterizador

No es la API de dibujo. Es el adaptador: en OpenPencil, `jian-skia` son **43 archivos (28 `.rs`,
~5.800 líneas)** y **15 de sus 55 crates** nombran `skia` en su `Cargo.toml`.
Y la ventana sigue aparte: el crate `haiku 0.2.0` **compila**, trae `Application`, `Looper`,
`Message`, `Messenger` y `Roster`, pero **no trae `BWindow` ni `BView`** — habría que usar
`haiku-sys 0.2.0` (C-API crudo) o escribir el binding del Interface Kit.

Traducción: el muro nº 1 (Skia) tiene salida barata y ya probada. El muro nº 2 (ventana) sigue en pie.

