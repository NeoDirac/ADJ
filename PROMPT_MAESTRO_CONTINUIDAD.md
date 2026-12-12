# PROMPT MAESTRO DE CONTINUIDAD — PROYECTO ADJ

> **Qué es este archivo.** Contexto completo del proyecto ADJ, redactado por el agente que ejecutó la
> digitalización, el análisis documental y la caracterización (Fase 1, Fase 2 + F2.1, Fase 3 y
> ampliación F3-A). Sirve para que **cualquier agente nuevo continúe el proyecto sin pérdida de
> contexto**: al terminar de leerlo, el estado del trabajo debe quedar claro como si lo hubiera
> realizado uno mismo.
>
> **Cómo usarlo.** (1) Lee este archivo completo. (2) Verifica el estado del repo
> (`git log --oneline` y el árbol de archivos). (3) Recorre el orden de lectura del §11.
> (4) Luego espera la instrucción del usuario sobre la siguiente fase — el flujo previsto es:
> «checa este repo, continuaremos el proyecto con lo que te diré a continuación».
> (5) Respeta las reglas del §3 sin excepción.
>
> Última actualización: 2026-12-13 (zona Ecuador, UTC-5). Idioma de trabajo: **español**.

---

## 1. Qué es ADJ

**ADJ (Asistente Documental Judicial)** — proyecto cuyo fin último es un asistente de redacción de
autos resolutivos para la **Unidad Judicial de la Familia de Ibarra (Imbabura, Ecuador)**, código de
jurisdicción **10203**. Lo construido hasta hoy NO es el asistente: es la **estructura de
conocimiento** que lo fundamentará, extraída del trabajo real del despacho.

- **Fuente del corpus:** carpeta **«Resoluciones»** de Google Drive — aproximadamente dos años de
  producción real de la unidad judicial.
- **Autoría:** una sola jueza para todo el corpus (en las sesiones de trabajo el usuario la designó
  como «Beatriz B.»; los autos se redactan en primera persona y el nombre casi nunca consta, por eso
  el campo `juez_texto` de la Fase 2 es null salvo mención literal). Confirmado también: estilo
  unificado de un único redactor en los 1099 autos.
- **Usuario del proyecto:** GitHub **NeoDirac**. Zona horaria Ecuador (America/Guayaquil).
- **Entregables históricos:** ZIP + GitHub (doble canal). Desde el estado actual, el repo es la
  fuente canónica; el ZIP que el usuario conserva es redundante (su contenido ya está en commits).

## 2. El corpus en números

| Elemento | Valor |
|---|---|
| Documentos inventariados en Drive | 1109 (1102 autos + 7 auxiliares/temporales) |
| Autos convertidos a Markdown | **1099** (`AUTOS_RESOLUTIVOS/AUTO-000001.md` … `AUTO-001099.md`) |
| No convertibles (fuente eliminada en Drive) | 3 (`failed_source_deleted`, ver `REVISION/incidencias.md`) |
| Pendientes de conversión | 0 — Fase 1 al 100 % de los autos disponibles |
| Lotes de conversión | 17 lotes acumulativos y reanudables |
| Expedientes con carpeta propia | 855 (agrupación exclusivamente por número de proceso) |
| Grupos de duplicados exactos (MD5) | 49 — se conservan todas las copias, referenciadas entre sí |
| Conversión | Fiel e íntegra: títulos, numeraciones, VISTOS/PRIMERO/SEGUNDO…, POR LO TANTO; sin resúmenes ni correcciones |
| Trazabilidad | Cada `AUTO-XXXXXX.md` lleva frontmatter YAML: nombre original, ruta y enlace de Drive, fechas, id, formato, estado + metadatos extraídos (número de proceso, materia, partes, unidad judicial, jueza, fecha de emisión, audiencia) |

Convención de identificación: `document_id` secuencial e independiente del proceso
(`AUTO-000001`…), estable, nunca se reutiliza. Un auto por archivo; autos de un mismo expediente
nunca se fusionan. Estados: `verified` · `converted_unverified` · `partial` · `failed` · `pending`.

