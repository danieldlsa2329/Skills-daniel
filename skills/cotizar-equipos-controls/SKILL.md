---
name: "cotizar-equipos-controls"
description: "Úsala en todo el ciclo de cotizar equipos de laboratorio Controls Group para un cliente de Geomecánica Latina: cuando llega una lista de códigos o un requerimiento del cliente, al armar la configuración y el costeo, al pedir la cotización a Controls (Pietro), al revisar la cotización que devuelve Controls y al armar la oferta final y su seguimiento."
---

# Cotizar equipos Controls para un cliente de Geomecánica Latina

Daniel de la Sota es coordinador comercial de Geomecánica Latina S.A. (Perú) y distribuidor de Controls Group (Italia). Está aprendiendo el oficio sin el apoyo del equipo comercial, así que hay que explicarle cada paso como si no supiera nada del equipo, en español.

## Cómo trabajar con Daniel
- Ir **un paso a la vez**, con todo el detalle. No pasar al siguiente hasta cerrar el actual.
- Decir los supuestos de forma explícita y dar avances concretos (tablas, montos, textos listos para enviar).
- Al cerrar cada paso, decir qué falta confirmar y quién lo confirma: el cliente o Controls.
- Guardar la configuración y las decisiones de cada cotización en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\01_COMERCIAL\` como `AAAA-MM-DD_cotizacion-<equipo>-<cliente>_v1.md` (regla de nombres de `00_LEEME.md`). Si esa carpeta no está conectada en el chat, pedirle acceso a Daniel antes de guardar. Nunca guardar en los archivos de un Proyecto de Claude (Claude no puede escribir ahí).

## Fuentes (leerlas antes de empezar)
- **Lista de precios oficial de Controls (la única fuente de precios):** el archivo que Controls envía directamente, hoy `NEW_DISTRIBUTOR_PRICE_LIST_US_JUNE_2026 (16.06.2026).xlsx`, hoja `Foglio1`, unos 5,000 productos, todo en USD a precio de lista ("Base Price"). No usar bases propias ni enriquecidas para precios. Si hay una lista más nueva de Controls, usar esa.
  - Columnas: `Finished Product Family Code` (familia, ej. 28) + `Name` (código, ej. WF4150); el código completo es "28-WF4150". `Finished Product SubFamily` (subfamilia), `Long Description - English (1/2)` (texto oficial en inglés), `Unit Price` (precio de LISTA en USD), `Sale Unit` (unidad de venta: "Numero" = por unidad, o "Pack of N"), `Pricing Group` (BASKET 1, 2, 3, 4 o 7) y `Commodity Code` (partida arancelaria).
  - No tiene columna de voltaje: el voltaje se lee en la descripción y en el sufijo del código.
  - Algunas descripciones vienen vacías, con etiquetas HTML o con saltos de línea "_x000D_": limpiarlas al leer y, si no se entiende qué incluye el equipo, verificar en la web de Controls.
- Herramienta de costeo: `BASE COMERCIAL CONTROLS - Geomecanica.xlsx`, en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\01_COMERCIAL\INSTRUMENTACION GEOTECNICA\`. Hojas COTIZADOR, KITS y PARAMETROS.
- Reglas y trampas de cotización: `como-cotizar-geomec.md`, en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\01_COMERCIAL\`.
- Web de Controls (controls-group.com): sirve para verificar si un código sigue vigente y qué incluye.
- **Historial real de Geomecánica** (para precios de venta, plazos y descuentos reales; carpetas `X:\03_COMERCIAL` y `X:\05_LOGISTICA_E_IMPORTACIONES`):
  - Confirmaciones de pedido de Controls (ACK): `X:\05_LOGISTICA_E_IMPORTACIONES\03_CONFIRMACIONES_DE_PEDIDO_ACK\<año>\`. Muestran el precio neto real que cobró Controls.
  - Órdenes de compra a Controls: `X:\05_LOGISTICA_E_IMPORTACIONES\02_ORDENES_DE_COMPRA_EMITIDAS\<año>\ORDENES DE COMPRA(S) EXTERIOR - IMPORTACIONES\` (número `I<año>-000NN`).
  - Costeos de importación: `X:\05_LOGISTICA_E_IMPORTACIONES\08_COSTEO_DE_IMPORTACIONES\<año>\` (hasta 2024).
  - Cotizaciones enviadas a clientes: `X:\03_COMERCIAL\04_COTIZACIONES\<año>\01_PDF_ENVIADAS\` y plantilla en `02_EDITABLES\FORMATO DE COTIZACIONES <año>_v1.xls`.
  - Listas antiguas: `X:\03_COMERCIAL\02_MARCAS_Y_REPRESENTACIONES\LISTAS_DE_PRECIOS\`. Ojo: la lista de junio 2025 tiene precios con errores de dígitos (hay ítems 10 veces más baratos o más caros); no usarla para costear.

**Si no puedes leer la lista oficial o el COTIZADOR** (la carpeta no está conectada en este chat): pide acceso a la carpeta o que Daniel adjunte el archivo. **Nunca cotices con precios de memoria ni estimados.**

**Vigencia de la lista:** la lista actual es la de distribuidor de junio 2026. Si tiene más de 12 meses o Controls anunció una lista nueva, avisarle a Daniel antes de costear.

## Paso 1: entender qué necesita el cliente (preguntas)
El cliente suele mandar una lista de códigos sin decir para qué ensayo. Antes de cotizar, preparar preguntas concretas y en lenguaje simple:
1. Qué ensayo y qué norma (ej. CU ASTM D4767, UU ASTM D2850).
2. Tamaño de muestra y rango de presiones o cargas (ej. contrapresión, carga máxima).
3. Capacidad y precisión de sensores y celdas de carga. Ofrecer las opciones que existen en el catálogo; no inventar capacidades.
4. Qué equipos ya tienen: paneles de presión, registradores, software. Así se evita cotizar lo que no necesitan.
5. Formato de datos y software de procesamiento.
6. Consumibles: si los quieren incluidos o solo como precio referencial.
7. Dirección de entrega. No preguntar el voltaje: en Perú es 220 V / 60 Hz.
8. Para cuándo necesita la oferta y para cuándo el equipo (fecha límite).
9. Si es compra directa o **licitación pública**. Si es licitación, pedir las bases: cambian los documentos (carta de distribuidor autorizado, certificados, fichas técnicas) y los plazos son rígidos.
10. Forma de pago y si tiene un presupuesto referencial.
Pasar las unidades al sistema del catálogo (lbf→kN, psi→kPa, pulgadas→mm) y mostrar la conversión.

## Paso 2: armar la configuración completa
**Regla madre: Controls cotiza literalmente.** Pone precio a lo que se le pide y no revisa si el conjunto funciona. Armar la configuración completa es trabajo de Geomecánica.
Por cada código, leer la descripción completa (`Long Description - English`) y revisar:
- **Avisos en el texto:** "requires…", "not included", "cables not included (see code…)", "to be specified at time of order". Agregar lo que falte. Ejemplo: el Geodatalog 30-WF6008 necesita los cables 82-P9008/ELT.
- **Que cumpla lo pedido:** rango del sensor ≥ requisito (ej. 350 psi = 2,413 kPa → 0-2,000 kPa NO cumple; usar 0-3,500 kPa), recorrido del transductor ≥ deformación pedida, presión máxima de la celda ≥ presión de trabajo.
- **Voltaje:** buscar en la descripción 220-230 V a 60 Hz o 50-60 Hz. Evitar las versiones solo 50 Hz. Sufijos típicos: sin sufijo = 230V/50Hz; Y = 220V/60Hz; Z = 110V/60Hz. Si la descripción ofrece "X o Y", hay que indicarle a Controls la opción de 220V/60Hz.
- **Accesorios del tamaño correcto:** pedestal, tapa, soportes, herramientas de montaje.
- **Versiones con certificado (/C, /TC, /AC)** cuando el cliente pide precisión o trazabilidad.
- **Quitar** lo que el cliente ya tiene o no quiere.
Presentar una tabla con: qué es, código, cantidad y precio de lista. Explicar aparte cada cambio frente al pedido original y por qué se hizo.

## Paso 2B: costeo estimado (siempre en rango)
- El basket de cada código es la columna `Pricing Group` de la lista oficial.
- Costo EXW Liscate = Lista × factor del basket × (1 − descuento extra, si lo hay).
- **Datos vigentes (actualizado: dic-2026; revisados contra ~50 confirmaciones de Controls de 2025-2026):**
  - Factor por basket: BASKET 1 = ×0.77 (23%) y BASKET 2 = ×0.82 (18%), confirmados en decenas de ítems. BASKET 3 = ×0.87 (13%) y BASKET 7 = ×1.00 (sin descuento), consistentes con los pocos casos vistos. BASKET 4 = ×0.90 (10%), tomado de la tabla interna de Geomec, sin ningún caso real todavía: verificarlo en la cotización de Controls.
  - **Descuento extra:** no es automático ni fijo; Controls lo da por pedido y lo indica como "X% extra discount included" (el precio unitario ya lo incluye). Visto: 5% (equipos de carga puntual, corte directo), 7% (pedido de stock de ~USD 13k), 12-13% (equipos triaxiales de USD 13k-87k) y ~15% (proyecto de ~USD 34k). Lo obtuvieron 11 de 18 pedidos mayores a USD 5k; en pedidos chicos es raro.
  - **Embalaje:** 3.5% del neto, mínimo USD 25 (hubo una excepción de 2.5%).
  - **Condiciones de Controls:** EXW Liscate (los repuestos chicos van por courier DAP); pago por transferencia a 30 días.
  - **Plazo de Controls (ex works):** equipos de más de USD 3k, mediana 9 semanas (rango 5-13); repuestos en stock, ~1 semana. Geomec suele ofrecer al cliente 10-13 semanas para equipos importados.
  - **Cambio de lista:** en 2026 Controls aplicó los precios nuevos desde mayo, antes de la fecha oficial de la lista (16-jun). Confirmar con Pietro qué lista aplica cuando se está cerca de un cambio.
- Dar dos montos: **peor caso** (solo basket) y **mejor caso** (basket + 5% extra, lo más frecuente). Solo en proyectos grandes (más de USD 30k) o con competencia, plantear pedir 10-13%.
- Para el precio puesto en Lima, usar el COTIZADOR (margen, TC, IGV). Costos de importación sin IGV (el IGV es crédito fiscal), según los costeos reales de 2023-2024: aéreo de USD 3k-6k ≈ +15-17%; aéreo menor a USD 1.2k ≈ +25-40%; marítimo de ~USD 34k ≈ +6%; piezas voluminosas y baratas (tubos, manguitos) pueden duplicar o triplicar su costo. Ad valorem: 0% en la mayoría de equipos (partida 9024), 4-6% en algunos accesorios. El 25% del COTIZADOR es un promedio prudente: ajustarlo según el tamaño y el transporte del pedido, y avisar que estos datos son de 2023-2024.
- Los consumibles referenciales van aparte, con precio unitario por unidad de venta (columna `Sale Unit`: un "Pack of 100" es el precio del paquete, no de cada unidad), sin sumarlos al total.

## Paso 3: solicitud de cotización a Controls
Flujo real en Geomec: cotización de Controls → orden de compra de importación (`I<año>-000NN`) → Controls responde con su confirmación de pedido (ACK), que hay que revisar apenas llega (códigos y cantidades), porque Controls pide reclamar cualquier diferencia de inmediato.

Correo en inglés a Pietro Zandonai (pietro.zandonai@controls-group.com), cliente Geomecánica 21326. Debe incluir:
- La lista exacta de códigos y cantidades, con la versión de voltaje correcta.
- Las preguntas técnicas que el catálogo no resuelve: qué incluye cada equipo, conectores y compatibilidad con equipos de terceros, precisión y resolución, capacidades del software.
- Pedirle a Controls que **verifique que la configuración esté completa** para el ensayo indicado.
- Lo que Controls nunca entrega si no se pide: plazo de entrega; pesos, medidas y número de bultos; validez de 60-90 días (por defecto es de 30); cotización FCA además de EXW; moneda (USD); datos bancarios completos.
- Mostrarle a Daniel el borrador para que lo revise antes de enviarlo. Nunca enviarlo por él. El correo de Geomecánica no está en Gmail ni en Microsoft 365: entregar el borrador como texto listo para copiar en Outlook.

## Paso 4: revisar la cotización que devuelve Controls
- Comparar ítem por ítem con lo pedido: códigos, voltajes y cantidades.
- Calcular el factor cotizado / lista por ítem y verificar que coincida con el basket (0.77 / 0.82 / 0.87 / 0.90 / 1.00). Si es menor, ver qué % de descuento extra aplicaron; si es mayor, revisar si usaron una lista más nueva.
- Verificar el embalaje (3.5%, mínimo USD 25).
- Revisar la validez: hay que revalidar con Controls ANTES de ofertar al cliente si el cierre va a tomar tiempo.
- Anotar el origen y la partida arancelaria por ítem para importaciones (el origen puede ser mixto: Italia, India, EE.UU., Reino Unido).
- Antes de pagar, confirmar los datos bancarios por teléfono con Pietro (riesgo de fraude).

## Paso 5: oferta al cliente
Armar la oferta en soles o USD con el COTIZADOR y la plantilla `FORMATO DE COTIZACIONES <año>_v1.xls`. Separar equipo principal, opcionales y consumibles referenciales. Indicar plazo, garantía (Controls da 12 meses; 24 meses en la sección 50), condiciones y validez alineada con la de Controls.
- Numeración y archivo: `<AA><NNNN>-GLSA v.N`; guardar el PDF en `X:\03_COMERCIAL\04_COTIZACIONES\<año>\01_PDF_ENVIADAS\` como `<N°>_COTIZACIÓN_<EQUIPO>_CONTROLS_<año>_<versión>.pdf`.
- **Referencias históricas de precio de venta (2026, sin IGV; son referencia, no política: Daniel decide el margen):**
  - Equipo de carga puntual 32-D0550 desde stock: USD 5,990 (≈1.46 × lista 2026; ≈1.8 × costo EXW).
  - Repuestos y accesorios: ≈2.5-3.3 × costo EXW (ej. placas cónicas 32-D0550/A7 a USD 280-290).
  - Ventas a GeoXcava (empresa del grupo): ≈0.94 × lista (≈1.35 × costo EXW).
- **Condiciones habituales de Geomec:** validez 30 días; pago 50% de adelanto y 50% contra entrega (desde stock, a veces 100% anticipado); garantía de 1 año ante el cliente; entrega en Lima (montos mayores a USD 1,000 en el almacén del cliente); plazo: stock 2 días a 3 semanas, importados 10-13 semanas. Descuentos especiales al cliente solo para montos mayores a USD 10,000 o más de 5 unidades (ej. −2.5%).

Armarla como documento, siempre con esta estructura:
1. Presentación breve de Geomecánica Latina como distribuidor de Controls Group.
2. Alcance: qué ensayo y qué norma cubre la configuración.
3. Tabla de precios: equipo principal, opcionales y consumibles referenciales, por separado.
4. Condiciones: plazo de entrega, forma de pago, lugar de entrega, garantía.
5. Validez de la oferta (alineada con la de Controls) y datos de contacto.

## Paso 6: registro y seguimiento
- Registrar la oportunidad en el sistema de Notion de Daniel: cliente, equipo, monto ofertado, fecha de envío, validez y fecha del próximo seguimiento.
- Proponer la fecha del primer seguimiento (por defecto, 5 días hábiles después del envío) y un mensaje corto para ese seguimiento.