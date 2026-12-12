# Estructura del corpus

El corpus ADJ está organizado en cinco bloques, con separación estricta entre documentos
originales convertidos, expedientes, metadatos, inventario e incidencias:

| Bloque | Contenido | Regla |
|---|---|---|
| `AUTOS_RESOLUTIVOS/` | Un archivo Markdown por auto resolutivo (`AUTO-000001.md`…) | Contenido íntegro + frontmatter YAML de metadatos y trazabilidad |
| `EXPEDIENTES/<proceso>/` | Carpeta por número de proceso | Solo se agrupa por número de proceso explícito (nombre o contenido); nunca por similitud |
| `METADATOS/` | `documentos.json`, `documentos_completos.json`, `expedientes.json`, `relaciones.json` | Fuente estructurada única; el CSV se deriva de aquí |
| `INVENTARIO/` | CSV + MD + materias, duplicados, pendientes | Localiza cualquier auto y permite recuperar su original |
| `REVISION/` | Errores de OCR, ilegibles, relaciones inciertas, incidencias, progreso | Todo problema documental se registra aquí |
| `DOCUMENTACION/` | Esta carpeta | Decisiones de estructura y método |

## Trazabilidad de cada auto

Cada `AUTO-XXXXXX.md` conserva en su encabezado: `original_name`, `drive_path` (ruta completa
en Drive), `drive_url`, `drive_id`, `drive_modified` (fecha de modificación en Drive, no
confundir con la fecha de emisión del auto), `original_format`, `processed_at` y
`conversion_status`. Los originales en Drive **no se modifican ni se eliminan**.

## Convenciones de estados

- `pending` — inventariado, aún no convertido.
- `converted_unverified` — convertido; pendiente de verificación humana integral.
- `partial` / `failed` — conversión incompleta o fallida (se registra causa en `REVISION/`).
- `verified` — conversión revisada contra el original (ninguno aún en esta entrega).

## Carpeta ANALISIS/ (Fase 2, añadida 2026-12-12)

- `AUTO-XXXXXX_analisis.md` (1099): tarjeta de análisis por auto con los datos observados extraídos
  del texto (materia confirmada con evidencia textual, tipo de resolución, partes, unidad judicial,
  cantón, fecha de redacción y su fuente, fundamentos citados, extracto de la parte resolutiva y
  transcripción del resumen de fácil comprensión).
- Índices: `indice_materias.md`, `indice_tipos_resolucion.md`, `indice_cronologico.md` (por año de
  redacción, no de apertura), `indice_expedientes.md`, `indice_fundamentos.md`,
  `resumen_estadistico.md`.
- `fase2_extracciones.json`: consolidado crudo por documento (incluye lotes
  `extraccion_loteNN.json` intermedios).
- Metodología: `DOCUMENTACION/metodologia_de_analisis_fase2.md`.