## 3. Reglas metodológicas innegociables

*(Provienen de las sesiones de trabajo con el usuario; el repositorio entero las respeta y
cualquier continuación debe respetarlas.)*

1. **Hecho observado ≠ inferencia analítica.** Toda afirmación se origina en texto del corpus o se
   marca como inferencia. Los valores ausentes quedan `null`; **nunca se rellenan ni se infieren**.
2. **Las fechas de archivo NO son fechas de redacción.** El `modifiedTime` de Drive y la creación de
   Windows reflejan eventos de copia/restauración de respaldo (542 archivos comparten 2025-03-07 =
   restauración de un respaldo; 31 archivos, lote de copia del 2026-02-09; `createdTime` de Drive es
   2026-12-11 para todos = preparación del árbol «Resoluciones»). La datación usa exclusivamente la
   jerarquía del §6.
3. **La matriz de variantes contiene SOLO combinaciones observadas** en el corpus real. Las
   combinaciones hipotéticas se listan aparte, sin mezclarlas con las observadas.
   **Nunca inventar combinaciones.**
4. **Los originales de Drive nunca se modifican ni se eliminan**; el corpus es copia derivada.
5. **Las comparaciones estadísticas se hacen «entre equivalentes»** (misma familia, mismo periodo):
   la mezcla de familias sesga los porcentajes globales (ejemplo documentado: 2024 estuvo dominada
   por autos de fórmula 137 minimalistas, lo que «baja» porcentajes globales sin que cambiara el
   hábito de redacción).
6. **Fidelidad de conversión total:** el texto original se transcribe íntegro; nunca se corrige ni
   se resume (incluso los typos de plantilla se conservan documentados, p. ej. «REUSMEN» en la
   plantilla de visitas).

## 4. Historial de fases (todo ejecutado y subido)

### Fase 1 — Digitalización y conversión (COMPLETA)
Inventario, descarga desde Drive, conversión a Markdown, agrupación por expediente, metadatos,
control de duplicados e incidencias. 17 lotes. Producto: `INVENTARIO/`, `AUTOS_RESOLUTIVOS/`,
`EXPEDIENTES/`, `METADATOS/`, `REVISION/`, `DOCUMENTACION/`.

### Fase 2 — Análisis documental (COMPLETA)
Tarjeta de análisis por auto (`ANALISIS/AUTO-XXXXXX_analisis.md`: materia confirmada desde el texto,
tipo de resolución, partes, unidad judicial, cantón, fecha de redacción, fundamentos citados,
extracto resolutivo, transcripción del resumen de fácil comprensión) + índices maestros (materias,
tipos, cronológico, expedientes, fundamentos) + `resumen_estadistico.md` +
`metodologia_de_analisis_fase2.md`.
Cobertura: materia confirmada 1092/1099 · tipo de resolución 1001/1099 · unidad judicial 1082/1099 ·
partes 565/1099 · fecha literal 379/1099 · año por carpeta «entregados» 415 · sin fecha 305.

### Capa F2.1 — Fechas de Drive y datación final (COMPLETA, 2026-12-13)
Verificación de qué guardan Drive y Windows (conclusión: eventos de copia, no redacción) y
asignación de `anio_redaccion_final` con jerarquía (ver §6): **908/1099 autos con año de
redacción**. Producto: `ANALISIS/reporte_fechas_drive.md`, `METADATOS/drive_fechas.json`, columna de
datación en inventario/tarjetas/índices.

