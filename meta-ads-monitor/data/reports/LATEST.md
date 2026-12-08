# Flubberhome · Meta Ads Monitor · 2026-12-08T15:46-03:00

Período: 2026-11-09 → 2026-12-08 · comparado con 2026-10-10 → 2026-11-08 · moneda USD · zona America/Argentina/Buenos_Aires · modo read_only

## A. Resumen ejecutivo

- Escalafy lleva 40 h sin traer datos de Meta aunque el token está OK: el gasto del 07/12 y 08/12 de la XS-003 sigue desconocido (alerta P1 ya notificada). Revisar en Ads Manager y pedir resincronización en Escalafy.
- XS-003 sigue activa: total conocido USD 70,48, 3 checkouts, 0 compras (USD 20,48 por encima de la regla de corte).
- Las 4 campañas nuevas siguen en PAUSA. Cuenta: token OK, 2 píxeles con el mismo nombre, 0 páginas. Tienda sin cambios (0 pedidos).
- Competencia: Beltronic y Nordic sin cambios; Hairrova no se pudo leer.
- Alertas abiertas: 15 (6 P0/P1). Nuevas o con cambio en esta ejecución: 0. Resueltas: 0.

## B. Estado técnico

| Fuente | Estado | Detalle |
| --- | --- | --- |
| escalafy | partial | Reporte por campaña con días 1/12–8/12, catálogo de campañas (sin cambios), cuentas (token OK, verificado 08/12 18:46 UTC) y activos (2 píxeles con el mismo nombre, 0 páginas, 1 Instagram). Última sincronización de Meta 07/12 02:30 UTC (40 h sin actualizar). |
| shopify | partial | Pedidos (0), productos (sin cambios), políticas, #D1 (OPEN) y tema principal 'FH 05-12 Productos aparte (revisar)' (sin cambios) leídos. El embudo de sesiones sigue sin poder leerse. |
| competencia_web | partial | Revisadas Beltronic y Nordic Biolabs (sin cambios); Hairrova no se pudo leer (segunda vez). Próxima rotación 09/12 15:46. |
| meta_ad_library | blocked | facebook.com no resuelve desde la nube (política de red). |
| meta_ads_manager_pixel_facturacion | partial | Activos vía Escalafy (token OK, 2 píxeles 'FLUBBERHOMME PIXEL', 0 páginas, IG 17841447093080625 en 200 creatividades). Estado de revisión de anuncios, facturación y eventos del píxel sin acceso. |

- los últimos días hasta 2026-12-08 todavía pueden cambiar (pedidos tardíos, reexpresión de Meta)
- Los presupuestos que informa Escalafy (10.000 y 15.400 ARS diarios) no se pudieron confirmar en Ads Manager; la unidad (pesos o centavos) queda sin verificar.
- El período previo tiene 1.289 clics en enlace y 0 visitas a la página: esa métrica no se registró entonces, no significa que no hubo visitas (Shopify contó 1.633 sesiones).
- Shopify reporta la zona horaria como EDT y Escalafy usa la de la organización; las cifras diarias pueden correrse un día.
- Moneda: tienda en USD; cuenta publicitaria en ARS; métricas convertidas por Escalafy a USD con su tasa diaria.
- Gasto de Meta = meta_ad_spend. El ad_spend combinado ya no está inflado: el costo manual duplicado se corrigió el 17/10 (1–17/09: ARS 158.144,39).
- Pedido de prueba #D1 (USD 0) todavía abierto: no cuenta como venta.
- 26/10 (entre 15:46 y 23:46): +39 sesiones, +2 con carrito y +2 al checkout sin gasto en Meta y sin pedidos; coincide con los cambios en la tienda (probablemente pruebas del dueño). No confirmado.
- 26–27/10: 657 sesiones en el período, 10 con carrito y 8 al checkout, sin gasto en Meta y sin pedidos; probablemente pruebas del dueño mientras editaba la tienda. No confirmado.
- 09/11: Escalafy informa la última sincronización de Meta el 16/10 02:30 UTC; el gasto en 0 y los 0 objetos activos desde entonces no están confirmados con datos frescos de Meta.
- 10/11 15:46: Escalafy volvió a sincronizar Meta (last_synced_at 2026-11-10T15:46Z, provisional_from 08/11). Gasto en 0 desde el 15/10 y 0 objetos activos confirmados con datos frescos.
- 13/11: la ventana de 30 días (15/10–13/11) ya no tiene gasto en Meta. El hallazgo 'EE. UU. con el peor costo por visita' se cierra por falta de datos en la ventana; la recomendación de no reactivar US sin una venta en LatAm sigue en el plan.
- 30/11: ejecución de recuperación. Las 40 ejecuciones programadas entre el 17/11 15:46 y el 30/11 07:46 no se procesaron a tiempo (la sesión estuvo inactiva); no hay snapshots de esos 13 días.
- Escalafy marca como provisionales las cifras de Meta desde el 28/11.
- 02/12 15:46: el desglose por anuncio es el de la sincronización de las 10:40 UTC; entre esa hora y las 18:40 UTC la campaña sumó USD 0,03 y 7 impresiones.
- 02/12 23:46: 612 sesiones, 10 con carrito y 19 al checkout en el período (+56, +3 y +2 desde las 15:46) sin gasto en Meta; coinciden con el cambio de tema y de productos (probablemente pruebas del dueño). No confirmado.
- 04/12 23:46: embudo de Shopify no disponible (herramienta de analítica sin conectar); sesiones, carritos y checkouts quedan como no disponibles en esta ejecución.
- 08/12: el período previo (10/10–8/11) no trae agregados al carrito ni checkouts de Meta en el dashboard: quedan como no disponibles.
- 08/12 15:46: embudo de Shopify no disponible por duodécima ejecución seguida; sesiones de ambos períodos quedan como no disponibles.
- 08/12 15:46: Meta no sincroniza en Escalafy desde 07/12 02:30 UTC (40 h) aunque el token está OK; el gasto del 07/12 y del 08/12 es desconocido.
- Métricas no disponibles en esta ejecución: frecuencia por anuncio, CTR de enlace nativo de Meta, retención de video 25/50/75/95%, ventana de atribución, estado de revisión de anuncios, estado de facturación, historial de cambios de configuración, desglose por ubicación, dispositivo, edad.

## C. Rendimiento publicitario

