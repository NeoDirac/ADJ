# ADJ-CORPUS — Corpus documental de autos resolutivos

Corpus construido a partir de la carpeta **`Resoluciones`** de Google Drive (trabajo histórico de
aproximadamente dos años de una unidad judicial de familia, Ecuador). Fase 1 del sistema **ADJ**
(Asistente Documental Judicial): digitalización, conversión, organización y trazabilidad.

## Qué contiene

```text
ADJ-CORPUS/
├── README.md                        ← este archivo
├── INVENTARIO/
│   ├── inventario_general.csv       ← inventario completo con estado de cada documento
│   ├── inventario_general.md       ← mismo inventario en tabla
│   ├── materias_identificadas.md    ← materias detectadas y conteos
│   ├── duplicados_y_versiones.md    ← grupos de duplicados exactos (hash MD5)
│   └── documentos_pendientes.md     ← pendientes de conversión y carpetas por re-sincronizar
├── AUTOS_RESOLUTIVOS/               ← AUTO-000001.md … (contenido íntegro + frontmatter de metadatos)
├── ANALISIS/                        ← FASE 2: tarjeta de análisis por auto + índices maestros
│   ├── AUTO-XXXXXX_analisis.md      ← materia confirmada, tipo de resolución, partes, fecha de redacción…
│   ├── indice_materias.md, indice_tipos_resolucion.md, indice_cronologico.md,
│   │   indice_expedientes.md, indice_fundamentos.md, resumen_estadistico.md
│   ├── reporte_fechas_drive.md      ← F2.1: qué guarda Drive y cómo se data el corpus
│   └── fase2_extracciones.json      ← consolidado crudo de la extracción
├── FASE3-EVOLUCION/                 ← FASE 3: análisis histórico de modelos de redacción (2023–2026)
│   ├── 00_RESUMEN_EJECUTIVO.md … 10_GUIA_REDACCION.md, README.md, EVIDENCIA/
│   └── CARACTERIZACION/            ← F3-A (ampliación): caracterización de casos
│       ├── 11_CATALOGO_VARIABLES.md · 12_MATRIZ_VARIANTES.md · 13_MAPA_EFECTOS.md
│       ├── 14_MATRIZ_PRECEDENTES.md · 15_CRITERIOS_COMPARACION.md
│       ├── 16_CASOS_SIN_EQUIVALENCIA.md · 17_GUIA_CARACTERIZACION_EXPEDIENTES.md
│       └── EVIDENCIA/               ← variables_por_auto.csv (1.099 autos) · combinaciones_resumen.csv
├── EXPEDIENTES/<número de proceso>/
│   ├── expediente.md                ← documentos del proceso, fechas, partes, unidad judicial
│   └── documentos_relacionados.md  ← lista con rutas de Drive de cada auto
├── METADATOS/
│   ├── documentos.json              ← resumen
│   ├── documentos_completos.json    ← metadatos de todos los documentos
│   ├── expedientes.json             ← agrupación por número de proceso
│   ├── relaciones.json              ← documento ↔ expediente ↔ Drive
│   └── drive_fechas.json            ← F2.1: fechas de Drive por documento (snapshot + eventos de copia)
├── REVISION/
│   ├── errores_ocr.md, documentos_ilegibles.md, relaciones_inciertas.md, incidencias.md
│   └── progreso.md                  ← estado del lote y cómo continuar
└── DOCUMENTACION/
    ├── estructura_del_corpus.md, convenciones_de_nombres.md, metodologia_de_conversion.md,
    ├── metodologia_de_analisis_fase2.md
```

## Estado FINAL de la entrega (Fase 1 completa)

- **Documentos inventariados:** 1109 (autos resolutivos: 1102; auxiliares/temporales: 7).
- **Autos convertidos a Markdown:** 1099 de 1102 — **100 % de los autos disponibles**.
- **Pendientes de conversión:** 0.
- **No convertibles por fuente eliminada en Drive:** 3 (`failed_source_deleted`; véase `REVISION/incidencias.md`).
- **Lotes completados:** lote 1, lote 2, lote 3, lote 4, lote 5, lote 6, lote 7, lote 8, lote 9, lote 10, lote 11, lote 12, lote 13, lote 14, lote 15, lote 16, lote 17 (17 lotes acumulativos y reanudables entre sesiones).
- **Expedientes con carpeta propia:** 855 (agrupación exclusivamente por número de proceso).
- **Duplicados exactos (MD5):** 49 grupos; todas las copias se conservan y quedan referenciadas.
- **Última actualización:** 2026-12-13 (Fase 3 completa + ampliación F3-A de caracterización de casos).

La conversión es **fiel**: el texto se transcribe íntegro del original (títulos, numeraciones,
VISTOS/PRIMERO/SEGUNDO…, POR LO TANTO), sin resúmenes ni correcciones. Cada `AUTO-XXXXXX.md`
incluye un encabezado YAML con la trazabilidad completa (nombre original, ruta de Drive, enlace,
fecha de modificación de Drive, id, formato, fecha de proceso y estado) y los metadatos extraídos
del contenido (número de proceso, materia, partes, unidad judicial, jueza, fecha de emisión,
audiencia relacionada).

## Convenciones

- `document_id` secuencial e independiente del proceso: `AUTO-000001` … (estable, no se reutiliza).
- Estados: `verified` · `converted_unverified` · `partial` · `failed` · `pending`.
- Un auto por archivo; los autos de un mismo expediente nunca se fusionan.
- Duplicados: se conservan todas las copias con su `document_id` propio y se anotan entre sí.