### Fase 3 — Evolución histórica de los modelos de redacción 2023–2026 (COMPLETA)
Dató **928 autos (84 %)** con su jerarquía F3 y documentó la evolución: estructura global,
terminología, fundamentación, familias (alimentos, divorcios, visitas y otras), patrones obsoletos,
prácticas actuales y **guía de redacción**. Producto: `FASE3-EVOLUCION/00…10` + `EVIDENCIA/`.
Diez hallazgos principales en `FASE3-EVOLUCION/00_RESUMEN_EJECUTIVO.md` (cambio de fórmula de la
Nota final desde 2025; designación de niños por nombre/edad y «NNA» en vez de «menores de edad»;
migración «PRIMERO.-» → «PRIMERO:/PRIMERA:»; bifurcación del cierre «NOTIFÍQUESE» con/sin tilde por
familia; «VISTOS:» vs «VISTOS.-»; Nota CNJ 06-2023 + Satje y RESUMEN obligatorios desde 2023;
«innumerados» de la Ley Reformatoria vigente en alimentos; corrección 048-13-SCS→SCN-CC; nuevas
referencias 2024–2026 (MIESS-2023-008, 044-17-SIS-CC, CNJ 04-2018, CONA/CNA); compactación
estructural de ~6,3 → ~4–5 considerandos; necesidad de comparar «entre equivalentes»).

### Ampliación F3-A — Caracterización de casos, variables y variantes (COMPLETA)
Sobre el texto real de los 1099 autos: **catálogo de 52 variables por materia** con marca textual y
autos fuente (`11`); **matriz de variantes con solo combinaciones observadas** (~20 recurrentes
explican el 80 % del corpus; ocasionales y excepcionales separadas; hipotéticas aparte, `12`);
**mapa de efectos** de cada variable (superficial vs estructural, `13`); **matriz de precedentes**
por variante con maestro y respaldo (`14`); **criterios de comparación** con niveles de
equivalencia A (directo) / B (adaptación de bloques) / C (composición de precedentes parciales) /
D (sin precedente), sin puntuación arbitraria (`15`); **casos sin equivalencia exacta** documentados
con abordaje por bloques (`16`); **guía de caracterización de expedientes** — ficha de entrada por
materia para el futuro agente (`17`). **Evidencia trazable:** seis CSV por familia operativa en
`FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/` (1099 filas en total) + `combinaciones_resumen.csv`
+ `.formato_combinaciones.txt` (formato).

Familias de los CSV de evidencia: fijación de alimentos (279) · extinción de alimentos (128) ·
apremio/incumplimiento (207) · divorcio (152) · incidentes de rebaja/aumento (110) · otras familias
(223: visitas, tutor/curador, patria potestad, tenencia, unión de hecho, archivo, etc.) = **1099**.

**No se construyó el agente ADJ, ni código, ni prompts, ni interfaz** — deliberadamente. Esta fase
produce la estructura de conocimiento y los criterios de razonamiento que lo fundamentarán.

## 5. Mapa del repositorio

```text
ADJ/
├── README.md                          ← descripción maestra del corpus y estado por fase
├── PROMPT_MAESTRO_CONTINUIDAD.md      ← este archivo
├── 10_GUIA_REDACCION.md               ← puntero a la versión canónica (FASE3-EVOLUCION/10) 
├── INVENTARIO/                         ← inventario_general.csv (+ .md), materias_identificadas.md,
│                                         duplicados_y_versiones.md, documentos_pendientes.md
├── AUTOS_RESOLUTIVOS/                  ← AUTO-000001.md … AUTO-001099.md (texto íntegro + frontmatter)
├── ANALISIS/                           ← FASE 2: tarjeta por auto + índices maestros + resumen_estadistico.md
│                                         + reporte_fechas_drive.md + fase2_extracciones.json
├── FASE3-EVOLUCION/                    ← FASE 3: 00_RESUMEN_EJECUTIVO … 10_GUIA_REDACCION + README + EVIDENCIA/
│   └── CARACTERIZACION/                ← F3-A: 11_CATALOGO_VARIABLES … 17_GUIA_CARACTERIZACION + README + EVIDENCIA/
├── EXPEDIENTES/<número de proceso>/    ← 855 carpetas: expediente.md + documentos_relacionados.md
├── METADATOS/                          ← documentos.json, documentos_completos.json, expedientes.json,
│                                         relaciones.json, drive_fechas.json
├── REVISION/                           ← errores_ocr.md, documentos_ilegibles.md, relaciones_inciertas.md,
│                                         incidencias.md, progreso.md
└── DOCUMENTACION/                      ← estructura_del_corpus.md, convenciones_de_nombres.md,
                                          metodologia_de_conversion.md, metodologia_de_analisis_fase2.md
```