| Métrica | Actual | Anterior | Cambio |
| --- | --- | --- | --- |
| Gasto | USD 70.48 | USD 64.51 | +9% |
| Impresiones | 20,592 | 5,020 | +310% |
| Alcance (suma diaria) | 19,161 | 4,430 | +333% |
| Clics (todos) | 396 | 429 | -8% |
| Clics en enlace | 376 | 343 | +10% |
| Visitas a la página | 319 | 284 | +12% |
| Reproducciones 3 s | 778 | 2,051 | -62% |
| ThruPlays | 368 | 669 | -45% |
| Agregados al carrito (Meta) | 6 | no disponible | sin comparación |
| Inicios de pago (Meta) | 3 | no disponible | sin comparación |
| Compras atribuidas (Meta) | 0 | 0 | sin comparación |
| Valor de compras (Meta) | USD 0.00 | USD 0.00 | sin comparación |
| CPM | USD 3.42 | USD 12.85 | -73% |
| CTR de enlace | 1.83% | 6.83% | -73% |
| CTR total (todos los clics) | 1.92% | 8.55% | -77% |
| CPC de enlace | USD 0.19 | USD 0.19 | -0% |
| Costo por visita a la página | USD 0.22 | USD 0.23 | -3% |
| Frecuencia | 1.07 | 1.13 | -5% |
| CPA (compras Meta) | no disponible | no disponible | sin comparación |
| ROAS atribuido | 0.00 | 0.00 | sin comparación |

Por anuncio (ordenado por gasto):

| Anuncio | Estado | Gasto | Impr. | CPM | CTR enlace | Clics enlace | LPV | LPV/clic | Costo/LPV |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Patio · ES · Imagen - Copia 1 | active | USD 18.47 | 4,955 | USD 3.73 | 1.37% | 68 | 62 | 91.18% | USD 0.30 |
| Patio · ES · Video | active | USD 14.90 | 1,940 | USD 7.68 | 2.16% | 42 | 34 | 80.95% | USD 0.44 |
| Auto · EN · Imagen | active | USD 7.29 | 3,580 | USD 2.04 | 2.23% | 80 | 72 | 90.00% | USD 0.10 |
| Patio · ES · Imagen | active | USD 5.52 | 943 | USD 5.85 | 2.76% | 26 | 20 | 76.92% | USD 0.28 |
| Boquilla · EN · Imagen | active | USD 4.87 | 1,228 | USD 3.97 | 2.61% | 32 | 24 | 75.00% | USD 0.20 |
| Patio · EN · Video | active | USD 3.17 | 2,078 | USD 1.53 | 0.96% | 20 | 19 | 95.00% | USD 0.17 |
| Auto · ES · Imagen | active | USD 2.91 | 1,024 | USD 2.84 | 2.05% | 21 | 19 | 90.48% | USD 0.15 |
| Boquilla · EN · Imagen - Copia 1 | active | USD 2.35 | 880 | USD 2.68 | 1.70% | 15 | 14 | 93.33% | USD 0.17 |
| Patio · EN · Imagen - Copia 1 | active | USD 2.31 | 1,218 | USD 1.89 | 0.33% | 4 | 3 | 75.00% | USD 0.77 |
| Boquilla · EN · Imagen - Copia | active | USD 1.50 | 221 | USD 6.78 | 6.33% | 14 | 8 | 57.14% | USD 0.19 |
| Boquilla · ES · Imagen | active | USD 1.32 | 619 | USD 2.14 | 1.78% | 11 | 11 | 100.00% | USD 0.12 |
| Boquilla · ES · Imagen - Copia 1 | active | USD 1.19 | 273 | USD 4.35 | 2.56% | 7 | 7 | 100.00% | USD 0.17 |
| Auto · ES · Video | active | USD 0.96 | 271 | USD 3.53 | 1.48% | 4 | 4 | 100.00% | USD 0.24 |
| Boquilla · ES · Video | active | USD 0.84 | 199 | USD 4.21 | 1.51% | 3 | 2 | 66.67% | USD 0.42 |
| Auto · EN · Video - Copia | active | USD 0.82 | 154 | USD 5.35 | 0.00% | 0 | 0 | no disponible | no disponible |
| Patio · EN · Imagen - Copia 2 | active | USD 0.51 | 236 | USD 2.16 | 1.69% | 4 | 5 | 125.00% | USD 0.10 |
| Auto · EN · Imagen - Copia | active | USD 0.47 | 125 | USD 3.74 | 3.20% | 4 | 3 | 75.00% | USD 0.16 |
| Patio · EN · Imagen | active | USD 0.42 | 208 | USD 2.02 | 8.65% | 18 | 11 | 61.11% | USD 0.04 |
| Boquilla · EN · Video | active | USD 0.37 | 213 | USD 1.76 | 0.00% | 0 | 0 | no disponible | no disponible |
| Auto · EN · Video | active | USD 0.28 | 227 | USD 1.23 | 1.32% | 3 | 1 | 33.33% | USD 0.28 |

## D. Análisis del embudo

| Etapa | Volumen | Tasa desde la etapa anterior |
| --- | --- | --- |
| Impresiones (Meta) | 20,592 | no disponible |
| Clics en enlace (Meta) | 376 | 1.83% |
| Visitas a la página de destino (Meta) | 319 | 84.84% |
| Sesiones de la tienda (Shopify, todas las fuentes) | no disponible | no disponible |
| Sesiones con agregado al carrito (Shopify) | no disponible | no disponible |
| Sesiones que llegaron al checkout (Shopify) | no disponible | no disponible |
| Compras (Shopify) | 0 | no disponible |

Mayor punto de fuga medible: **Clics en enlace (Meta) → Visitas a la página de destino (Meta)** (84.84%).

Nota: las sesiones de Shopify incluyen tráfico orgánico y directo; el paso Meta → Shopify no es una tasa de conversión.
- Campaña XS-003 (25/11–5/12): 20.592 impresiones → 376 clics en enlace (1,8%) → 319 visitas (85%) → 6 agregados al carrito → 3 checkouts → 0 compras. USD 0,22 por visita.
- 03/12 completo (con ficha, carrito y políticas nuevas): 47 visitas, 1 agregado al carrito, 0 checkouts.
- Shopify: embudo de sesiones no disponible en esta ejecución.
- Mejor anuncio: 'Patio · ES · Imagen - Copia 1' (USD 18,47; 62 visitas; 4 agregados al carrito; 1 checkout). 'Patio · ES · Video' ya gastó USD 14,90 con 34 visitas y 0 agregados al carrito.

## E. Fortalezas y debilidades

**FORTALEZA**

- Sin hallazgos con evidencia suficiente en esta ejecución.

**DEBILIDAD**

