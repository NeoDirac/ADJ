# FASE 3 — Análisis histórico y comparativo de los modelos de redacción (2023–2026)

Carpeta generada el 2026-12-13 como resultado de la Fase 3 del proyecto **ADJ (Asistente Documental Judicial)**,
judicatura de Ibarra (Unidad Judicial de Familia, Mujer, Niñez y Adolescencia; jueza Beatriz B.).

## Qué contiene

| Archivo | Contenido |
|---|---|
| `00_RESUMEN_EJECUTIVO.md` | Síntesis de los hallazgos para lectura rápida. |
| `01_METODOLOGIA.md` | Cómo se dató cada auto (fechas locales de `fechas.csv`, evento de recuperación del 2025-03-07, jerarquía de datación F3) y criterios de clasificación (obsoleto / persistente / actual; recurrente vs. aislada). |
| `02_ESTRUCTURA_GLOBAL.md` | Evolución de la macroestructura de los autos: apertura VISTOS, numeración y puntuación de considerandos, cierre, RESUMEN y Nota final. |
| `03_TERMINOLOGIA.md` | Evolución de expresiones («menores de edad», «niños, niñas y adolescentes», «NNA», «Sentencias» en la Nota, etc.). |
| `04_FUNDAMENTACION.md` | Evolución de la fundamentación jurídica citada (normas, sentencias, doctrina) y de las formas de citarla. |
| `05_FAMILIA_ALIMENTOS.md` | Modelos de fijación, aumento, rebaja, extinción, apremio/fórmula de pago (art. 137 COGEP) y alimentos a mujer embarazada. |
| `06_FAMILIA_DIVORCIOS.md` | Modelos de divorcio por causal (110.3 / 110.9, con y sin hijos dependientes, allanamiento, no comparecencia) y mutuo consentimiento. |
| `07_FAMILIAS_OTRAS.md` | Visitas, tutor/curador (2.ª nupcia), patria potestad, tenencia, unión de hecho, archivo de investigación previa, autorización de venta de bienes, inventario/partición, acogimiento y desistimiento. |
| `08_PATRONES_OBSOLETOS.md` | Listado consolidado de patrones que NO deben reproducirse, con su reemplazo actual y evidencia documental. |
| `09_PRACTICAS_ACTUALES.md` | Prácticas consolidadas desde mediados de 2025 y 2026 (qué SÍ hacer). |
| `10_GUIA_REDACCION.md` | **Guía práctica para el agente redactor** de nuevos autos resolutivos: árbol de decisión, esqueletos por tipo de auto, terminología permitida/prohibida y lista de verificación. |
| `CARACTERIZACION/` | **Ampliación F3-A (2026-12-13): caracterización de casos.** Catálogo de variables por materia (`11`), matriz de variantes (`12`), mapa de efectos (`13`), matriz de precedentes (`14`), criterios de comparación y composición (`15`), casos sin equivalencia exacta (`16`) y guía de caracterización de expedientes (`17`), con `EVIDENCIA/` (variables por auto y combinaciones). |
| `EVIDENCIA/` | `fechado_fase3.csv` (datación trazable de cada auto), `resumen_datacion_f3.csv` y las tablas de frecuencias por periodo (CSV). |

## Cómo se usa en GitHub

Colocar esta carpeta (`FASE3-EVOLUCION/`) dentro de la raíz del repositorio `ADJ-CORPUS`, junto a
`AUTOS_RESOLUTIVOS/`, `INVENTARIO/`, `ANALISIS/` y `METADATOS/`. Todas las referencias cruzadas usan
identificadores `AUTO-XXXXXX` que corresponden a los archivos `AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md`.

## Advertencia metodológica permanente

Los hallazgos describen **prácticas de redacción observadas en el corpus del despacho**.
Que una práctica aparezca repetidamente en los autos **no significa que constituya una regla legal**:
cada conclusión está marcada como `[REDACCIÓN]` (hábito de plantilla), `[NORMATIVA]` (cambio legal objetivo,
p. ej. vigencia del COGEP) o `[MIXTO]`. La vigencia real de cada norma debe verificarse contra la ley
vigente antes de citarla en un auto nuevo.
