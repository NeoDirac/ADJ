# Progreso del procesamiento

- Fecha de proceso: 2026-12-12
- Total inventariado: 1109 (autos: 1102; auxiliares: 7)
- Convertidos a Markdown: 1099
- Pendientes de conversión: 0 (no convertibles por fuente eliminada en Drive: 3)
- Expedientes con carpeta: 855
- Grupos de duplicados (MD5): 49

## Continuación desde otra sesión

El pipeline completo está en `/home/z/my-project/scripts/` (`build_corpus.py`, `convert_files.py`, `start_lote.py`, `refresh_lote.py`). El estado por documento vive en `adj_work/documentos.json` (campo `conversion_status`) y en `adj_work/state.json`. Para continuar: `python3 scripts/start_lote.py <n> 80` (arma lote con los siguientes pendientes) → descarga desde Drive → `adj_work/originals/` → `cp adj_work/loteN_plan.json adj_work/batch_ids.json && python3 scripts/convert_files.py` → `python3 scripts/refresh_lote.py N AUTO-XXXXXX AUTO-YYYYYY 80`.

## Lote 1 — 2026-12-11

- 59 autos resolutivos convertidos en este lote: AUTO-000001 … AUTO-000039 (39) y grupo extra AUTO-000421 … AUTO-000449 (20).
- Primer lote (sesión anterior). El grupo 421-449 corresponde a archivos 'extra/temáticos' renumerados al reconstruir el inventario.

## Lote 2 — 2026-12-11

- 80 autos resolutivos convertidos en este lote: AUTO-000040 … AUTO-000119.
- Lista exacta en adj_work (lote2_dl*.sh, state.json). Descarga verificada 80/80 DOCX válidos.

## Lote 3 — 2026-12-11

- 80 autos resolutivos convertidos en este lote: AUTO-000120 … AUTO-000199.
- Lista exacta en adj_work/lote3_plan.json. Descarga verificada 80/80 DOCX válidos.

## Lote 4 — 2026-12-11

- 80 autos resolutivos convertidos en este lote: AUTO-000200 … AUTO-000279.
- Lista exacta en adj_work/lote4_plan.json.

## Lote 5 — 2026-12-11

- 80 autos resolutivos convertidos en este lote: AUTO-000280 … AUTO-000359.
- Lista exacta en adj_work/lote5_plan.json.

## Lote 6 — 2026-12-11

- 40 autos resolutivos convertidos en este lote: AUTO-000360 … AUTO-000399.
- Lista exacta en adj_work/lote6_plan.json.

## Lote 7 — 2026-12-12

- 80 autos resolutivos convertidos en este lote: AUTO-000400 … AUTO-000499.
- Lista exacta en adj_work/lote7_plan.json.

## Lote 8 — 2026-12-12

- 80 autos resolutivos convertidos en este lote: AUTO-000500 … AUTO-000579.
- Lista exacta en adj_work/lote8_plan.json.

## Lote 9 — 2026-12-12

- 79 autos resolutivos convertidos en este lote: AUTO-000580 … AUTO-000659.
- Lista exacta en adj_work/lote9_plan.json.

## Lote 10 — 2026-12-12

- 78 autos resolutivos convertidos en este lote: AUTO-000657 … AUTO-000738.
- Lista exacta en adj_work/lote10_plan.json.

## Lote 11 — 2026-12-12

- 77 autos resolutivos convertidos en este lote: AUTO-000657 … AUTO-000816.
- Lista exacta en adj_work/lote11_plan.json.

## Lote 12 — 2026-12-12

- 67 autos resolutivos convertidos en este lote: AUTO-000657 … AUTO-000883.
- Lista exacta en adj_work/lote12_plan.json.

## Lote 13 — 2026-12-12

- 40 autos resolutivos convertidos en este lote: AUTO-000884 … AUTO-000923.
- Lista exacta en adj_work/lote13_plan.json.

## Lote 14 — 2026-12-12

- 40 autos resolutivos convertidos en este lote: AUTO-000924 … AUTO-000963.
- Lista exacta en adj_work/lote14_plan.json.

## Lote 15 — 2026-12-12

- 40 autos resolutivos convertidos en este lote: AUTO-000964 … AUTO-001003.
- Lista exacta en adj_work/lote15_plan.json.

## Lote 16 — 2026-12-12

- 80 autos resolutivos convertidos en este lote: AUTO-001004 … AUTO-001083.
- Lista exacta en adj_work/lote16_plan.json.

## Lote 17 — 2026-12-12

- 19 autos resolutivos convertidos en este lote: AUTO-001084 … AUTO-001102.
- Lista exacta en adj_work/lote17_plan.json.

## Fase 2 — continuación (2026-12-13)

- Re-extracción completa (lotes 01-05: AUTO-000001…AUTO-001102) con vocabulario de materia ampliado
  (archivo, declaracion_paternidad, adopcion, adolescente_infractor, abandono_instancia,
  ejecucion_remate; patrón de autorización/enajenación ampliado): **materia confirmada 1092/1099**
  (antes 1017). Los 7 restantes son documentos que no son autos resolutivos de la unidad
  (aval institucional, oficios administrativos, doctrinas de consulta, sentencias de referencia):
  AUTO-000239, 000324, 000375, 000376, 000384, 000397, 000514.
- **Capa F2.1 de fechas de Drive** (`METADATOS/drive_fechas.json`, `scripts/adj_f2_drive_fechas.py`):
  createdTime = 2026-12-11 en toda la muestra directa (4 carpetas, 109 archivos) — preparación del
  árbol en Drive, sin valor de datación; modifiedTime (snapshot Fase 1) con eventos de copia:
  2025-03-07 (542 autos) y 2026-02-09 (31). Análisis y validación en `ANALISIS/reporte_fechas_drive.md`.
- **Datación final por fuente** (columnas `anio_redaccion_final`/`fuente_anio_final`): texto literal 379;
  regla del usuario por año de apertura 282 (validada 86-94%); carpeta «entregados AAAA» 247 (61%);
  sin datación 191. Total con año: 908/1099.
- Inventario ampliado a 30 columnas; tarjetas, índices y cronologías por expediente regenerados.
- Pendiente acordado con el usuario: importar el listado local de Windows (fecha de creación real de
  cada archivo) como capa de datación definitiva, cuando el usuario lo comparta.
