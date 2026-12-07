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
- Guardar la configuración y las decisiones en la carpeta `claude/` del proyecto "Area comercial" como `cotizacion-<equipo>-<cliente>.md`. Si no está claro dónde queda esa carpeta en el chat actual, preguntarle a Daniel antes de guardar.

## Fuentes (leerlas antes de empezar)
- **Lista de precios oficial de Controls (la única fuente de precios):** el archivo que Controls envía directamente, hoy `NEW_DISTRIBUTOR_PRICE_LIST_US_JUNE_2026 (16.06.2026).xlsx`, hoja `Foglio1`, unos 5,000 productos, todo en USD a precio de lista ("Base Price"). No usar bases propias ni enriquecidas para precios. Si hay una lista más nueva de Controls, usar esa.
  - Columnas: `Finished Product Family Code` (familia, ej. 28) + `Name` (código, ej. WF4150); el código completo es "28-WF4150". `Finished Product SubFamily` (subfamilia), `Long Description - English (1/2)` (texto oficial en inglés), `Unit Price` (precio de LISTA en USD), `Sale Unit` (unidad de venta: "Numero" = por unidad, o "Pack of N"), `Pricing Group` (BASKET 1, 2, 3, 4 o 7) y `Commodity Code` (partida arancelaria).
  - No tiene columna de voltaje: el voltaje se lee en la descripción y en el sufijo del código.
  - Algunas descripciones vienen vacías, con etiquetas HTML o con saltos de línea "_x000D_": limpiarlas al leer y, si no se entiende qué incluye el equipo, verificar en la web de Controls.
- Herramienta de costeo: `BASE COMERCIAL CONTROLS - Geomecanica.xlsx` (misma carpeta). Hojas COTIZADOR, KITS y PARAMETROS.
- Documentos del proyecto: `claude/como-cotiza-controls.md` (reglas, condiciones, trampas) y `claude/portafolio-controls-group.md`.
- Web de Controls (controls-group.com): sirve para verificar si un código sigue vigente y qué incluye.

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
- Costo EXW Liscate = Lista × (1 − descuento del basket) × (0.90 si Controls concede el 10% extra).
- **Datos vigentes (actualizado: dic-2026):** BASKET 1 = 23%, BASKET 2 = 18%, BASKET 3 = 13%. Los baskets 4 y 7 son desconocidos: preguntarlos a Controls y pedirle a Daniel que actualice el skill cuando los tenga.
- Embalaje: +3.5% del neto.
- Dar dos montos: peor caso (solo basket) y mejor caso (basket + 10% extra).
- Para el precio puesto en Lima, usar el COTIZADOR (importación 25% provisional, margen, TC, IGV). Avisar que el % de importación todavía es provisional.
- Los consumibles referenciales van aparte, con precio unitario por unidad de venta (columna `Sale Unit`: un "Pack of 100" es el precio del paquete, no de cada unidad), sin sumarlos al total.

## Paso 3: solicitud de cotización a Controls
Correo en inglés a Pietro Zandonai (pietro.zandonai@controls-group.com), cliente Geomecánica 21326. Debe incluir:
- La lista exacta de códigos y cantidades, con la versión de voltaje correcta.
- Las preguntas técnicas que el catálogo no resuelve: qué incluye cada equipo, conectores y compatibilidad con equipos de terceros, precisión y resolución, capacidades del software.
- Pedirle a Controls que **verifique que la configuración esté completa** para el ensayo indicado.
- Lo que Controls nunca entrega si no se pide: plazo de entrega; pesos, medidas y número de bultos; validez de 60-90 días (por defecto es de 30); cotización FCA además de EXW; moneda (USD); datos bancarios completos.
- Mostrarle a Daniel el borrador para que lo revise antes de enviarlo. Nunca enviarlo por él. El correo de Geomecánica no está en Gmail ni en Microsoft 365: entregar el borrador como texto listo para copiar en Outlook.

## Paso 4: revisar la cotización que devuelve Controls
- Comparar ítem por ítem con lo pedido: códigos, voltajes y cantidades.
- Calcular el factor cotizado / lista por ítem y verificar que coincida con el basket. Ver si aplicaron el 10% extra.
- Revisar la validez: hay que revalidar con Controls ANTES de ofertar al cliente si el cierre va a tomar tiempo.
- Anotar el origen y la partida arancelaria por ítem para importaciones (el origen puede ser mixto: Italia, India, EE.UU., Reino Unido).
- Antes de pagar, confirmar los datos bancarios por teléfono con Pietro (riesgo de fraude).

## Paso 5: oferta al cliente
Armar la oferta en soles o USD con el COTIZADOR. Separar equipo principal, opcionales y consumibles referenciales. Indicar plazo, garantía (12 meses; 24 meses en la sección 50), condiciones y validez alineada con la de Controls.

Armarla como documento, siempre con esta estructura:
1. Presentación breve de Geomecánica Latina como distribuidor de Controls Group.
2. Alcance: qué ensayo y qué norma cubre la configuración.
3. Tabla de precios: equipo principal, opcionales y consumibles referenciales, por separado.
4. Condiciones: plazo de entrega, forma de pago, lugar de entrega, garantía.
5. Validez de la oferta (alineada con la de Controls) y datos de contacto.

## Paso 6: registro y seguimiento
- Registrar la oportunidad en el sistema de Notion de Daniel: cliente, equipo, monto ofertado, fecha de envío, validez y fecha del próximo seguimiento.
- Proponer la fecha del primer seguimiento (por defecto, 5 días hábiles después del envío) y un mensaje corto para ese seguimiento.