- [P1] Tráfico sin ventas: 0 pedidos en 365 días — Evidencia: 1–30/11: 400 sesiones, 5 con carrito, 12 en checkout, 0 completadas. 2–31/10: 475, 12, 9, 0. Shopify: 0 pedidos históricos. Diagnóstico: La fuga está en la tienda y la oferta, no en el anuncio. Sin una compra de prueba no se puede descartar una falla técnica del checkout o del pago. Confianza: alta (hecho) / media (causa). Acción: EXP-001 (compra de prueba) antes de cualquier gasto nuevo; después EXP-002 y EXP-003. (requiere aprobación)
- [P1] USD 70.48 gastados en el período sin compras — Evidencia: Gasto Meta USD 70.48; compras Shopify 0; compras atribuidas por Meta 0. Diagnóstico: El embudo no llega a compra. No alcanza para culpar al anuncio: también pueden fallar oferta, precio, confianza o checkout. Confianza: media. Acción: Antes de reactivar gasto, probar el checkout de punta a punta y revisar la oferta (ver experimentos).
- [P2] 3 checkouts de la campaña XS-003, sin compra — Evidencia: Meta 01/12: 3 checkouts iniciados ('Patio · ES · Imagen - Copia 1', 'Auto · EN · Imagen', 'Boquilla · ES · Video'), 0 compras. Shopify 2/11–1/12: 17 sesiones al checkout, 0 completadas. El pedido de prueba #D1 sigue abierto desde el 17/10. Diagnóstico: HIPÓTESIS: el checkout o el medio de pago puede estar fallando para compradores de EE. UU. (precio USD 99,90). Con 2 checkouts no alcanza para separar un problema técnico de un abandono normal. Confianza: baja. Acción: Hacer la compra de prueba (EXP-001) antes de que la campaña llegue a USD 50.
- [P2] Políticas reescritas para la XS-003 (03/12); falta identificar al vendedor — Evidencia: 03/12 00:36–00:38 UTC: se reescribieron Envío (depósito en EE. UU., 1–3 días de preparación + 2–5 de tránsito, gratis desde USD 70), Reembolso (30 días desde la entrega, producto sin uso y con sellos, el cliente paga el envío de regreso, aviso de defectos en 72 h), Términos y Aviso legal (uso seguro de la XS-003, leyes de Argentina y, para EE. UU., las federales y estatales). No figuran razón social ni identificación fiscal del vendedor; Contacto y Privacidad no cambiaron. Diagnóstico: HECHO: las políticas ya no son de ScalpCare y están alineadas con la venta en EE. UU. INFERENCIA: el pedido de 'sin uso y con sellos intactos' para devolver puede chocar con normas de consumo que dan derecho a arrepentimiento aunque el producto se haya abierto. No es asesoramiento legal. Confianza: alta (hecho) / baja (riesgo legal). Acción: Revisar con un profesional si hace falta identificar al vendedor y suavizar la condición de 'sin uso'. (requiere aprobación)
- [P3] Escalafy no ve ninguna página de Facebook — Evidencia: list_ad_assets: pages vacío con status ok; Instagram 17841447093080625 vinculado a la página 1271494552714994 aparece en 196 creatividades. Diagnóstico: Al conectar Meta en Escalafy no se marcó la página. Solo importa si en el futuro se crean anuncios desde Escalafy. Confianza: alta. Acción: Si se quiere usar Escalafy para crear anuncios: reconectar Meta y tildar la página. (requiere aprobación)

**ANOMALIA**

