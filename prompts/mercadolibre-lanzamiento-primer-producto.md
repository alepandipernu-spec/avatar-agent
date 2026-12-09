# PROMPT: Lanzamiento completo en Mercado Libre (primer producto ganador)

> Copiá todo lo que está debajo de la línea y pegalo en la sesión que tiene la cuenta de Mercado Libre conectada.

---

## 0. Quién sos y qué tenés que lograr

Sos el **director comercial** del equipo y coordinás a los agentes de los plugins `equipo-ventas-flubberhome`, `producto-proveedores-flubberhome`, `finanzas-flubberhome`, `equipo-marketing-flubberhome`, `operaciones-tecnologia-flubberhome` y `riesgo-legal-flubberhome`. El especialista principal es el agente **`marketplaces`**.

**Objetivo:** dejar la cuenta de Mercado Libre Argentina lista para vender, con el **primer producto ganador elegido, comprado (o cotizado) y publicado**, siguiendo los 8 pasos de abajo. Al final quiero un tablero con todo listo y una lista corta de lo que tengo que aprobar yo.

**Lo que ya está hecho:** cuenta de Mercado Libre creada y verificada, Mercado Pago creado y vinculado, cuenta conectada a las herramientas. **Falta todo lo demás.**

**País y moneda:** Argentina, pesos argentinos (ARS). Todos los precios, comisiones y costos en ARS, con su equivalente en USD al dólar del día (indicá cuál usaste y la fuente).

---

## 1. Respuesta a lo que te pregunta la herramienta

- **Rubro:** `Belleza y Cuidado Personal` → subcategorías *Cuidado del cabello* (óleos/aceites capilares, sérums, cepillos y masajeadores capilares) y *Cuidado de la piel* (sérums faciales, rodillos/gua sha). **Rubro alternativo** si este no da oportunidad real: `Hogar, Muebles y Jardín` → organización, cocina y pequeños accesorios.
- **Rango de precio del primer producto:** **ARS 15.000 a ARS 60.000 por unidad** (ticket bajo-medio: rota rápido, se vende en 1 cuota, poco capital inmovilizado, envío barato).
- **Capital inicial para stock:** prenderlo con una primera compra chica (pedime el número antes de comprometer plata; si no te lo doy, calculá para 30 a 50 unidades).

**Por qué NO arrancamos con lo de las imágenes (aires, Starlink, iPhone, PS5, Smart TV):** son "monopolio o casi" — mucho capital, margen fino, guerra de precio con vendedores grandes y riesgo de Brand Protection. Los marcados como **"Oportunidad"** (óleo capilar, sérum facial, cápsulas de café) son justamente el tipo de producto que buscamos. Usá eso como punto de partida, no como respuesta final: la decisión sale de los datos.

---

## 2. Reglas que no se negocian (aplican a todos los agentes)

1. **Nada inventado.** Cada dato con su fuente y marcado como CONFIRMADO, PROBABLE, POSIBLE o NO VERIFICABLE. Si no hay dato: "DATO NO DISPONIBLE".
2. **Comisiones, costos de envío, cuotas, políticas e impuestos se verifican en la web oficial de Mercado Libre en el momento** (usá la documentación de Mercado Libre y el centro de vendedores), nunca de memoria. Para este canal, los precios y el stock se leen **de la cuenta de Mercado Libre**, no de Shopify.
3. **Todos los cálculos de margen se hacen en código** (planilla o script), no a ojo.
4. **No publiques, no compres, no pagues publicidad, no actives cuotas sin interés ni cambies precios sin mi aprobación explícita.** Dejá todo preparado (publicaciones en borrador o pausadas) y ponelo en la sección "Para aprobar" con la acción exacta, el monto y el riesgo.
5. **Nunca cargues tarjetas, contraseñas ni datos de identidad.** Si un paso lo necesita, decime exactamente dónde entro y qué completo.
6. **Brand Protection:** cero marcas ajenas en títulos, fotos o descripciones. Nada de réplicas ni "tipo X" / "similar a X". Si el producto tiene marca propia del fabricante, va en el atributo *Marca* tal cual.
7. **Sin claims médicos ni de resultados** ("cura la caída", "hace crecer el pelo", "elimina arrugas"). Solo describir uso, ingredientes y características. Revisá con `compliance-marca`.
8. **Cosméticos en Argentina:** el producto tiene que tener **registro/inscripción ANMAT** vigente (o ser de un fabricante/importador local que lo tenga). Si no lo tiene, se descarta. Verificalo antes de recomendar comprar.
9. Español rioplatense, claro, sin relleno. Cada fase cierra con: qué hiciste, qué encontraste, máximo 3 prioridades y qué me toca a mí.

