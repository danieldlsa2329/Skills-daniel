---
name: "informe-capacitacion-geomec"
description: "Úsala cuando Daniel pida el informe final (o de ejecución y resultados) de un servicio de capacitación de Geomecánica Latina para un cliente minero: revisar el expediente (plan de aula, rúbrica, reportes diarios, registros de calificaciones, lista general, escaneos), conciliar trabajadores y horas, calcular aprobación y cobertura, y entregar Word + Excel editables con pendientes marcados."
---

# Informe final de un servicio de capacitación de Geomecánica Latina

Daniel de la Sota (Geomecánica Latina S.A., Perú) encarga el informe final de ejecución y resultados de una capacitación presencial dictada por Geomec a un cliente minero (primer caso: «Inestabilidad del macizo rocoso», Nexa Resources, UM El Porvenir y Atacocha, nov-dic 2026). El informe lo revisa un responsable de Geomec antes de ir al cliente, así que todo cambio sobre los documentos fuente debe quedar explicado.

## Cómo trabajar con Daniel
- En español, **un paso a la vez**, con supuestos explícitos al inicio de cada paso. Avanzar con lo que hay y marcar lo que falta; no detenerse a esperar evidencia.
- Tres lectores: gerencia (resumen ejecutivo de una página con 4 preguntas: qué se ejecutó, a quiénes llegó, qué muestran las evaluaciones, qué queda pendiente), supervisores (brechas por unidad y guardia) y equipo técnico (cada cifra verificable en un anexo).
- Guardar entregables en `C:\Users\DANIEL\Mi unidad\Daniel de la Sota\01_GEOMEC\02_PROYECTOS\<proyecto>\<subcarpeta del servicio>\` con nombre `AAAA-MM-DD_tema_vN` (nueva versión = vN+1, nunca "final"). Pedir acceso a la carpeta antes de guardar si no está conectada. Nunca escribir en los archivos del Proyecto de Claude.
- Los escaneos que Daniel adjunte se copian a `<subcarpeta>\Evidencias escaneadas\` renombrados `AAAA-MM-DD_<grupo>_<contenido>.pdf`.
- No enviar correos: el pedido de evidencias al cliente se entrega listo para copiar.

## Paso 1 · Inventario y tabla de verificación (primera respuesta)
1. Listar todos los archivos del expediente (`find`, `pdfinfo`, `pdftotext | wc -c`): distinguir PDF con texto (Word/Excel exportados) de escaneos (solo imágenes → mirarlos con Read, páginas de 20 en 20).
2. Extraer con `pdftotext -layout` y parsear con Python (`-I`): plan de aula, rúbrica, reportes diarios (campo "Actividades del servicio" y "Observaciones"), registros de calificaciones por grupo (encabezado: GRUPO, LUGAR, EXPOSITOR, HORA INICIO/FIN, FECHA por sesión; filas: N°, marcas de asistencia P/F/-, nombre, DNI, 14 valores) y lista general.
3. Entregar **una sola tabla**: dato · valor · fuente exacta (archivo, página/fila) · estado (`verificado documentalmente` / `reportado` / `contradictorio` / `pendiente`) · acción pendiente. Revisar expresamente las cifras preliminares que dio el responsable (N° de trabajadores, horas, guardias, cobertura).
4. Una sola lista de preguntas para el responsable, ordenadas por impacto (primero las que cambian alcance o indicadores).

## Paso 2 · Reconstrucción y conciliación (en código, nunca a mano)
- **Nomenclatura Geomec:** `GP n` = Grupo El Porvenir, `GA n` = Grupo Atacocha (prefijo = unidad, número correlativo). Varias personas comparten el mismo código de grupo. "Turno 1 / Turno 2 / General" es la modalidad de la sesión (2 h + 2 h en días consecutivos, o 4 h), **no** la guardia A/B/C. Si el cliente trabaja por guardias, la guardia solo sale del padrón del cliente.
- **Sesión** = grupo-día. Horas por diferencia inicio-fin del registro (no por la celda "N° de horas", que falla). Distinguir horas programadas (cronograma), horas dictadas y horas-persona (Σ asistentes × horas). Explicar la diferencia con las horas reportadas (bloques sin asistentes, grupos fuera de cronograma, grupos fusionados).
- **Personas:** identificador = DNI; cuando el DNI difiere entre registro y lista general, emparejar por nombre (difflib) y conservar ambos DNI. Detectar: DNI duplicados en un registro, archivos duplicados "(1)", resúmenes de grupo que no cuadran con las filas, encabezados cruzados (grupo/fecha), notas corridas de fila en el consolidado, filas sin grupo/nota, unidad (columna DIVISIÓN) distinta de la unidad del grupo.
- **Unidad del trabajador** = la del código de grupo donde se capacitó; la división declarada se conserva en otra columna para que el cliente decida.
- **Notas:** recalcular con la rúbrica GEO-REG-001 (participación 0-20 ×40 %; teórico = aciertos/15 × 20 ×30 %; práctico 0-20 ×30 %; entrada diagnóstica /20 no entra en la nota). Prevalece el registro por grupo (documento primario) sobre la lista general. Umbral: usar el que reproduce las condiciones registradas (15.5 en 2026) y reportar el efecto del umbral impreso en el examen (16) y del de la rúbrica (14); no cambiar condiciones firmadas.
- **Cobertura** = 100 × programados que cumplen el criterio / programados. Sin padrón → "no calculable" y dejar la hoja `Padron_programado` lista con fórmulas. Causas de inasistencia solo si están en los reportes diarios.
- **Entrada vs salida:** instrumentos distintos (entrada 10 preguntas × 2 pts; final 15 × 1 pt + práctico P16 equipos 3 pts + P17 pasivos 2 pts). Comparar como indicativo: N° de pares y diferencia media; excluir los 0 de entrada (ausentes al turno 1) en una segunda cifra.

## Paso 3 · Excel (openpyxl, fórmulas visibles)
Hojas: `LEEME`, `Verificacion`, `Cambios_editor`, `Sesiones` (una fila por grupo-día, columna Guardia en amarillo), `Grupos` (COUNTIF/AVERAGEIF sobre Evaluaciones + gráficos de barras), `Evaluaciones` (una fila por persona: valores registrados + columnas CALC + VERIF contra lista general), `Lista_general` (transcripción literal), `Conciliacion` (una fila por diferencia, con columna Decisión), `Indicadores` (por unidad y guardia; celda editable de nota mínima; bloque entrada vs salida), `Padron_programado` (plantilla amarilla), `Fotos` (código F-ddmm-nn), `Pendientes`. Amarillo = por completar; rojo claro = contradicción; verde = verificado. Verificar los totales recalculando con LibreOffice (`soffice --convert-to xlsx` y leer con `data_only=True`).

## Paso 4 · Word (python-docx; si el script supera ~120 KB, partirlo en bd1/bd2/bd3 y concatenar)
Orden fijo: carátula (marcar BORRADOR vN y fecha) · índice (campo TOC; indicar Ctrl+A F9) · **Nota del editor: cambios y supuestos** (tabla qué se hizo / por qué / dónde / decisión del revisor; mismo contenido que la hoja Cambios_editor) · resumen ejecutivo · antecedentes · objetivos · descripción y alcance (incluir nomenclatura GP/GA) · marco técnico y normativo (Ley 29783, DS 005-2012-TR, DS 024-2016-EM + DS 023-2017-EM + DS 034-2023-EM, Anexo 6; verificar en El Peruano y dejar los artículos como pendientes si no se confirman) · metodología (formatos reales de examen) · once módulos (cada uno abre con una pregunta de supervisor, respuesta clara, fundamento, riesgos y controles, competencias, temario vs evidencia, «resultado observado» solo con evaluación o registro; tabla pregunta del examen ↔ módulo) · ejecución por guardias (línea de tiempo matplotlib + matriz de sesiones + conciliación de horas + observaciones de los reportes) · participación y cobertura · evaluaciones (por unidad, efecto del umbral, por grupo, histograma) · análisis · brechas y limitaciones (tabla de verificación completa + preguntas al responsable) · conclusiones (cada una cita su hallazgo) · recomendaciones (cada una cita su brecha) · anexos 01-08 (fotos extraídas de los reportes con `pdfimages`, convertidas a JPG, código, fecha, pie de foto verificable; hojas de asistencia firmadas y exámenes escaneados cuando existan).
Cuadros y figuras con campo SEQ, fuente y una frase "qué muestra / por qué importa". Vacíos en amarillo `[PENDIENTE: dato concreto]`. Convertir a PDF con soffice para revisar páginas con Read antes de entregar.

## Paso 5 · Entrega
- Guardar Word, Excel y un `_preview_informe_vN.pdf`; mover versiones viejas de preview a `_to_delete/`.
- Documento aparte `AAAA-MM-DD_pendientes-y-decisiones-informe-<cliente>_vN.docx`: lo acreditado, pendientes por prioridad (quién, qué cambia, cómo se incorpora), decisiones del editor y resumen de la verificación.
- Resumen al usuario: qué cambió en esta versión, hallazgos nuevos, supuestos tomados y el único siguiente paso (normalmente: padrón del cliente → cobertura).

## Datos vigentes (actualizado: dic-2026)
- Rúbrica GEO-REG-001 v01 (01/11/2026): participación 40 % (asistencia 4, participación 8, examen de entrada 4, seguridad 4), teórico 30 %, práctico 30 % (instrumentos 8, pasivos 4, talleres 8).
- Plan de aula: 4 h por grupo, 12 tópicos (el 12, tajo abierto, está fuera de los once módulos del encargo), 3 talleres (Semáforo de la roca, Sobrerotura, Teléfono malogrado).
- Formato de hoja de asistencia del cliente Nexa: DD-ATA/EP-SDH-SDH-021-ES (DHO).
- Expositores 2026: Gaither de la Sota Pérez, Jaime Tapia Aguirre; apoyo Rocío Arapa / Jorge Espejo; supervisión Nexa Frank Rojas / Silvana Ortega / Angélica Rojas.
