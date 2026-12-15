# Higgsfield — motor de imagen y video de Aurora

## Estado de la conexión (revisado 2026-12-15)
| Ítem | Estado |
|---|---|
| Conector instalado | **Higgsfield (solo lectura)**: catálogo de modelos, saldo e historial |
| Generar / editar / subir medios | ❌ Requiere el **conector completo** → https://higgsfield.ai/mcp?tab=claude |
| Workspace | Personal (seleccionado) |
| Plan / créditos | Plus · **60 créditos** |
| Generaciones previas | Ninguna |

> Mientras solo esté el conector de lectura, Prisma y Lumen dejan **prompts listos para ejecutar** (modelo + parámetros + prompt) en `agencia/entregables/<cliente>/`. Cuando esté el conector completo, Aurora los ejecuta previa aprobación del gasto de créditos.

## Qué modelo usar (enrutamiento)
| Necesidad | Modelo (`id`) | Por qué |
|---|---|---|
| Foto de producto / packshot desde foto real | `seedream_5_5` (default `auto`) con `image_references` | Edita a partir de referencias, PNG con fondo transparente |
| Anuncio de producto para redes en un clic | `marketing_studio_image` | Formato de anuncio social listo |
| Anuncio DTC con kit de marca | `ms_image` + `brand_kit_id` | Usa logo, colores y tono del kit (requiere crear el kit y elegir un `style_id`) |
| Logo, íconos, piezas vectoriales con paleta exacta | `recraft_v4_1` (`model_type: vector` / `utility`) | Acepta `colors` en #RRGGBB |
| Texto legible dentro de la imagen (precios, ofertas) | `nano_banana_pro` | Mejor renderizado de texto |
| GIF animado o SVG | `gpt_image_2_6` | Única salida GIF/SVG nativa |
| Persona realista (modelo UGC) | `soul_2` | Retratos/influencers creados desde texto |
| Video general / animar una foto | `seedance_2_5` (default `auto`) | Texto o referencias → video, hasta 30 s, con audio |
| Video publicitario de producto (Reels/TikTok, 12–15 s) | `marketing_studio_video` | Formatos UGC, Unboxing, Tutorial, Review |
| Video más barato con audio | `magi_2` | Menor costo, render más lento |
| Doblaje / cambio de voz / lipsync | `dubbing`, `voice_change`, `sync_so` | Postproducción |

## Reglas de uso de créditos
1. Probar primero en baja: imágenes `1k`; video `seedance_2_5` con `resolution: 480p` (crea un **borrador** que se puede finalizar a 1080p dentro de 7 días con `draft_job_id`).
2. Pasar a 2k/4k o 1080p solo con la pieza aprobada.
3. Gastar créditos es **gasto**: Aurora pide aprobación a Waldemar indicando modelo, cantidad y propósito antes de generar.
4. Usar siempre fotos reales del producto como `image_references`; no inventar productos ni empaques.
5. Registrar cada generación en `agencia/entregables/<cliente>/registro-higgsfield.md` (fecha, modelo, prompt, resultado, aprobado sí/no).

## Formato de una orden de generación
```yaml
pieza: catan-hero-01
modelo: seedream_5_5
parametros: { aspect_ratio: "4:5", resolution: "1k", background: "opaque" }
referencias: [fotos/producto-x.jpg]
prompt: >
  ...
uso: Post Instagram feed
estado: pendiente de aprobación
```