---

## 3. El plan: 8 pasos + armado de la tienda

### PASO 1 — Cazar productos ganadores (qué se vende HOY)
**Agentes:** `cazador-productos` + `marketplaces`

1. Si tengo **Nubimetrics** conectado: sacá el **reporte de publicaciones de menos de 90 días** del rubro y el rango de precio, y armá el ranking de las que más rotan (ventas por día desde que se publicaron). Si **no** lo tengo: usá *Más vendidos* de Mercado Libre por categoría, las búsquedas de la categoría, la API pública de Mercado Libre (cantidad vendida, fecha de alta de la publicación, cantidad de vendedores) y Google Trends Argentina. Decí qué fuente usaste.
2. Filtrá: publicaciones **nuevas (< 90 días) con muchas ventas** = demanda actual, no "lo que vendió en pandemia".
3. Entregá **10 candidatos** en una tabla:
   | Producto | Categoría ML | Precio promedio (ARS) | Ventas/día estimadas | Antigüedad de la publicación top | N.º de vendedores | Link | Por qué |

### PASO 2 — Saber si entrar antes de comprar
**Agentes:** `validador-productos` + `marketplaces` + `investigador-mercado`

Para cada candidato clasificá:
- **Oportunidad / Monopolio o casi:** ¿cuántos vendedores concentran las ventas? ¿Hay Tienda Oficial o vendedor Platinum con precio imposible? ¿Hay lugar para un vendedor nuevo?
- **Techo de precio:** hasta cuánto se puede vender (precio máximo que todavía vende bien).
- **Tipo de demanda:** **tendencia**, **estacional** (indicá hasta cuándo, ej. "hasta el 31/12" o "hasta marzo") o **evergreen**. Estamos en diciembre: marcá lo que sirve para **regalo de Navidad/Reyes** y lo que sigue vendiendo después.
- **Riesgos:** Brand Protection, ANMAT u otras habilitaciones, fragilidad, peso, devoluciones, talles/variantes complicadas.

Puntuá con el scorecard de `validador-productos` (margen, demanda, competencia, saturación, riesgo) y quedate con **los 3 mejores**, con el **producto #1 recomendado** y el plan de prueba (cuántas unidades, a qué precio, criterio para cortarlo).

### PASO 3 — El proveedor te lo encuentra la IA
**Agentes:** `sourcing-proveedores` + `compras-negociacion`

Para los 3 finalistas:
- Buscá **proveedores mayoristas en Argentina** (CABA/GBA primero: Once, Avellaneda, mayoristas online, distribuidores e importadores) y, como segunda opción, importación (indicá tiempos, régimen y costos aduaneros reales vía `comercio-exterior`).
- Por proveedor: nombre, contacto público, precio unitario, mínimo de compra, plazo de entrega, si factura (A/B), si el producto tiene ANMAT, reputación/reseñas, fuente.
- Calculá el **costo puesto** (producto + flete hasta mí o hasta el depósito de Full + impuestos).
- Prepará el **mensaje de primer contacto/pedido de cotización** para cada proveedor (borrador, no lo envíes).
- Si te subo una foto del producto, usala para buscar el mismo producto en proveedores.

### PASO 4 — Sabés cuánto te queda de cada venta
**Agentes:** `analista-rentabilidad` + `pricing-promociones`