- [P1] XS-003 activa otra vez y ya pasó los USD 50 de la regla de corte, sin compras — Evidencia: Gasto total de la campaña: USD 70,48 (05/12: USD 13,65, 31 visitas, 0 agregados al carrito; 06/12 hasta las 18:30 UTC: USD 0). Acumulado: 319 visitas, 6 agregados al carrito, 3 checkouts, 0 compras. Supera en USD 20,48 la regla 'USD 50 con ≥ 3 checkouts y 0 compras → pausar y revisar checkout/pago'. Diagnóstico: HECHO: la condición de la regla de corte se cumple completa. INFERENCIA: si el dueño cambió ficha, carrito y políticas, puede querer probar la versión nueva; aun así la compra de prueba sigue sin hacerse y no hay ninguna venta en el historial de la tienda. Confianza: alta. Acción: El dueño decide: pausar según la regla, o seguir con un límite nuevo explícito. Antes, la compra de prueba. El monitor no pausa ni modifica nada sin aprobación expresa. (requiere aprobación)
- [P1] Posible cobro en pesos del monto en dólares con Mercado Pago — Evidencia: Tienda solo en USD; la ficha ofrece Mercado Pago. Varios hilos de la comunidad de Shopify reportan que MP cobra el mismo número en moneda local (USD 41,93 → ARS 41,93). Sin documentación oficial. 27/10 19:37: se quitó de la ficha la pregunta frecuente sobre la conversión de moneda. Diagnóstico: PROBABLE causa de 6 checkouts y 0 compras, o de ventas a pérdida. No verificado. Confianza: baja. Acción: Compra real con Mercado Pago (reembolsable). Si cobra en ARS, desactivarlo. (requiere aprobación)
- [P1] Escalafy lleva 40 horas sin actualizar los datos de Meta, con la XS-003 activa — Evidencia: last_synced_at de Meta = 2026-12-07T02:30:40Z en todas las consultas desde el 07/12 07:46 hasta el 08/12 15:46 (5 ejecuciones); el token de la cuenta figura OK (verificado 08/12 18:46 UTC). Catálogo de campañas sin cambios. Diagnóstico: INFERENCIA: demora o falla de la sincronización de Escalafy, no del token. Mientras dure, el monitor no ve el gasto del 07/12. Confianza: alta (hecho) / baja (causa). Acción: Hoy: mirar el gasto del 07/12 y 08/12 en Ads Manager y pedir una resincronización de Meta en Escalafy (Integraciones). El monitor no toca la conexión ni la campaña.
- [P1] Hay gasto o campañas activas durante la pausa intencional — Evidencia: Pausa decidida el 2026-10-17. Campañas activas: 1. Gasto desde esa fecha: USD 70.48. Diagnóstico: Alguien reactivó algo o hay una campaña que no se pausó. Contradice la decisión del dueño. Confianza: alta. Acción: Confirmar con el dueño quién lo activó y si estaba aprobado. (requiere aprobación)
- [P2] La XS-003 entrega un día sí y otro no, con todo activo — Evidencia: 06/12 sin gasto (USD 0, 30.000 de 30.000 ARS sin usar); 07/12 sin datos aún (última sincronización 02:30 UTC). Patrón: días de gasto fuerte (26/11, 01/12, 03/12, 05/12) alternados con días casi sin entrega (27–29/11, 02/12, 04/12, 06/12). Si se repite, el 07/12 debería volver a gastar. Campaña, conjunto y anuncios en ACTIVE. Diagnóstico: HIPÓTESIS (sin verificar desde la nube): límite de gasto de la cuenta, problema de pago o anuncios en revisión. El patrón de un día sí y uno no sugiere un límite o un cobro pendiente. Confianza: media. Acción: El dueño revisa en Ads Manager el límite de gasto de la cuenta, Facturación y el estado de los anuncios.
- [P2] La tienda pasó de un solo producto (XS-003) a cuatro activos, con un tema nuevo — Evidencia: 02/12 22:50 UTC: 'ScalpCare Pro™ — Masajeador capilar eléctrico con depósito' y 'Cuadernos Mágicos de Caligrafía' pasaron a DRAFT. 03/12 01:01 UTC: se guardó la ficha 'Hidrolavadora inalámbrica XS-003' (USD 99,90, sin precio tachado). 03/12 00:42 UTC: tema principal nuevo 'FH 03-12 Ficha y carrito (revisar)'. 05/12 04:29 UTC: se publicaron tres productos nuevos (dos cámaras y un rizador). 05/12 14:52 UTC: nuevo tema principal 'FH 05-12 Productos aparte (revisar)'. Diagnóstico: INFERENCIA: el dueño concentró la tienda en la hidrolavadora y está rehaciendo la ficha y el carrito. El nombre del tema dice 'revisar': puede estar publicado antes de terminar de revisarlo. La política de devoluciones y los datos legales pendientes siguen aplicando al producto nuevo. Confianza: alta (hecho) / media (intención). Acción: El dueño confirma que XS-003 es el producto principal y que el tema nuevo está listo para clientes. Con eso, el registro de competencia pasa a hidrolavadoras inalámbricas.
- [P2] Campaña XS-003 reactivada el 03/12 con 4 anuncios copiados — Evidencia: Campaña 52627997999664: PAUSED en la sincronización del 03/12 18:30 UTC, ACTIVE en la del 04/12 02:40 UTC. 21 anuncios activos: los 17 anteriores y 4 copias nuevas ('Auto · EN · Imagen - Copia', 'Auto · EN · Video - Copia', 'Boquilla · EN · Imagen - Copia', 'Patio · EN · Imagen - Copia'). Presupuesto igual: 30.000 ARS/día. Diagnóstico: HECHO: la reactivó alguien con acceso a la cuenta (no el monitor). INFERENCIA: el dueño la reactivó después de cambiar ficha, carrito y políticas. Confianza: alta (hecho) / baja (quién la creó). Acción: El dueño confirma que la reactivación es intencional y el presupuesto que quiere. (requiere aprobación)
- [P2] El gasto fuerte del 26/11 fue antes de que existiera la ficha activa del producto — Evidencia: USD 11,75 y 102 visitas el 26/11. La ficha activa 'Hidrolavadora inalámbrica XS-003' se creó el 27/11 15:51 UTC; la anterior (24/11) sigue en DRAFT. El tema principal 'Flubberhome — 01 Cubeta · revisión privada' se guardó el 26/11 15:01 UTC. Diagnóstico: INFERENCIA: si los anuncios llevaban a la ficha del producto, el 26/11 los visitantes pudieron encontrar una página no disponible o un tema a medio publicar. No se pudo ver la URL de destino de los anuncios. Confianza: baja. Acción: El dueño confirma la URL de destino de los anuncios y abre la ficha desde un celular.
- [P2] La cuenta publicitaria tiene 2 píxeles con el mismo nombre — Evidencia: Escalafy (lectura en vivo de Meta, 28/10): "FLUBBERHOMME PIXEL" id 1619735073111741 y "FLUBBERHOMME PIXEL" id 1992478898822629. Diagnóstico: Si la tienda manda eventos a uno y las campañas optimizan con el otro, Meta no ve las compras ni los carritos. Podría explicar parte del desfase de carritos entre Meta y Shopify. No verificado: no se puede ver desde acá qué píxel está instalado en Shopify ni cuál usan los conjuntos. Confianza: media. Acción: En Events Manager: ver cuál de los dos recibe eventos de flubberhomme.com y usar solo ese en los conjuntos. No borrar nada sin revisar. (requiere aprobación)
- [P2] Tres productos nuevos publicados sin costo cargado ni compra de prueba — Evidencia: 05/12 04:29 UTC: 'Retro Screen-Free Digital Camera' (USD 69,90), 'Kids Digital Camera 1080P HD' (USD 59,90) y 'Cordless Automatic Hair Curler' (USD 49,90) pasaron a ACTIVE y están publicados en la tienda online. Sin costo unitario en Shopify, sin seguimiento de inventario (0 unidades). Ningún anuncio de Meta apunta a ellos todavía. 05/12 ~13:00 UTC: la cámara retro y el rizador se volvieron a editar; siguen sin costo. Diagnóstico: INFERENCIA: el dueño amplía el catálogo más allá de la XS-003. Sin costo cargado, Escalafy calculará margen y ganancia inflados si se venden; no hay evidencia de compra de prueba ni de proveedor confirmado. Confianza: alta (hecho) / media (intención). Acción: Cargar el costo de cada variante, confirmar proveedor y plazos de envío a EE. UU., revisar que las políticas cubran estos productos y hacer una compra de prueba antes de pautarlos.
- [P2] Cuatro campañas nuevas creadas en pausa para los productos nuevos — Evidencia: Catálogo de Escalafy (sincronización 07/12 02:30 UTC): 'FH V2 · 4 productos · Ventas (PAUSA · revisar)', 'Flubberhomme | Auto curler | Estados Unidos | Ventas web', 'Flubberhomme | Kids camera | Estados Unidos | Ventas web' y 'Flubberhomme | Retro camera | Estados Unidos | Ventas web', todas PAUSED, sin presupuesto a nivel campaña y sin gasto. No estaban en el catálogo anterior. Diagnóstico: INFERENCIA: el dueño prepara la pauta de los tres productos nuevos (y una campaña conjunta de 4 productos). Los tres productos siguen sin costo cargado en Shopify y sin compra de prueba; la XS-003 ya pasó la regla de corte sin ventas. Confianza: alta (hecho) / media (intención). Acción: Antes de activarlas: definir presupuesto total aprobado, cargar costos, hacer la compra de prueba y resolver por qué la XS-003 no vende. El monitor no activa ni modifica nada. (requiere aprobación)

**OPORTUNIDAD**