**Nota importante sobre rutas externas:** el `README.md` raíz (§Reanudación) menciona
`adj_work/documentos.json` y `scripts/start_lote.py`, `convert_files.py`, etc. Esas rutas
pertenecían al **entorno de producción del agente original** (sandbox de trabajo), **no a carpetas
de este repositorio**. El estado equivalente en el repo vive en `INVENTARIO/inventario_general.csv`
(campo/columna `conversion_status` con `drive_id`) y la metodología para reproducirlos está
documentada en `DOCUMENTACION/metodologia_de_conversion.md`. Si algún agente futuro necesita
re-procesar, debe reconstruir esos scripts desde la documentación, no asumir que existen.

## 6. Datación del corpus (jerarquía y cifras)

El año del expediente (`10203-AAAA-NNNN`, código de jurisdicción 10203 = Unidad Judicial de la
Familia de Ibarra) **no** es el año de redacción del auto. La actualidad de cada auto se mide por
su `fecha_redaccion`/`anio_redaccion` (literal en el auto) y, en su defecto, por estimaciones
declaradas:

1. **F2.1 (datación final, columna `anio_redaccion_final`/`fuente_anio_final`):** texto literal
   379 · regla del usuario «expediente abierto 2024–2026 ⇒ redactado ese año» 282 (validada contra
   autos con fecha literal: acierta 86–94 %) · carpeta «entregados AAAA» 247 (coincidencia 61 %) ·
   sin datar 191 → **908/1099 autos con año de redacción**.
2. **F3 (jerarquía para el análisis de evolución):** fecha literal 329 · regla del usuario 296 ·
   creación local de Windows corroborada con carpeta de sesión 111 · carpeta «entregados AAAA» 167 ·
   creación local a solas 25 → **928 autos datados (84 %)**. Distribución: pre-2023: 29 · 2023: 65 ·
   2024: 375 · 2025-H1: 88 · 2025-H2: 93 · 2025 (semestre no precisado): 158 · 2026: 120 · sin
   datar: 171.

Nunca usar fechas de Drive/Windows como fecha de redacción (ver regla §3.2).

## 7. Estado de versiones del repositorio (a esta fecha)

- **Commit inicial** `74f3a4b` y **«Primera_organización»** `77c0a4b` — subidos por el usuario:
  corpus completo + Fases 1–2 (+3717 líneas añ… 371 727 líneas añadidas: los 1099 autos, las 1099
  tarjetas de análisis, 855 expedientes, metadatos, inventario, documentación).
- **15 commits del agente** (2026-12-12, 20:30–21:21 UTC) — FASE3-EVOLUCION completa: entregables
  00–10, CARACTERIZACION 11–17, evidencias CSV (ambas carpetas EVIDENCIA/), guía de redacción v1.1
  (copia raíz convertida en puntero), README raíz y de FASE3 actualizados, resumen ejecutivo con
  sección F3-A. Último: `8cf65a4`.
- **Este archivo** es el commit final directo del agente (excepción acordada con el usuario).
- Verificación realizada al redactar este documento: árbol del repo cotejado archivo por archivo
  (entregables 11–17, seis CSV de evidencia por familia, `combinaciones_resumen.csv`,
  `fechado_fase3.csv`, puntero raíz de la guía). **No falta nada por subir; el ZIP que conserva el
  usuario es redundante y no debe volverse a subir.**

## 8. MODO DE TRABAJO CON EL USUARIO DESDE AHORA (REGLA CRÍTICA)

A partir de este punto, y por decisión del usuario:

1. **El agente NO hace commits directos** al repo (ni pushes): resultan lentos y consumen cuota de
   forma improductiva.
2. **Los cambios se entregan al usuario** para que él los aplique localmente. El usuario tiene
   **GitHub Desktop** y **la carpeta del repo abierta en un terminal**; acepta tres formatos:
   - **contenido de archivo + ruta destino** (creación/edición puntual),
   - **archivo `.patch`** aplicable con `git apply`,
   - **`.zip`** con la estructura de carpetas lista para descomprimir sobre la raíz del repo.