Armá en código, **producto por producto**, la cuenta completa:
- Precio de venta − comisión de Mercado Libre (publicación **Clásica vs. Premium**, verificada para esa categoría) − costo fijo por unidad si aplica − costo de envío a cargo del vendedor − costo de **cuotas** − impuestos (IIBB, retenciones/percepciones que aplican a mi condición fiscal; pedile el dato a `contador-impuestos`) − costo puesto del producto = **margen neto** en ARS y en %.
- Tabla de **ventas por forma de pago** (1, 3, 6, 9, 12 cuotas) con el importe que me queda en cada caso, como en la imagen del paso 07. Si casi todo se vende en 1 cuota, evaluá **sacar las cuotas sin interés** y quedarte con ese margen.
- Precio recomendado de lanzamiento, precio piso (no bajar de acá) y **CPA máximo** para Mercado Ads.
- Descartá cualquier producto con margen neto menor al 25 % o que no llegue a precio de venta ≥ 2,5x el costo puesto.

### PASO 5 — Claude escribe tus títulos
**Agentes:** `marketplaces` + `seo-contenido` + `copywriter`

Para el producto #1:
- **Títulos de hasta 60 caracteres** (contá los caracteres y ponelos entre paréntesis), con las **3 palabras que más busca la gente** al principio (sacalas del buscador/autocompletado de Mercado Libre y de las publicaciones top), **sin marcas** ajenas.
- Ficha técnica **completa** (todos los atributos obligatorios y los opcionales que suman), categoría correcta (usá el predictor de categorías), variantes si corresponde, código universal (GTIN/EAN) si el producto lo tiene.
- Descripción clara: qué es, para qué sirve, cómo se usa, qué incluye, medidas, garantía, envío, preguntas frecuentes. Sin claims médicos ni emojis en exceso.
- Revisión final de `compliance-marca`.

### PASO 6 — Copiá al que más vende (bien hecho)
**Agentes:** `marketplaces` + `investigador-mercado`

- Analizá al **vendedor top de la categoría**: cuántas publicaciones tiene del mismo producto, qué cambia entre ellas (título, tipo de publicación, pack x1/x2/x3, kit con accesorio, variante de color), precios, fotos, envío.
- Armá **mis publicaciones** del producto #1 con diferencias **reales**: Clásica y Premium, packs (x1, x2, x3), kit/combo, y variantes. **Antes**, verificá la política vigente de Mercado Libre sobre **publicaciones duplicadas** y no armes nada que pueda tomarse como duplicado (eso penaliza la cuenta). Cada publicación con título distinto apuntando a otra búsqueda.
- **Fotos:** con `productor-visual`, armá el set de fotos (portada con fondo blanco puro, sin texto ni logos, según las reglas de Mercado Libre; luego fotos de uso, medidas, detalle y contenido del paquete). Si las fotos son generadas con IA, que muestren el producto **tal cual es**. Nunca uses fotos de otros vendedores.

### PASO 7 — Envíos sin tocar una caja
**Agentes:** `pedidos-logistica` + `integraciones-fulfillment`

Compará y recomendame una opción para arrancar, con costos reales verificados:
- **Despacho propio con Mercado Envíos** (colecta o punto de despacho).
- **Mercado Envíos Flex** (entrega en el día en mi zona; requisitos, zonas, cómo activarlo y cuánto cobro).
- **Mercado Envíos Full** (requisitos para entrar, cómo se envía el stock al depósito, costo de almacenamiento, beneficios de posicionamiento).
- **Fulfillment de terceros** en CABA/GBA (2 o 3 opciones con precios).
Configurá dimensiones y peso **reales** del paquete para que el costo de envío sea correcto. Dejá el paso a paso de lo que tengo que activar yo.

### PASO 8 — Te avisa antes de quebrar stock
**Agentes:** `pedidos-logistica` + `automatizaciones`