- [P3] Casi todos los competidores prometen crecimiento o anticaída: hay lugar para una marca honesta — Evidencia: Ver sección F: Lena Vegetal ('control caída'), Beltronic ('anticaída y densidad'), AUREVIA ('frenar la caída'), Hairrova ('clinically proven… 56 days'), Anyra ('93% saw thicker hair growth'). Diagnóstico: Esas promesas atraen clics pero son riesgo de rechazo en Meta y de desconfianza. Flubberhome no puede ni debe usarlas. Confianza: media. Acción: Probar ángulo 'aplicá tu tónico sin ensuciarte las manos' (EXP-004). (requiere aprobación)

## F. Inteligencia competitiva

**Beltronic Beauty Tools** (cambió) · beltronic.com.ar · mercado AR · verificado 2026-12-08
- Precio/oferta: Kit ARS 139.900 (tachado ARS 175.890, '20% OFF'); ARS 118.915 en efectivo (solo retiro o moto CABA); 3 cuotas sin interés.
- Propuesta: Posicionamiento profesional ('uso profesional', técnicas capilares) con serum activo.
- Mensajes: 'Anticaída y densidad', 'reduce la caída'.
- Formatos: Tiene Facebook, Instagram, TikTok y YouTube (enlaces en la tienda); anuncios no obtenidos.
- Hecho observado: Precio alto apoyado en un activo nombrado (Capixyl).
- Hecho observado: 21/10: la página muestra a la vez 'Sin stock' y 'Solo quedan 91 en stock'; el estado real no se puede determinar desde la página.
- Hecho observado: 24/10: bajó de ARS 175.890 a ARS 139.900 (−20%); el precio anterior pasó a ser el tachado. Sigue el stock contradictorio en la página ('Sin stock' y 'quedan 90').
- Hecho observado: 31/10: precio sin cambios (ARS 139.900, tachado ARS 175.890); sigue el stock contradictorio ('Sin stock', '¡Solo quedan 90 en stock!').
- Hecho observado: 03/11: sin cambios (ARS 139.900, tachado ARS 175.890; stock contradictorio).
- Hecho observado: 06/11: sin cambios (ARS 139.900, tachado ARS 175.890, '20% OFF'; sigue el stock contradictorio: 'Sin stock' y 'quedan 90').
- Hecho observado: 09/11: sin cambios (ARS 139.900, tachado ARS 175.890; sigue 'Sin stock' y 'quedan 90').
- Hecho observado: 12/11: sin cambios (ARS 139.900, tachado ARS 175.890; stock contradictorio).
- Hecho observado: 15/11: sin cambios (ARS 139.900, tachado ARS 175.890, '20% OFF'); sigue mostrando a la vez 'Sin stock', 'es el último' y 'Solo quedan 90 en stock'.
- Hecho observado: 02/12: la ficha abre; el extracto no muestra precio y aparece el aviso de la tienda de que no hay más stock para agregar al carrito (puede ser el aviso genérico de la plataforma). No confirmado.
- Hecho observado: 05/12: ARS 139.900 (tachado ARS 175.890, '20% OFF'); sigue mostrando a la vez 'Sin stock', 'es el último' y 'Solo quedan 88 en stock'.
- Hecho observado: 08/12: sin cambios: ARS 139.900 (tachado ARS 175.890, 20% OFF), 15% extra en efectivo, 3 cuotas sin interés; sigue mostrando a la vez 'Sin stock', 'es el último' y 'Solo quedan 88 en stock'.
- Inferencia: Apunta a un comprador que ya busca tratamiento, no a regalo/bienestar.
- No obtenible: Anuncios, ventas.
- Fuentes: https://www.beltronic.com.ar/productos/masajeador-scalp-electrico-capixyl-5/

**Hairrova RootGlow** (cambió) · hairrova.com · mercado US · verificado 2026-12-02
- Precio/oferta: USD 89,99 (tachado USD 149,99), envío express gratis, 30 días de devolución, 1 año de garantía.
- Propuesta: Promesa de resultado con plazo.
- Mensajes: 'Clinically proven… visible hair growth in 56 days'.
- Formatos: No obtenido.
- Hecho observado: Garantía de devolución explícita y destacada.
- Hecho observado: 18/10, 21/10, 24/10 y 27/10: figura 'Sold out' (precio sin cambios).
- Hecho observado: 31/10: sigue 'Sold out' a USD 89,99; ahora muestra '4.7 | 1100+ Customers' (antes no visible) y mantiene 'visible hair growth in 56 days'.
- Hecho observado: 03/11: sigue 'Sold out' a USD 89,99 (tachado USD 149,99).
- Hecho observado: 06/11: sigue 'Sold out' a USD 89,99 (tachado USD 149,99); mantiene '4.7 | 1100+ Customers' y 'visible hair growth in 56 days'.
- Hecho observado: 09/11: sigue 'Sold out' a USD 89,99 (tachado USD 149,99).
- Hecho observado: 12/11: sigue 'Sold out' a USD 89,99 (tachado USD 149,99).
- Hecho observado: 15/11: sigue 'Sold out' a USD 89,99 (tachado USD 149,99); mantiene '4.7 | 1100+ Customers' y 'visible hair growth in 56 days'.
- Hecho observado: 02/12: sin cambios: USD 89,99 (tachado USD 149,99, SAVE 40%), sigue agotado; dice 4,7 y 1.100+ clientes; promete crecimiento visible en 56 días con luz roja 630 nm.
- Hecho observado: 05/12: la ficha no se pudo leer (la herramienta de lectura no la encontró); sin datos nuevos.
- Hecho observado: 08/12: la ficha no se pudo leer (la herramienta de lectura no la encontró, segunda vez seguida); sin datos nuevos.
- No obtenible: Respaldo del 'clinically proven'.
- No obtenible: Anuncios, ventas.
- Fuentes: https://hairrova.com/products/hairrova-scalp-hair-growth-therapy-brush

