# Sonda 1 — ¿compilan `op-pen-loader` y `op-editor-ui` en Haiku?

**Fecha:** 2026-12-06
**Ejecutada por:** Antigravity (sesión Orca `6f8ff99d`, Gemini 4 Neon Medium)
**Verificada por:** Lisa, re-ejecutando los checks en el Haiku (no se aceptó su registro sin comprobar)

## Resultado

**Sí compilan, y `op-pen-loader` deja de arrastrar Skia.** La arquitectura del plan v2 se sostiene.

| Comando | Exit | Detalle |
|---|---:|---|
| `cargo check -p op-pen-loader --no-default-features` | **0** | `Finished dev profile in 1m 02s` |
| `cargo tree -p op-pen-loader --no-default-features \| grep -ci skia` | — | **0 coincidencias** |
| `cargo check -p op-editor-ui` | **0** | `Finished dev profile in 52.83s` |
| `cargo tree -p op-editor-ui \| grep -i skia` | — | solo `tiny-skia 0.12.0` (nunca `skia-safe`) |

Entorno: Haiku R1/beta6 `hrev59866+101` x86_64, `rustc`/`cargo` 1.94.1, upstream en `638fd3b`.
**Sin instalar paquetes y sin aplicar parches.**

## El tropiezo que hay que conocer

El primer intento falló, y el error es instructivo:

```
error: failed to get 'agent' as a dependency of package 'op-host-services v0.8.6'
  failed to read '/boot/home/sonda1/openpencil/vendor/agent/crates/agent/Cargo.toml'
```

Cargo resuelve **todos** los miembros del workspace antes de filtrar con `-p`, así que no basta con el
submódulo `vendor/jian`: hay que inicializar también `vendor/agent` y `vendor/casement`.

```bash
git clone --depth 1 https://github.com/ZSeven-W/openpencil.git
cd openpencil
git submodule update --init --depth 1 vendor/jian vendor/agent vendor/casement
```

## Hallazgo colateral importante

`op-editor-ui` ya trae **`tiny-skia 0.12.0`** en su árbol, a través de `resvg 0.48.1`. Es decir: el
rasterizador que el plan propone usar como backend **ya está en el árbol de dependencias de la UI**.
Añadir `op-backend-tiny-skia` no introduce una familia de librerías nueva, sino la que el proyecto ya
usa para rasterizar SVG.

Versiones confirmadas: `accesskit 0.24.1`, `taffy 0.5.2`, `resvg 0.48.1`, `tiny-skia 0.12.0`.

## Verificación independiente (Lisa)

Ejecutado en el mismo Haiku, **desde un `target-dir` vacío** para no heredar artefactos:

```
cargo check -p op-pen-loader --no-default-features --target-dir /boot/home/sonda1/verify
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1m 02s
```

Y `cargo tree -p op-pen-loader --no-default-features | grep -ci skia` → `0`.
Se confirmaron también las versiones de `accesskit`, `taffy`, `resvg` y `tiny-skia` en el árbol de la UI.

## Lo que esta sonda NO prueba

1. **Codegen y enlazado**: solo se hizo `cargo check`. Falta `cargo build` real, donde `psm`/`stacker`
   (arrastrados por `serde_stacker`) tienen que enlazar.
2. **Ejecución**: ningún `.op` real parseado en runtime, ningún test corrido.
3. **La superficie del trait `RenderBackend`/`Painter`** (sonda 2) — sigue siendo la incógnita que decide
   el tamaño de la Fase 1.
4. **Texto con `swash`/`fontdb`** (sonda 3) y **rendimiento end-to-end** (sonda 5).

## Consecuencia para el plan

La Fase 2 (carga del documento) queda **desbloqueada y validada**: el parseo compila en Haiku sin Skia.
La Fase 1 sigue condicionada a la sonda 2, que es la que dice cuántas funciones hay que implementar en el
backend nuevo. Siguiente paso recomendado: **sonda 2** (contar la superficie de `RenderBackend`/`Painter`
clonando `vendor/jian`) y **sonda 3** (texto) en la misma sesión.