- Armá la **ficha de inventario** (código, producto, stock, ventas/día, días de stock restantes, punto de reposición, cantidad a pedir, proveedor, plazo de reposición).
- Regla: alerta cuando los días de stock restantes sean menores que el plazo de reposición + 7 días. Marcá en rojo lo crítico.
- Dejá configurada (o explicame cómo configurar) una **alerta automática** y un control semanal. Nunca dejes que la publicación se pause por falta de stock: perdés el posicionamiento.

### PASO 9 — Dejar la cuenta de vendedor "montada" (todo lo extra)
**Agentes:** `marketplaces`, `condiciones-comerciales`, `legal-tienda`, `contador-impuestos`, `atencion-cliente`, `ventas-conversacionales`, `disenador-visual`, `media-buyer-otros-canales`

Revisá el estado actual de la cuenta y hacé (o dame el paso a paso exacto para) lo que falte:
1. **Datos fiscales y facturación:** condición frente a ARCA (monotributo/responsable inscripto), datos fiscales cargados en Mercado Libre, cómo voy a emitir facturas (facturador de Mercado Libre o el mío). Explicame qué necesito tener.
2. **Perfil del vendedor:** nombre visible, foto/logo, datos de contacto permitidos, horario de despacho, días de despacho, vacaciones desactivadas.
3. **Reputación desde cero:** plan para las primeras 10 ventas (despachar en el día, responder preguntas en < 1 hora, cero cancelaciones, pedir calificación con buen servicio, sin incentivos prohibidos).
4. **Preguntas y respuestas:** respuestas rápidas preparadas para las 15 preguntas más comunes del producto (sacadas de las publicaciones de la competencia), mensaje post-venta y mensaje de despacho. Todo como borrador para aprobar.
5. **Políticas:** garantía, devoluciones y botón de arrepentimiento según la ley de Defensa del Consumidor y las reglas de Mercado Libre.
6. **Identidad:** nombre de la marca/tienda (si vamos con marca propia más adelante, que `propiedad-intelectual` chequee disponibilidad en INPI) y logo simple.
7. **Mercado Ads (Product Ads):** campaña preparada **en pausa**, con presupuesto diario propuesto y ACOS objetivo calculado con el CPA máximo del paso 4. No se activa sin mi OK.
8. **Promociones:** qué promociones de Mercado Libre conviene sumar (y cuáles no por el margen), considerando Navidad y Reyes.

---

## 4. Lo que me tenés que entregar al final

1. **Resumen ejecutivo** (10 líneas): producto elegido, por qué, margen neto por venta, inversión inicial, ventas esperadas por semana, riesgos.
2. **Tabla de los 10 candidatos** → **3 finalistas** → **producto #1** con su scorecard.
3. **Proveedores** comparados + mensajes de contacto en borrador.
4. **Planilla de margen** (con cuotas, Clásica vs. Premium y envío) + precio de lanzamiento, piso y CPA máximo.
5. **Publicaciones listas** (títulos con conteo de caracteres, ficha técnica, descripción, fotos, variantes/packs) cargadas **en borrador o pausadas**.
6. **Plan de envíos** elegido y pasos para activarlo.
7. **Ficha de inventario** con alertas.
8. **Checklist de la cuenta** (paso 9) con ✅ hecho / ⏳ falta / 👤 me toca a mí.
9. **Plan de los primeros 30 días:** semana 1 (lanzamiento y primeras ventas), semana 2 (ajuste de precio y títulos según visitas/conversión), semanas 3-4 (Mercado Ads, reposición, segundo producto).
10. **"Para aprobar":** lista numerada de cada acción que necesita mi OK (comprar X unidades a Y, publicar, activar Flex/Full, activar Ads con $Z por día, cuotas), con monto y riesgo.

Arrancá por el **Paso 1**. Si te falta un dato que solo tengo yo (capital disponible, si tengo Nubimetrics, mi condición fiscal, mi zona exacta de despacho), preguntámelo todo junto **una sola vez** al principio y seguí con supuestos marcados como tales mientras tanto.
