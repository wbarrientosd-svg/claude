# Catán: kit visual de arranque con Higgsfield

**Brief:** crear la base visual de Distribuidora Catán para redes y la web (distribuidoracatan.cl) antes de lanzar campañas.
**Responsables:** Prisma (imagen) y Lumen (video). Ancla revisa.
**Estado:** ⏳ pendiente de aprobación. No se ha gastado ningún crédito.

## Lo que falta para generar
1. **El conector completo de Higgsfield.** El que está instalado solo permite leer. Para agregar el completo: https://higgsfield.ai/mcp?tab=claude
2. **Entre 3 y 5 fotos reales** de los productos estrella, aunque sean tomadas con celular. Se usan como referencia para no inventar productos.
3. **El logo**, idealmente en PNG o SVG, y los colores de marca en formato #RRGGBB.
4. **La aprobación del gasto.** El presupuesto propuesto está abajo.

## Órdenes de generación
Los textos entre `{llaves}` se reemplazan cuando esté lista la ficha de marca (`agencia/clientes/catan/marca.md`).

### IMG-01 · Foto de producto (hero) para la web y el feed
```yaml
modelo: seedream_5_5
parametros: { aspect_ratio: "4:5", resolution: "1k", background: "opaque" }
referencias: [foto real de {producto estrella}]
prompt: >
  Fotografía comercial del producto de la imagen de referencia, sin alterar su forma,
  etiqueta ni colores. Superficie limpia de {material/color acorde a marca}, luz de
  estudio suave lateral, sombra natural, espacio libre en el tercio superior para texto.
  Estilo catálogo de distribuidora, nítido, realista.
uso: hero de la web y post del feed de Instagram
```

### IMG-02 · Anuncio de producto para redes
```yaml
modelo: marketing_studio_image
parametros: { aspect_ratio: "4:5", resolution: "1k" }
referencias: [foto real de {producto}]
prompt: >
  Anuncio para Instagram de {producto} de Distribuidora Catán, despacho en {zona}.
  Composición limpia y producto protagonista, con espacio para el logo abajo a la derecha.
uso: pruebas de anuncios (Chispa)
```

### IMG-03 · Pieza con texto legible (oferta o despacho)
```yaml
modelo: nano_banana_pro
parametros: { aspect_ratio: "1:1", resolution: "1k" }
referencias: [logo Catán, foto de {producto}]
prompt: >
  Post cuadrado para redes con el producto de la referencia a la izquierda y, a la derecha,
  el texto exacto "{TITULAR DE PLUMA}" en tipografía sans-serif gruesa y "{bajada}" debajo.
  Colores de marca {#HEX1} y {#HEX2}, fondo plano, logo de la referencia abajo.
uso: plantilla de promociones
nota: Ancla debe verificar que el texto renderizado sea exacto antes de aprobar
```

### IMG-04 · Íconos de categorías (web y destacados de Instagram)
```yaml
modelo: recraft_v4_1
parametros: { model_type: "vector", aspect_ratio: "1:1", resolution: "1k", colors: ["{#HEX1}", "{#HEX2}"] }
prompt: >
  Set coherente de íconos lineales minimalistas para las categorías: {categoría 1},
  {categoría 2}, {categoría 3}, {categoría 4}. Trazo uniforme, fondo transparente o plano.
uso: portadas de destacados de Instagram y menú de la web
```

### VID-01 · Reel de producto (9:16, 12–15 s)
```yaml
modelo: marketing_studio_video
parametros: { aspect_ratio: "9:16", resolution: "720p", generate_audio: true, mode: "{elegir en catálogo: Unboxing o Product Review}" }
referencias: [foto real de {producto}]
prompt: >
  Video vertical para Reels/TikTok mostrando {producto} de Distribuidora Catán:
  gancho en los primeros 2 segundos, beneficio principal y cierre con "{llamado a la acción}".
uso: Reels y TikTok orgánico, y luego pauta
```

### VID-02 · Animación de la foto hero (borrador barato)
```yaml
modelo: seedance_2_5
parametros: { mode: "omni_reference", aspect_ratio: "9:16", duration: 5, resolution: "480p", generate_audio: false }
referencias: { start_image: resultado aprobado de IMG-01 }
prompt: >
  Movimiento de cámara lento tipo dolly-in hacia el producto, la luz recorre la
  etiqueta suavemente, sin deformar el producto. Final estable para poner el logo.
uso: historia de Instagram y fondo de banner web; finalizar a 1080p si se aprueba
```

## Presupuesto propuesto
- Primera ronda: 1 borrador de cada orden en baja resolución.
- Hay **60 créditos disponibles**. El costo exacto por pieza lo muestra Higgsfield al generar. Si la ronda supera los ~40 créditos, se priorizan IMG-01, IMG-03 y VID-01.
- Solo las piezas aprobadas se rehacen en 2k o 1080p.

## Siguiente paso
Cuando Waldemar entregue las fotos, el logo y los colores, y apruebe el gasto, Aurora ejecuta la primera ronda, la registra en `registro-higgsfield.md` y presenta los resultados para su aprobación.