3. El usuario confirma la aplicación y hace el commit desde GitHub Desktop.
4. Idioma de comunicación: español. Zona horaria de referencia: America/Guayaquil (UTC-5).
5. Única excepción ya consumida: este `PROMPT_MAESTRO_CONTINUIDAD.md` (commit directo permitido
   expresamente para cerrar la etapa).

## 9. Lo que NO existe todavía (no confundir con lo entregado)

- **No hay agente ADJ, ni código, ni colección de prompts, ni interfaz.** Nada fue construido y
  así se acordó: primero la estructura de conocimiento (hecha), después el agente cuando el usuario
  lo dirija.
- No hay análisis adicional pendiente de las fases 1–3/F3-A: están completas.
- No repitas análisis ya hechos (ver §4): continúa desde el estado actual, no re-proceses.

## 10. La «pila operacional» de conocimiento lista para el futuro agente

Para redactar un auto nuevo, el flujo previsto (documentado en los entregables) es:

1. **Entrada del caso:** ficha de caracterización por materia de `17_GUIA_CARACTERIZACION_EXPEDIENTES.md`
   (campos obligatorios y condicionales) → identificar variables con `11_CATALOGO_VARIABLES.md`.
2. **Selección de precedentes:** matriz de precedentes `14` (maestro + respaldo por variante, con
   precauciones de datación) y criterios `15` (factores determinantes vs secundarios; niveles de
   equivalencia A–D).
3. **Adaptación:** mapa de efectos `13` (qué cambia a nivel superficial vs estructural) + matriz de
   variantes `12` (combinación observada más cercana).
4. **Casos raros:** `16_CASOS_SIN_EQUIVALENCIA.md` (abordaje por precedentes parciales).
5. **Redacción propiamente:** `10_GUIA_REDACCION.md` (v1.1) + `09_PRACTICAS_ACTUALES.md`
   (plantilla consolidada por familia desde mediados de 2025–2026) + lista de lo que NO reproducir:
   `08_PATRONES_OBSOLETOS.md`.
6. Los seis CSV de `CARACTERIZACION/EVIDENCIA/` permiten localizar el auto fuente exacto por
   familia y variables (columnas de marca textual por auto).

## 11. Orden de lectura recomendado para el agente sucesor

1. `README.md` (raíz) — panorama y estado por fase.
2. Este archivo (completo).
3. `FASE3-EVOLUCION/00_RESUMEN_EJECUTIVO.md` — hallazgos y conclusión operacional.
4. `FASE3-EVOLUCION/10_GUIA_REDACCION.md` — guía de redacción v1.1.
5. `FASE3-EVOLUCION/CARACTERIZACION/README.md` → `11` → `12` → `13` → `14` → `15` → `16` → `17`.
6. `DOCUMENTACION/estructura_del_corpus.md` y `convenciones_de_nombres.md`.
7. Consulta puntual de datos: `INVENTARIO/inventario_general.csv`, índices de `ANALISIS/`, CSV de
   ambas carpetas `EVIDENCIA/`.

## 12. Checklist del agente sucesor

- [ ] Leí este archivo completo y las reglas del §3.
- [ ] Verifiqué el estado del repo (`git log --oneline`; el árbol coincide con §5/§7).
- [ ] Recorrí el orden de lectura del §11 (al menos 1–5).
- [ ] Entiendo que el repositorio está COMPLETO hasta F3-A y que la siguiente fase la define el
      usuario en su siguiente mensaje (p. ej.: construir el agente, la colección de prompts, la
      interfaz, o cualquier otro encargo).
- [ ] Entiendo el modo de trabajo del §8: sin commits directos; entrego archivos/patch/zip y el
      usuario aplica.
- [ ] Respondo en español y uso la zona horaria de Ecuador para fechas relativas.

*Documento redactado por el agente original al cerrar su participación. Cualquier cifra citada aquí
está verificada contra los archivos del repositorio en la fecha indicada.*