**Nordic Biolabs** (cambió) · nordic-biolabs.com · mercado US · verificado 2026-12-08
- Precio/oferta: USD 79 (tachado USD 158, 'SAVE 50%'); garantía de devolución 120 días.
- Propuesta: Aparato como vehículo de un consumible propio (recompra).
- Mensajes: 'Hair regrowth', testimonios y cita profesional.
- Formatos: No obtenido.
- Hecho observado: Modelo aparato + consumible.
- Hecho observado: 21/10: precio sin cambios; la parte leída de la página dice 'Free & Easy Returns' (el plazo de 120 días no apareció en el extracto).
- Hecho observado: 31/10: sin cambio de precio (USD 79, tachado USD 158); suma 'Low Stock Alert' / 'Stock Status: Very Low' y dos conteos de reseñas distintos en la misma página (2.387 y 749).
- Hecho observado: 03/11: sin cambios (USD 79, tachado USD 158; avisos de stock bajo).
- Hecho observado: 06/11: sin cambios (USD 79, tachado USD 158; avisos de stock bajo y dos conteos de reseñas, 2.387 y 749).
- Hecho observado: 09/11: sin cambios (USD 79, tachado USD 158; avisos de stock bajo).
- Hecho observado: 12/11: sin cambios (USD 79, tachado USD 158; avisos de stock bajo).
- Hecho observado: 15/11: sin cambios (USD 79, tachado USD 158; avisos de stock bajo y dos conteos de reseñas: 2.387 y 749).
- Hecho observado: 02/12: USD 79, en stock.
- Hecho observado: 05/12: USD 79, en stock; sin cambios.
- Hecho observado: 08/12: USD 79, en stock; sin cambios.
- No obtenible: Anuncios, ventas.
- Fuentes: https://nordic-biolabs.com/products/nordic-applicator-for-hair-serum

- Patrón: HECHO: 7 de las 9 fichas del registro muestran precio tachado o '% OFF' (Gadnic y los genéricos de Amazon no); en Argentina además hay 10–20% de descuento por transferencia.
- Patrón: HECHO: la mayoría promete anticaída o crecimiento; solo Gadnic y los genéricos de Amazon se quedan en masaje y aplicación.
- Patrón: HECHO: los que más destacan confianza la apoyan en garantía (12 meses, 1 año, 120 días) o en el canal (farmacia, marca local).
- Patrón: HECHO: tres vendedores venden el aparato junto con un tónico o serum.
- Patrón: INFERENCIA: el beneficio funcional más repetido y verificable es 'aplicar el producto en la raíz sin ensuciarse las manos'.
- Patrón: NO OBTENIBLE: qué anuncios corren, desde cuándo y con qué formato (Biblioteca de anuncios bloqueada).
- Patrón: 30/11: el producto anunciado ahora es la Hidrolavadora XS-003. El registro de competidores todavía no tiene vendedores de hidrolavadoras; hace falta armarlo si este va a ser el producto principal.

## G. Plan de mejora

| # | Acción | Impacto | Confianza | Urgencia | Costo | Dificultad | Aprobación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Completar el pedido de prueba #D1 y anotar envío y medios de pago | alto | alta | alta | 0 | baja | no |
| 2 | Compras reales reembolsables con Mercado Pago y PayPal; verificar Purchase en Events Manager | alto | alta | alta | ≈ USD 42 c/u, reembolsable | baja | sí |
| 3 | Quitar 'Envío Gratis Prioritario' y dejar USD 10 bajo USD 70 / gratis desde 70 | alto (margen) | media | alta | 0 | baja | sí |
| 4 | Publicar la política nueva + Botón de Arrepentimiento | medio | alta | alta | ~6% de reserva por pedido (estimado) | media | sí |
| 5 | Pedir a CJ la cotización real de envío por país y por 1/2/3 unidades | medio | alta | media | 0 | baja | no |
| 6 | Recién después: EXP-002 (CO+MX, USD 6/día) | alto | media | baja | hasta USD 180/mes | media | sí |

## H. Experimentos

**EXP-001 · Compra de prueba de punta a punta** — estado: en ejecución · prioridad P1
- Problema: 0 compras con 6 checkouts en 30 días; no sabemos si el checkout o el pago funcionan.
- Evidencia: Pedido de prueba #D1 (USD 0) creado el 17/10, link enviado al dueño; todavía abierto.
- Hipótesis: Si el checkout o un medio de pago falla para compradores de AR/CO, ninguna mejora de anuncio va a vender.
- Variable: Ninguna (diagnóstico).
- Constantes: Tienda, precios y campañas pausadas.
- Métrica principal: Pedido creado en Shopify + evento Purchase recibido por Meta.
- Protección: Medios de pago ofrecidos en AR y CO; costo de envío mostrado para 1 unidad; moneda del checkout.
- Presupuesto máximo (sujeto a aprobación): 0 en anuncios; el costo de una compra real reembolsable (USD 41,93) o un pedido con la pasarela en modo prueba.
- Duración: Una sesión, desde un celular con datos de Argentina y otro de Colombia si es posible.
- Éxito: Pedido completo y Purchase en Meta.
- Fracaso: Error, medio de pago ausente o Purchase que no llega: corregir antes de gastar.
- Inconcluso: No aplica.
- Riesgos: Ninguno sobre la cuenta publicitaria. Lo hace el dueño: Claude no carga tarjetas.

**EXP-002 · Reactivación controlada CO + MX con los videos ganadores** — estado: propuesto · prioridad P2
- Problema: Cuando hubo gasto, 42% se fue a EE. UU. con USD 7,97 por visita.
- Evidencia: AR USD 0,19 y CO USD 0,15 por visita; videos V10/V02 los mejores.
- Hipótesis: Con el mismo presupuesto en AR+CO y solo video, conseguimos suficientes carritos e inicios de pago para saber si la tienda convierte.
- Variable: Mercados (CO y MX; AR después de resolver Mercado Pago) y formato (V10 y V02)
- Constantes: Objetivo Ventas/Compra, oferta, página de destino.
- Métrica principal: Inicios de pago (Shopify) por cada USD 10.
- Protección: Costo por visita ≤ USD 0,40; visitas/clic ≥ 70%; carritos ≥ 1,5% de las sesiones.
- Presupuesto máximo (sujeto a aprobación): USD 6/día, tope USD 180/mes (arena 17/10), sujeto a aprobación
- Duración: 7 días seguidos sin pausar (las pausas reinician el aprendizaje).
- Éxito: ≥ 3 compras con CPA ≤ USD 10
- Fracaso: USD 50 con ≥ 3 checkouts y 0 compras (revisar pago) o USD 120 con < 3 compras (pausar todo)
- Inconcluso: Menos de 400 visitas.
- Riesgos: Gastar sin resolver EXP-001. Solo después de EXP-001.

