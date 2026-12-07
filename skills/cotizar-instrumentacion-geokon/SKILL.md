---
name: "cotizar-instrumentacion-geokon"
description: "Úsala en todo el ciclo de cotizar instrumentación geotécnica Geokon para un cliente de Geomecánica Latina (piezómetros, cables, inclinómetros, extensómetros, celdas, lectoras, dataloggers GeoNet): requerimiento del cliente, configuración, costeo, orden a Geokon, revisión del Sales Acknowledgement y oferta final."
---

# Cotizar instrumentación Geokon para un cliente de Geomecánica Latina

Daniel de la Sota es coordinador comercial de Geomecánica Latina S.A. (Perú), agente autorizado de Geokon (EE.UU.). Está aprendiendo el oficio, así que hay que explicarle cada paso con detalle, en español.

## Cómo trabajar con Daniel
- Ir **un paso a la vez**, con todo el detalle. No pasar al siguiente hasta cerrar el actual.
- Decir los supuestos de forma explícita y dar avances concretos (tablas, montos, textos listos para enviar).
- Al cerrar cada paso, decir qué falta confirmar y quién lo confirma: el cliente o Geokon.
- Guardar la configuración y las decisiones de cada cotización en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\01_COMERCIAL\` como `AAAA-MM-DD_cotizacion-geokon-<instrumento>-<cliente>_v1.md` (regla de nombres de `00_LEEME.md`). Si esa carpeta no está conectada en el chat, pedirle acceso a Daniel antes de guardar. Nunca guardar en los archivos de un Proyecto de Claude.

## Fuentes (leerlas antes de empezar)
- **Lista de precios Geokon (única fuente de precios):** hoy la más reciente en el archivo es `X:\03_COMERCIAL\02_MARCAS_Y_REPRESENTACIONES\LISTAS_DE_PRECIOS\Geokon-Price-List-2025-REV-L 25 01_May 2025.xlsx`.
  - Una hoja por familia (Piezometers, Cables & Splice Kits, Inclinometers, Readouts Software, Dataloggers Software, Settlement Sensors, Pressure Cells, Load Cells, Extensometers, Strain Gauges, etc.). Columnas: `Model`, `Description`, `Per` (ea, m, ft), `USD Price`, `CAD Price`. Usar siempre los códigos métricos (`-M`, por metro).
  - `#` en el modelo = rango o largo a especificar (ej. `4500S-#` → `4500S-700KPA`). "On request" = pedir precio a Geokon. Leer las notas de la descripción ("discount is 10% max", "Long lead-time item", "Secondary Labeling with MSDS").
  - **Ojo:** en 2026 Geokon facturó los mismos ítems entre 1% y 2.5% por encima de esta lista, así que existe una lista más nueva. Pedirle a Geokon la lista vigente; mientras no llegue, costear con la lista 2025 + 2.5% y avisarlo.