## Estado de la FASE 2 (análisis documental) — 2026-12-12, ampliada 2026-12-13 (capa F2.1)

La Fase 2 analizó el **texto completo de los 1099 autos** y añadió:

- `ANALISIS/` — una tarjeta de análisis por auto (`AUTO-XXXXXX_analisis.md`) con materia confirmada
  desde el texto, tipo de resolución, partes, unidad judicial, cantón, fecha de redacción,
  fundamentos citados, extracto de la parte resolutiva y transcripción del resumen de fácil
  comprensión redactado por el propio juzgado.
- Índices maestros: materias, tipos de resolución, cronológico por año de redacción,
  expedientes y fundamentos normativos con frecuencias.
- `INVENTARIO/inventario_general.csv` ampliado con las columnas de la Fase 2
  (`anio_apertura_expediente`, `fecha_redaccion`, `anio_redaccion`, `anio_redaccion_estimado`,
  `materia_confirmada_f2`, `tipo_resolucion_f2`, …).
- `EXPEDIENTES/*/expediente.md` con la sección «Cronología (Fase 2)» (orden por fecha de
  redacción de cada auto).
- `DOCUMENTACION/metodologia_de_analisis_fase2.md` — metodología, vocabularios controlados y
  reglas de honestidad (nada se infiere).

**Numeración de expedientes (aclaración del usuario):** `10203-AAAA-NNNN` = código de
jurisdicción (10203 = Unidad Judicial de la Familia de Ibarra) · **año de apertura** del
expediente · identificador. El año del expediente **no** es el año de redacción del auto; la
actualidad de cada auto se mide por su `fecha_redaccion` / `anio_redaccion` (literal en el auto)
y, en su defecto, por la estimación de la carpeta de entrega («entregados AAAA»).

Cobertura de la extracción: fecha de redacción literal 379/1099; año estimado por carpeta 415;
sin fecha 305; materia confirmada **1092/1099** (ampliada el 2026-12-13 con los vocabularios de
autos de archivo, adopción, declaración de paternidad, adolescentes infractores, abandono de
instancia y remates); tipo de resolución 1001/1099; unidad judicial 1082/1099; partes 565/1099.
Detalle en `ANALISIS/resumen_estadistico.md`.

**Capa F2.1 (2026-12-13) — fechas de Drive y datación final.** Verificación directa de muestra:
el `createdTime` de Drive es 2026-12-11 para todos (preparación del árbol «Resoluciones»; sin valor
de datación) y el `modifiedTime` (snapshot Fase 1) refleja eventos de copia (2025-03-07: 542 autos;
2026-02-09: 31) — posteriores a la redacción, no la representan. Datación final
(`anio_redaccion_final` + `fuente_anio_final` en inventario, tarjetas e índices): texto literal
379 · regla del usuario por año de apertura (2024-2026, validada 86-94%) 282 · año de carpeta
«entregados» 247 · sin datación 191 → **908/1099 autos con año de redacción**. Evidencias y
recomendaciones en `ANALISIS/reporte_fechas_drive.md` y `METADATOS/drive_fechas.json`.

## Estado de la FASE 3 — análisis histórico y caracterización (2026-12-13)

La Fase 3 dató 928 autos (84 %) con su jerarquía de datación y documentó la evolución 2023–2026 de
los modelos de redacción: estructura global, terminología, fundamentación, familias (alimentos,
divorcios, visitas y otras), patrones obsoletos, prácticas actuales y **guía de redacción** para el
futuro agente. Resultado completo en `FASE3-EVOLUCION/`.

**Ampliación F3-A — caracterización de casos, variables y variantes (misma fecha).** Sobre el texto
real de los 1099 autos: catálogo de 52 variables por materia con marca textual y autos fuente
(`11`), matriz de combinaciones observadas (~20 recurrentes explican el 80 % del corpus; ocasionales
y excepcionales separadas; hipotéticas marcadas aparte, `12`), mapa de efectos de cada variable
(modelo/bloque/dato/fundamento, `13`), matriz de precedentes por variante con maestro y respaldo
(`14`), criterios de comparación y composición con niveles de equivalencia A–D (`15`), casos sin
equivalencia exacta y su abordaje por precedentes parciales (`16`) y guía de caracterización de
expedientes para la entrada del futuro agente (`17`). Evidencia trazable por auto:
`FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/variables_por_auto.csv` (1.099 filas) y
`combinaciones_resumen.csv`. **No se construyó el agente ADJ ni código: esta fase produce la
estructura de conocimiento que lo fundamentará.**

## Reanudación y mantenimiento (siguientes fases)

La Fase 1 (digitalización y conversión) está **completa**. Para auditoría o re-procesos:

1. El estado por documento vive en `adj_work/documentos.json` (campo `conversion_status`) y en
   `INVENTARIO/inventario_general.csv` (columna `conversion_status`); cada registro incluye `drive_id`.
2. Pipeline: `scripts/start_lote.py` (selección de pendientes) → descarga desde Drive →
   `adj_work/originals/` → `scripts/convert_files.py` → `scripts/refresh_lote.py` →
   `scripts/finalize_expedientes.py` → `scripts/update_readme.py` → `scripts/sync_and_zip.sh`.
3. Los originales de Drive nunca se modifican ni eliminan; el corpus es una copia derivada.
4. La Fase 2 (análisis jurídico) parte de `METADATOS/`, `EXPEDIENTES/` y `INVENTARIO/`.
5. La Fase 3 y su ampliación F3-A parte de `AUTOS_RESOLUTIVOS/` + `INVENTARIO/inventario_general.csv`
   (materia, tipo de resolución y datación F3 por auto).