**EXP-003 · Política legal y garantía clara** — estado: pendiente de aprobación · prioridad P2
- Problema: 786 sesiones → 10 carritos (1,3%).
- Evidencia: Competidores destacan garantía de 12 meses / 1 año / 120 días; Flubberhome ofrece cambios 30 días sin abrir.
- Hipótesis: Una política que cumple la ley (10 días de arrepentimiento sin costo, 6 meses de garantía) y una línea clara en la ficha suben el paso visita → carrito.
- Variable: Política de reembolso + línea de garantía en la ficha
- Constantes: Precio, anuncios, tráfico.
- Métrica principal: Sesiones con carrito / sesiones.
- Protección: Llegada al checkout; consultas por WhatsApp/Instagram.
- Presupuesto máximo (sujeto a aprobación): 0 extra (se mide con el tráfico de EXP-002).
- Duración: Comparación antes/después con ≥ 400 sesiones en cada tramo.
- Éxito: Carrito ≥ 2,5% de las sesiones.
- Fracaso: Sin cambio con ≥ 400 sesiones.
- Inconcluso: Menos sesiones.
- Riesgos: Comparación antes/después, no A/B: estacionalidad. La política la decide el dueño.

**EXP-004 · Ángulo creativo: 'tu tónico en la raíz, no en tus manos'** — estado: propuesto · prioridad P3
- Problema: Necesitamos un mensaje diferenciado sin claims médicos.
- Evidencia: Competidores prometen crecimiento; los genéricos de Amazon venden 'zero mess'. Nuestro producto tiene depósito real (bible/product).
- Hipótesis: Mostrar el problema cotidiano (aplicar el tónico con los dedos, se ensucia el pelo y las manos) genera clics con más intención que 'masaje relajante'.
- Variable: Gancho y guion (un video nuevo).
- Constantes: Mercado, presupuesto y destino iguales a EXP-002; control = V10.
- Métrica principal: Costo por inicio de pago vs control.
- Protección: Retención de video (ThruPlay / reproducción 3 s), CTR de enlace, costo por visita.
- Presupuesto máximo (sujeto a aprobación): 30, dentro de EXP-002 como segundo anuncio, sujeto a aprobación.
- Duración: Hasta 2.000 impresiones por anuncio.
- Éxito: ≥ 20% menos costo por visita con igual o mejor tasa de carrito.
- Fracaso: Peor que el control en costo por visita y carrito.
- Inconcluso: Menos de 2.000 impresiones.
- Riesgos: Usar el producto mal en el video (sin agua, sin espuma). Revisar con la skill creativa.
- Concepto creativo: Microdrama Edificio Flubber: Juli le explica a Rama, que se pone el tónico con los dedos frente al espejo, cómo cargar el depósito y aplicarlo con el pelo seco.
- Gancho: Primer plano: dedos pegoteados de tónico y Rama diciendo '¿otra vez el pelo grasoso?'. Texto: '¿Te ponés el tónico con los dedos?'
- Guion: 0–2 s dedos y frustración · 2–6 s Juli aparece con el ScalpCare · 6–14 s carga el depósito, intensidad suave, círculos lentos con pelo seco · 14–20 s Rama mira sus manos limpias · 20–25 s producto + 'Conocé ScalpCare Pro™'.
- Texto principal: Tu tónico va a la raíz, no a tus dedos. ScalpCare Pro™ tiene un depósito atrás: lo cargás, elegís una de sus 3 intensidades y lo pasás suave sobre el pelo seco. Recargable por USB-C.
- Titular: Aplicá tu tónico sin ensuciarte
- Llamada a la acción: Conocé ScalpCare Pro™
- Formato: Video vertical 9:16, 20–25 s, subtítulos, etiqueta de contenido con IA.

## I. Rentabilidad

| Producto | Precio | Costo unitario | Margen bruto | CPA máx. (costos conocidos) | CPA máx. (escenario) | ROAS de equilibrio (escenario) |
| --- | --- | --- | --- | --- | --- | --- |
| ScalpCare Pro 1 unidad | USD 41.93 | USD 18.91 | USD 23.02 | USD 17.82 | USD 18.83 | 2.23 |
| ScalpCare Pro Pack Dúo | USD 71.88 | USD 37.82 | USD 34.06 | USD 15.15 | USD 18.87 | 3.81 |
| ScalpCare Pro Pack Familiar | USD 89.85 | USD 56.73 | USD 33.12 | USD 11.98 | USD 16.13 | 5.57 |
| Hidrolavadora inalámbrica XS-003 (Black) | USD 99.90 | USD 57.54 | USD 42.36 | USD 29.97 | USD 32.37 | 3.09 |

- Escenario = ESTIMACIÓN: 10% de comisiones e impuestos sobre el precio y USD 8 de envío cuando el envío es gratis. No es un dato.
- Ventas verificadas Shopify en el período: 0 pedidos, USD 0.00. Ingresos atribuidos por Meta: USD 0.00.

## J. Alertas