- **Historial real de Geomecánica:**
  - Sales Acknowledgements de Geokon: `X:\05_LOGISTICA_E_IMPORTACIONES\03_CONFIRMACIONES_DE_PEDIDO_ACK\<año>\` (precio neto real, flete, incoterm, fecha de despacho).
  - Órdenes de compra a Geokon: `X:\05_LOGISTICA_E_IMPORTACIONES\02_ORDENES_DE_COMPRA_EMITIDAS\<año>\ORDENES DE COMPRA(S) EXTERIOR - IMPORTACIONES\` (número `I<año>-000NN`).
  - Cotizaciones enviadas: `X:\03_COMERCIAL\04_COTIZACIONES\<año>\01_PDF_ENVIADAS\` (formato proforma) y plantilla en `02_EDITABLES\FORMATO DE COTIZACIONES <año>_v1.xls`.
  - Fichas técnicas: `X:\03_COMERCIAL\02_MARCAS_Y_REPRESENTACIONES\GEOKON\FICHAS_TECNICAS\`. Cartas de representación: `...\GEOKON\CERTIFICADOS_DE_REPRESENTACION\`.
  - Guía general y términos y condiciones: `como-cotizar-geomec.md`, en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\01_COMERCIAL\`.

**Si no puedes leer la lista o el historial** (carpeta no conectada): pide acceso o que Daniel adjunte el archivo. **Nunca cotices con precios de memoria ni estimados.**

## Paso 1: entender qué necesita el cliente (preguntas)
Preparar preguntas concretas y en lenguaje simple:
1. Qué quiere medir y dónde: presión de poros (relaves, presas, taludes), deformación, asentamiento, carga, convergencia. Proyecto y unidad minera.
2. **Piezómetros:** rango según la columna de agua máxima esperada sobre el sensor (no la profundidad del taladro), con margen. Modelo: estándar 4500S, heavy duty 4500SH, ventilado, o resistente a corrosión (Cr-Ni / INCO) si el agua es agresiva.
3. **Cable:** largo por cada instrumento (lista tipo "5 @ 25 m, 3 @ 40 m") y tipo: PVC azul 02-250V6 (estándar), poliuretano, armado o multipar para recorridos largos.
4. **Lectura:** manual (GK-404 o GK-406) o automática (GeoNet 8940 local, 8910 LoRa, 8920 celular, 8950 satelital), y cómo quiere recibir los datos (software, cloud).
5. **Inclinómetros:** profundidad, casing (6400 ABS de 70 mm, tapas, pegamento), sonda portátil GK-604D con su largo de cable y software SiteMaster, o in-place 6180 (cantidad de segmentos y separación).
6. Instrumentos que ya tiene (lectoras, dataloggers, software), para no cotizar de más.
7. Instalación y capacitación: si las quiere (siempre como ítem aparte).
8. Para cuándo necesita la oferta y para cuándo los equipos.
9. Si es compra directa, licitación o portal de proveedores (Ariba, ASIP, etc.); si es licitación, pedir las bases.
10. Forma de pago y si tiene un presupuesto referencial.
Pasar unidades al sistema métrico (psi→kPa, ft→m) y mostrar la conversión.

## Paso 2: armar la configuración completa
**Regla madre: Geokon vende lo que se le pide.** Que el sistema funcione completo es trabajo de Geomecánica. Revisar:
- **Cable:** metraje por instrumento + ~10% de reserva; indicarlo en la orden como "Attach 02-250V6 cable in METERS as follows: N @ X m".
- **Empalmes:** kits 4500-9 / 4500-17 si habrá uniones de cable.
- **Lectura automática:** batería (ej. BAT-202) y kit de accesorios (KIT-GEONET-C) por datalogger; gateway/supervisor (8910-GTW) en redes LoRa; panel solar si no hay energía.
- **Protección:** caja terminal y protección contra rayos (4999) en sistemas cableados a una central.
- **Barómetro** (4580) si los piezómetros no son ventilados y se requiere corrección barométrica.
- **Inclinómetros:** casing, tapas de fondo y superficie, pegamento, duct tape; verificar el casing con un dummy probe antes de instalar.
- **Voltaje:** equipos con motor o cargador (ej. Nold DeAerator 2100) deben ir en versión compatible con 220 V / 60 Hz.
- **Sistemas de asentamiento:** el líquido requiere etiquetado y MSDS para el transporte.
- **Certificados de calibración** y un manual por instrumento.
Presentar una tabla con: qué es, código, unidad, cantidad y precio de lista. Explicar aparte cada cambio frente al pedido original y por qué.

## Paso 2B: costeo estimado (siempre en rango)
**Datos vigentes (actualizado: dic-2026; revisados contra ~35 Sales Acknowledgements de Geokon de 2026):**
- **Descuento de distribuidor según el tipo de producto** (factor sobre la lista 2025):
  - ×0.80 (20%): piezómetros 4500S/4500SH, cables (02-250V6, 02-187V3, multipar), sensores de temperatura 4700, dataloggers GeoNet 8940, sistema de inclinómetro GK-604D.
  - ×0.84: strain gauges 4150.
  - ×0.90 (10%): lectoras GK-404 y GK-406, accesorios de GK-604, multiplexores 8032.
  - ×0.84-0.94: sistemas de asentamiento 4600/4660 (la lista dice "10% max") y equipos Nold 2100.
  - ×1.00 (sin descuento): inclinómetros in-place 6180 y protección 4999; los kits de accesorios casi siempre sin descuento.
- En pedidos grandes Geokon puede dar algo más: visto ~6% adicional en un pedido de USD 38k.
- **Rangos altos de piezómetro:** 4500SH de 5 y 7.5 MPa costaron ~13% más que el precio genérico `4500SH-#` de la lista. Confirmar con Geokon.
- **Flete:** Geokon lo cotiza en el propio acknowledgement (línea "FREIGHT CHARGE" + seguro ~0.5%). Mediana ~9% del valor de la mercadería: 5-10% típico, 13-16% en pedidos con mucho cable, 20-37% en pedidos chicos o voluminosos. En Perú se suman agente de aduana, almacenaje y transporte local: logística total ≈ 12-18% sin IGV (el IGV es crédito fiscal).
- **Condiciones de Geokon:** pago Net 60 días; incoterm según el pedido (CIP Lima por aéreo Air-Sea o FedEx, EXW Lebanon NH, FCA, FOB Miami para marítimo).
- **Plazo de Geokon:** mediana 2 semanas desde el acknowledgement hasta el despacho (lectoras en stock: inmediato; cable multipar especial por marítimo: ~13 semanas).
- Dar dos montos: **peor caso** (lista vigente × factor, + flete 10%) y **mejor caso** (lista × factor, + flete 7%). Para pedidos chicos usar flete de 15-20%.