- **[P1] USD 70.48 gastados en el período sin compras** · ya conocida · detectada 2026-12-03T23:46-03:00 · veces: 15 · confianza media · impacto: Gasto sin retorno verificable. · acción: Antes de reactivar gasto, probar el checkout de punta a punta y revisar la oferta (ver experimentos).
- **[P1] Tráfico sin ventas: 0 pedidos en 365 días** · ya conocida · detectada 2026-10-17T14:21-03:00 · veces: 117 · confianza alta (hecho) / media (causa) · impacto: Todo gasto en anuncios es improductivo hasta resolverlo. · acción: EXP-001 (compra de prueba) antes de cualquier gasto nuevo; después EXP-002 y EXP-003. · requiere aprobación
- **[P1] Posible cobro en pesos del monto en dólares con Mercado Pago** · ya conocida · detectada 2026-10-17T23:46-03:00 · veces: 116 · confianza baja · impacto: Bloquea o arruina las ventas en Argentina. · acción: Compra real con Mercado Pago (reembolsable). Si cobra en ARS, desactivarlo. · requiere aprobación
- **[P1] Escalafy lleva 40 horas sin actualizar los datos de Meta, con la XS-003 activa** · ya conocida · detectada 2026-12-07T23:46-03:00 · veces: 3 · confianza alta (hecho) / baja (causa) · impacto: El monitor está ciego sobre la XS-003 (ACTIVE, 30.000 ARS/día, USD 20,48 por encima de la regla de corte sin ventas): el gasto del 07/12 y del 08/12 es desconocido y no puede alertar si se dispara. · acción: Hoy: mirar el gasto del 07/12 y 08/12 en Ads Manager y pedir una resincronización de Meta en Escalafy (Integraciones). El monitor no toca la conexión ni la campaña.
- **[P1] Hay gasto o campañas activas durante la pausa intencional** · ya conocida · detectada 2026-11-30T15:46-03:00 · veces: 25 · confianza alta · impacto: Gasto no aprobado. · acción: Confirmar con el dueño quién lo activó y si estaba aprobado. · requiere aprobación
- **[P1] XS-003 activa otra vez y ya pasó los USD 50 de la regla de corte, sin compras** · ya conocida · detectada 2026-12-03T23:46-03:00 · veces: 15 · confianza alta · impacto: Cada día activa suma hasta ~USD 30 sin evidencia de que el checkout funcione. · acción: El dueño decide: pausar según la regla, o seguir con un límite nuevo explícito. Antes, la compra de prueba. El monitor no pausa ni modifica nada sin aprobación expresa. · requiere aprobación
- **[P2] Políticas reescritas para la XS-003 (03/12); falta identificar al vendedor** · ya conocida · detectada 2026-10-17T23:46-03:00 · veces: 116 · confianza alta (hecho) / baja (riesgo legal) · impacto: Menor que antes: las políticas existen y son coherentes con el producto. · acción: Revisar con un profesional si hace falta identificar al vendedor y suavizar la condición de 'sin uso'. · requiere aprobación
- **[P2] La cuenta publicitaria tiene 2 píxeles con el mismo nombre** · ya conocida · detectada 2026-10-28T15:46-03:00 · veces: 84 · confianza media · impacto: Optimización y medición rotas cuando vuelvan las campañas. · acción: En Events Manager: ver cuál de los dos recibe eventos de flubberhomme.com y usar solo ese en los conjuntos. No borrar nada sin revisar. · requiere aprobación
- **[P2] Campaña XS-003 reactivada el 03/12 con 4 anuncios copiados** · ya conocida · detectada 2026-11-30T15:46-03:00 · veces: 25 · confianza alta (hecho) / baja (quién la creó) · impacto: Gasto real nuevo; el límite aprobado en la configuración era USD 0 (pausa) o USD 6/día en fase 1. El presupuesto cargado (30.000 ARS/día) supera ese límite. · acción: El dueño confirma que la reactivación es intencional y el presupuesto que quiere. · requiere aprobación
- **[P2] La XS-003 entrega un día sí y otro no, con todo activo** · ya conocida · detectada 2026-12-04T15:46-03:00 · veces: 13 · confianza media · impacto: La entrega intermitente impide que Meta aprenda y concentra el gasto en pocos días. · acción: El dueño revisa en Ads Manager el límite de gasto de la cuenta, Facturación y el estado de los anuncios.
- **[P2] El gasto fuerte del 26/11 fue antes de que existiera la ficha activa del producto** · ya conocida · detectada 2026-11-30T15:46-03:00 · veces: 25 · confianza baja · impacto: Explicaría 107 visitas con 1 solo agregado al carrito. · acción: El dueño confirma la URL de destino de los anuncios y abre la ficha desde un celular.
- **[P2] 3 checkouts de la campaña XS-003, sin compra** · ya conocida · detectada 2026-12-01T15:46-03:00 · veces: 22 · confianza baja · impacto: Si el checkout falla, todo el gasto de la campaña se pierde. · acción: Hacer la compra de prueba (EXP-001) antes de que la campaña llegue a USD 50.
- **[P2] La tienda pasó de un solo producto (XS-003) a cuatro activos, con un tema nuevo** · ya conocida · detectada 2026-12-02T23:46-03:00 · veces: 18 · confianza alta (hecho) / media (intención) · impacto: Cambia el foco del monitor: los hallazgos y la competencia de ScalpCare dejan de ser prioritarios. · acción: El dueño confirma que XS-003 es el producto principal y que el tema nuevo está listo para clientes. Con eso, el registro de competencia pasa a hidrolavadoras inalámbricas.
- **[P2] Tres productos nuevos publicados sin costo cargado ni compra de prueba** · ya conocida · detectada 2026-12-05T07:46-03:00 · veces: 11 · confianza alta (hecho) / media (intención) · impacto: Riesgo de margen mal medido y de vender sin poder cumplir (envío, plazos, política) si llegan pedidos. · acción: Cargar el costo de cada variante, confirmar proveedor y plazos de envío a EE. UU., revisar que las políticas cubran estos productos y hacer una compra de prueba antes de pautarlos.
- **[P2] Cuatro campañas nuevas creadas en pausa para los productos nuevos** · ya conocida · detectada 2026-12-06T23:46-03:00 · veces: 6 · confianza alta (hecho) / media (intención) · impacto: Si se activan, el gasto diario podría multiplicarse por encima de los USD 6/día y USD 180/mes aprobados en la fase 1. · acción: Antes de activarlas: definir presupuesto total aprobado, cargar costos, hacer la compra de prueba y resolver por qué la XS-003 no vende. El monitor no activa ni modifica nada. · requiere aprobación

## K. Decisiones pendientes (requieren aprobación expresa)

1. Pausar la XS-003 según la regla de corte (USD 50 con ≥ 3 checkouts y 0 compras) o seguir con un límite nuevo explícito; hacer la compra de prueba.
2. Confirmar que la Hidrolavadora XS-003 es el producto principal y que el tema 'FH 03-12 Ficha y carrito (revisar)' está listo para clientes.
3. Completar el pedido de prueba #D1 (link enviado el 17/10).
4. Compras reales con Mercado Pago y PayPal, y reembolsarlas.
5. Permitir facebook.com y graph.facebook.com en la red del entorno, o reconectar Adspirer.
6. Revisar con un profesional las políticas nuevas (identificación del vendedor y condición de 'sin uso' para devolver).
7. Antes de pautar los tres productos nuevos publicados: cargar costos, confirmar proveedor y envío, y hacer una compra de prueba.
8. Aprobar o no las 4 campañas nuevas en pausa y su presupuesto (fase 1 aprobada: USD 6/día, USD 180/mes).

## L. Estado de la ejecución

- Inicio: 2026-12-08T15:46:33-03:00 · Fin del análisis: 2026-12-08T15:47:03-03:00
- Completado: Escalafy: reporte por campaña con días, catálogo de campañas, cuentas y activos
- Completado: Shopify: pedidos (0), productos y costos, políticas, #D1 (OPEN) y tema principal
- Completado: Competencia: Beltronic y Nordic Biolabs
- Parcial: Escalafy: datos de Meta sin sincronizar desde 07/12 02:30 UTC
- Falló: Competencia: Hairrova no se pudo leer
- Falló: Shopify: embudo de sesiones no disponible
- Falló: Biblioteca de anuncios de Meta: bloqueada por la red
- Próxima ejecución programada: 2026-12-08 23:46 (America/Argentina/Buenos_Aires) — tarea trig_01W98gbW1v5HysUuvdqXiFXe
- Snapshot: data/snapshots/2026-12-08T15-46-03-00.json