## Paso 3: solicitud a Geokon
Flujo real: cotización/consulta a Geokon → orden de compra de importación (`I<año>-000NN`) → Geokon responde con su Sales Acknowledgement, que hay que revisar apenas llega.
Correo en inglés a Ignacio Iglesias (iiglesias@geokon.com), Customer ID de Geomecánica: 4023. Debe incluir:
- Modelos exactos con rango, cantidades y el detalle de cable por instrumento ("N @ X m").
- Pedir: lista de precios vigente si aún no se tiene; flete a Lima en las dos opciones (aéreo Air-Sea y FedEx) con incoterm CIP Lima; fecha de despacho; pesos, medidas y bultos; certificados de calibración y de calidad físicos; un manual por instrumento; MSDS si aplica.
- Indicar RUC 20415405597 y los correos de facturación (importaciones@ y facturas@geomecanicalatina.com).
- Mostrarle a Daniel el borrador para que lo revise antes de enviarlo. Nunca enviarlo por él. El correo de Geomecánica no está en Gmail ni en Microsoft 365: entregar el borrador como texto listo para copiar en Outlook.

## Paso 4: revisar el Sales Acknowledgement de Geokon
- Comparar línea por línea: modelo, rango, cantidad y el detalle de largos de cable.
- Calcular el factor precio / lista por línea y verificar que coincida con la categoría del paso 2B. Si es mayor, puede ser lista nueva o rango especial: preguntar.
- Revisar flete y seguro, incoterm, medio de envío ("Ship Via") y fecha de despacho por línea.
- Revisar las notas: manuales, certificados, correos de facturación, comentarios de revisión ("REV NOTES").
- Antes de pagar, confirmar los datos bancarios por teléfono (riesgo de fraude).

## Paso 5: oferta al cliente
Formato proforma de Geomecánica (plantilla `FORMATO DE COTIZACIONES <año>_v1.xls`): cabecera, título del proyecto, tabla por secciones (ÍTEM / MODELO / DESCRIPCIÓN / Unid. / CANT. / P. UNIT / P. TOTAL) con el detalle de cable "N @ X m = total", subtotal en US$ sin IGV puesto en Lima, condiciones y firma. Numeración `<AA><NNNN>-GLSA ver.N`; guardar el PDF en `X:\03_COMERCIAL\04_COTIZACIONES\<año>\01_PDF_ENVIADAS\` como `<N°>_COTIZACIÓN_INSTRUMENTACIÓN_<INSTRUMENTO>_<CLIENTE>_<año>_<versión>.pdf`.
- **Referencias históricas de precio de venta (2026, sin IGV; son referencia, no política: Daniel decide el margen).** Geomecánica aplica un factor parejo por cotización sobre el costo neto de Geokon (antes de flete):
  - ×1.50 en proyectos grandes o estratégicos (ej. Antamina, ~USD 35k).
  - ×1.55-1.65 en pedidos medianos y grandes (AK Drilling y WSP, ~USD 62-63k; MDH, ~USD 18k).
  - ×1.67-1.70 en pedidos chicos o desde stock (GK-404 a USD 2,390; Explomin, ~USD 15k). En Explomin se puso un solo precio para todos los rangos de 4500SH, lo que en los rangos bajos llegó a ×2.4: cuidar esa coherencia.
  - Precios típicos: 4500S USD 557-564; 4500SH-700kPa USD 747; cable 02-250V6 USD 3.86-4.50 por metro.
- **Condiciones habituales:** plazo 3.5-4.5 semanas puesto en el almacén del cliente en Lima (desde stock, 2 días hábiles); transporte aéreo EE.UU.-Perú; pago con factura a 30 días desde la entrega (mineras y consultoras) o 100% contra entrega desde stock; validez 30 días; garantía 12 meses por defectos de fábrica; instalación y capacitación no incluidas (se cotizan aparte). Descuentos especiales solo para montos mayores a USD 10,000 o más de 5 unidades.
- **Representación:** las cartas de Geokon en el archivo (feb-2024 y set-2024) dicen "authorized agent", no "exclusive", y valen 2 años (la más reciente venció en set-2026). No escribir "representante exclusivo" salvo que Daniel tenga una carta vigente que lo diga. Antes de una licitación, pedir a Geokon una carta renovada.

## Paso 6: registro y seguimiento
- Registrar la oportunidad en el sistema de Notion de Daniel: cliente, instrumentos, monto ofertado, fecha de envío, validez y fecha del próximo seguimiento.
- Proponer la fecha del primer seguimiento (por defecto, 5 días hábiles después del envío) y un mensaje corto para ese seguimiento.
