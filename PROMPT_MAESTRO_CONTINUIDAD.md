# PROMPT MAESTRO DE CONTINUIDAD — PROYECTO ADJ

> **Qué es este archivo.** Contexto completo del proyecto ADJ, redactado por el agente que ejecutó la
> digitalización, el análisis documental, la caracterización (Fase 1, Fase 2 + F2.1, Fase 3 y
> ampliación F3-A) y el sistema de razonamiento (Fase 4). Sirve para que **cualquier agente nuevo
> continúe el proyecto sin pérdida de contexto**: al terminar de leerlo, el estado del trabajo debe
> quedar claro como si lo hubiera realizado uno mismo.
>
> **Cómo usarlo.** (1) Lee este archivo completo. (2) Verifica el estado del repo
> (`git log --oneline` y el árbol de archivos). (3) Recorre el orden de lectura del §11.
> (4) Luego espera la instrucción del usuario sobre la siguiente fase — el flujo previsto es:
> «checa este repo, continuaremos el proyecto con lo que te diré a continuación».
> (5) Respeta las reglas del §3 sin excepción.
>
> Última actualización: 2026-12-17 (zona Ecuador, UTC-5; §8.6 registra la autorización de commits
> operativos concedida por la usuaria). Revisión mayor previa: 2026-12-13, tras completar la Fase 4.
> Idioma de trabajo: **español**.

---

## 1. Qué es ADJ

**ADJ (Asistente Documental Judicial)** — proyecto cuyo fin último es un asistente de redacción de
autos resolutivos para la **Unidad Judicial de la Familia de Ibarra (Imbabura, Ecuador)**, código de
jurisdicción **10203**. Lo construido hasta hoy NO es un software: es la **estructura de conocimiento**
y el **procedimiento de razonamiento** que lo fundamentan, extraídos del trabajo real del despacho.

- **Fuente del corpus:** carpeta **«Resoluciones»** de Google Drive — aproximadamente dos años de
  producción real de la unidad judicial.
- **Autoría:** una sola jueza para todo el corpus (en las sesiones de trabajo el usuario la designó
  como «Beatriz B.»; los autos se redactan en primera persona y el nombre casi nunca consta, por eso
  el campo `juez_texto` de la Fase 2 es null salvo mención literal). Confirmado también: estilo
  unificado de un único redactor en los 1099 autos.
- **Usuario del proyecto:** GitHub **NeoDirac**. Zona horaria Ecuador (America/Guayaquil).
- **Entregables históricos:** ZIP + GitHub (doble canal). El repo es la fuente canónica; los ZIP que
  el usuario conserva de fases pasadas son redundantes (su contenido ya está en commits).
- **Capa operativa (Fase 4):** en la raíz del repo existen los recursos para operar ADJ manualmente
  desde una sesión de agente de IA con acceso a GitHub (`PROMPT_MAESTRO_ADJ_ZAI.md` + 3 protocolos).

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
7. **Práctica del despacho ≠ norma vigente** (Fase 4 lo operacionaliza en
   `FASE4-RAZONAMIENTO/08_SEPARACION_PRACTICA_NORMATIVA.md`): el corpus no es fuente de derecho.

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
por variante con maestro y respaldo (`14`); **criterios de comparación** con niveles de equivalencia A
(directo) / B (adaptación de bloques) / C (composición de precedentes parciales) / D (sin
precedente), sin puntuación arbitraria (`15`); **casos sin equivalencia exacta** documentados con
abordaje por bloques (`16`); **guía de caracterización de expedientes** — ficha de entrada por
materia para el futuro agente (`17`). **Evidencia trazable:** seis CSV por familia operativa en
`FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/` (1099 filas en total) + `combinaciones_resumen.csv`
+ `.formato_combinaciones.txt` (formato).

Familias de los CSV de evidencia: fijación de alimentos (279) · extinción de alimentos (128) ·
apremio/incumplimiento (207) · divorcio (152) · incidentes de rebaja/aumento (110) · otras familias
(223: visitas, tutor/curador, patria potestad, tenencia, unión de hecho, archivo, etc.) = **1099**.

### Fase 4 — Sistema de razonamiento del agente ADJ (COMPLETA, 2026-12-13)
Construyó el **procedimiento de razonamiento** para transformar los datos de un expediente nuevo en
un borrador de auto resolutivo, sistematizando el procedimiento de trabajo de la usuaria
(caracterizar → consultar el corpus → precedentes → adaptar o componer → redactar → verificar).
Producto: `FASE4-RAZONAMIENTO/` — 11 documentos + plantilla de registro:

- `01_ARQUITECTURA_RAZONAMIENTO.md`: flujo E0–E9 con artefactos AT-1…AT-10, compuertas de
  avance/detención y «puerta única de datos» (todo elemento del borrador proviene de dato confirmado /
  texto de precedente / cálculo reproducible / razonamiento nuevo declarado).
- Protocolos `02`–`09`: caracterización (estados de campo), búsqueda de precedentes (algoritmo
  B1–B9 contra el repo), comparación (regla determinista A/B/C/D con marcadores ESCASO/ÚNICO/
  ANTIGUO/NO OBSERVADA), adaptación y composición (operaciones por bloque, intra-familia),
  redacción (sobre el maestro abierto, recálculo, prohibiciones), verificación (2 pasadas, 12 ítems,
  bloqueante vs. advertencia), separación práctica/normativa (fundamentos a verificar) y
  actualización controlada (estados del caso, registro, propuestas).
- `10_PRUEBAS_RAZONAMIENTO.md`: 25 pruebas con autos reales (18 verificadas en su cadena de
  recuperación contra el repo; 7 diseñadas) — batería especial de divorcio 110.9 y pruebas de
  fijación, extinción, incidentes, apremio y otras familias.
- `REGISTRO_CASOS.md`: plantilla del registro para el aprendizaje controlado.
- Raíz del repo (recursos operativos para agente de IA, ver §5): `PROMPT_MAESTRO_ADJ_ZAI.md` y sus
  tres protocolos, que convierten la Fase 4 en instrucciones de sesión (ZIP de fotos → extracción →
  confirmación → razonamiento → DOCX).

**No se construyó el agente funcional, ni código, ni automatizaciones, ni interfaz** —
deliberadamente: esa es la Fase 5.

### Primer lote operativo (2026-12-16, registrado en `FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md`)
Primera operación real de ADJ en Z.ai: 16 autos borradores desde 84 fotografías, presentados por la
jueza. La auditoría post-entrega (feedback de la jueza + comparación contra maestros y
transcripciones) produjo el checklist anti-deriva, el inventario de grafías literales por maestro y
las reglas de formato Satje incorporadas a `PROTOCOLO_DE_ENTREGA.md` v1.1 y `10_GUIA_REDACCION.md`
v1.2 (§J).

## 5. Mapa del repositorio

```text
ADJ/
├── README.md                          ← descripción maestra del corpus y estado por fase
├── PROMPT_MAESTRO_CONTINUIDAD.md      ← este archivo
├── 10_GUIA_REDACCION.md               ← puntero a la versión canónica (FASE3-EVOLUCION/10)
├── PROMPT_MAESTRO_ADJ_ZAI.md          ← F4: prompt maestro del agente operativo (sesiones de IA)
├── PROTOCOLO_DE_TRABAJO_POR_EXPEDIENTE.md       ← F4: flujo ZIP de fotos → autos borradores
├── PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md  ← F4: compuertas de confirmación y correcciones
├── PROTOCOLO_DE_ENTREGA.md            ← F4: estándares DOCX/ZIP + informe de entrega
├── INVENTARIO/                         ← inventario_general.csv (+ .md), materias_identificadas.md,
│                                         duplicados_y_versiones.md, documentos_pendientes.md
├── AUTOS_RESOLUTIVOS/                  ← AUTO-000001.md … AUTO-001099.md (texto íntegro + frontmatter)
├── ANALISIS/                           ← FASE 2: tarjeta por auto + índices maestros + resumen_estadistico.md
│                                         + reporte_fechas_drive.md + fase2_extracciones.json
├── FASE3-EVOLUCION/                    ← FASE 3: 00_RESUMEN_EJECUTIVO … 10_GUIA_REDACCION + README + EVIDENCIA/
│   └── CARACTERIZACION/                ← F3-A: 11_CATALOGO_VARIABLES … 17_GUIA_CARACTERIZACION + README + EVIDENCIA/
├── FASE4-RAZONAMIENTO/                 ← FASE 4: README + 01_ARQUITECTURA + protocolos 02–09
│                                         + 10_PRUEBAS_RAZONAMIENTO + REGISTRO_CASOS.md
│                                         + 11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md (lote 2026-12-16)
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
  corpus completo + Fases 1–2 (371 727 líneas añadidas en total: los 1099 autos, las 1099 tarjetas
  de análisis, 855 expedientes, metadatos, inventario y documentación).
- **15 commits del agente** (2026-12-12, 20:30–21:21 UTC) — FASE3-EVOLUCION completa: entregables
  00–10, CARACTERIZACION 11–17, evidencias CSV (ambas carpetas EVIDENCIA/), guía de redacción v1.1
  (copia raíz convertida en puntero), README raíz y de FASE3 actualizados, resumen ejecutivo con
  sección F3-A. Último: `8cf65a4`.
- **Commit de continuidad** — `PROMPT_MAESTRO_CONTINUIDAD.md` (v1, excepción acordada al cerrar F3-A).
- **Commits de la Fase 4 (2026-12-13)** — el agente subió directamente (excepción expresamente
  autorizada por el usuario para los recursos operativos): `PROMPT_MAESTRO_ADJ_ZAI.md`,
  `PROTOCOLO_DE_TRABAJO_POR_EXPEDIENTE.md`, `PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md`,
  `PROTOCOLO_DE_ENTREGA.md`, README raíz actualizado (sección Fase 4) y este archivo de continuidad.
- **`FASE4-RAZONAMIENTO/` se entregó por ZIP al usuario** (modo de trabajo del §8) y la incorpora
  él mismo: si al leer esto la carpeta no constara en el árbol, pedir al usuario su incorporación
  antes de operar la Fase 5 (los recursos raíz la referencian).
- **Commits del primer lote operativo (2026-12-17)** — bajo la autorización del §8.6:
  `FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md` (nuevo),
  `PROTOCOLO_DE_ENTREGA.md` v1.1, `FASE3-EVOLUCION/10_GUIA_REDACCION.md` v1.2 (§J) y este archivo
  (§4 lote operativo + §8.6).

## 8. MODO DE TRABAJO CON EL USUARIO DESDE AHORA (REGLA CRÍTICA)

A partir del cierre de F3-A, y por decisión del usuario:

1. **El agente NO hace commits directos** al repo (ni pushes): resultan lentos y consumen cuota de
   forma improductiva.
2. **Los cambios se entregan al usuario** para que él los aplique localmente. El usuario tiene
   **GitHub Desktop** y **la carpeta del repo abierta en un terminal**; acepta tres formatos:
   - **contenido de archivo + ruta destino** (creación/edición puntual),
   - **archivo `.patch`** aplicable con `git apply`,
   - **`.zip`** con la estructura de carpetas lista para descomprimir sobre la raíz del repo.
3. El usuario confirma la aplicación y hace el commit desde GitHub Desktop.
4. Idioma de comunicación: español. Zona horaria de referencia: America/Guayaquil (UTC-5).
5. **Excepciones ya consumidas** (commit directo autorizado puntualmente): el
   `PROMPT_MAESTRO_CONTINUIDAD.md` original (cierre de F3-A) y los recursos operativos de la Fase 4
   de la raíz (los 4 archivos Z.ai + README + continuidad actualizados, §7). Toda otra excepción
   requiere autorización expresa nueva del usuario.
6. **Excepción vigente (2026-12-17):** la usuaria autorizó expresamente al agente ADJ en Z.ai a
   hacer commits directos para actualizar los recursos operativos y documentar el aprendizaje del
   trabajo («eres libre de actualizar el repo para que el trabajo mejore», mensaje del 2026-12-17).
   Alcance autorizado: protocolos de la raíz, guía de redacción, lecciones y recursos operativos de
   `FASE4-RAZONAMIENTO/` y actualización de este archivo de continuidad. **Sigue prohibido** modificar
   el corpus histórico (AUTOS_RESOLUTIVOS, ANALISIS, EXPEDIENTES, METADATOS, INVENTARIO, REVISION,
   DOCUMENTACION, matrices y evidencias de F3/F3-A) sin autorización específica de la usuaria.

## 9. Lo que existe y lo que NO existe (no confundir)

**Existe (completo):** corpus digitalizado (F1), análisis documental y datación (F2/F2.1),
evolución histórica y caracterización con matrices y precedentes (F3/F3-A), **sistema de
razonamiento documental de Fase 4** (`FASE4-RAZONAMIENTO/`) y **recursos operativos para sesiones
de agente de IA** (raíz: `PROMPT_MAESTRO_ADJ_ZAI.md` + 3 protocolos). Además: **experiencia del
primer lote operativo** registrada en `FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md`.

**NO existe todavía:** el agente funcional ADJ (software), código, automatizaciones, interfaz, o
colección ejecutable de prompts. Nada de eso fue construido y así se acordó: la Fase 5 es la
implementación del agente que **ejecutará** el procedimiento de Fase 4 (validándolo primero con
`FASE4-RAZONAMIENTO/10_PRUEBAS_RAZONAMIENTO.md`).

No hay análisis adicional pendiente de las fases 1–4: están completas. No repitas análisis ya hechos
(ver §4): continúa desde el estado actual, no re-proceses.

## 10. La «pila operacional» de conocimiento (estado tras Fase 4)

Para redactar un auto nuevo, el flujo previsto (documentado y ahora operacionalizado) es:

1. **Entrada del caso:** extracción desde las fotografías del expediente
   (`PROTOCOLO_DE_TRABAJO_POR_EXPEDIENTE.md`) → ficha de caracterización de
   `17_GUIA_CARACTERIZACION_EXPEDIENTES.md` con estados de campo (`FASE4-RAZONAMIENTO/02`).
2. **Selección de precedentes:** algoritmo B1–B9 de `FASE4-RAZONAMIENTO/03` (CSV de variables →
   combinaciones → matriz `14`) con la apertura del maestro en `AUTOS_RESOLUTIVOS/`.
3. **Comparación:** regla determinista de niveles A/B/C/D y marcadores (`FASE4-RAZONAMIENTO/04`,
   sobre `15_CRITERIOS_COMPARACION.md`).
4. **Adaptación:** plan por bloques con el mapa de efectos `13` y composición intra-familia
   (`FASE4-RAZONAMIENTO/05`); casos raros con `16_CASOS_SIN_EQUIVALENCIA.md`.
5. **Redacción:** sobre el maestro abierto, con `10_GUIA_REDACCION.md` (v1.2) + `09_PRACTICAS_ACTUALES.md`
   y lo que NO reproducir: `08_PATRONES_OBSOLETOS.md` (`FASE4-RAZONAMIENTO/06`); formato final DOCX y
   fidelidad literal del maestro: `10_GUIA_REDACCION.md` §J + `FASE4-RAZONAMIENTO/11` (lecciones).
6. **Verificación y entrega:** 12 ítems + bloqueante/advertencia (`FASE4-RAZONAMIENTO/07`) + checklist
   anti-deriva (`FASE4-RAZONAMIENTO/11` §7), fundamentos a verificar (`08`) y DOCX/ZIP + informe
   (`PROTOCOLO_DE_ENTREGA.md` v1.1).
7. **Aprendizaje controlado:** registro y propuestas (`FASE4-RAZONAMIENTO/09` + `REGISTRO_CASOS.md`).

## 11. Orden de lectura recomendado para el agente sucesor

1. `README.md` (raíz) — panorama y estado por fase.
2. Este archivo (completo).
3. `FASE3-EVOLUCION/00_RESUMEN_EJECUTIVO.md` — hallazgos y conclusión operacional.
4. `FASE3-EVOLUCION/10_GUIA_REDACCION.md` — guía de redacción v1.2 (incluye §J, formato Satje).
5. `FASE3-EVOLUCION/CARACTERIZACION/README.md` → `11` → `12` → `13` → `14` → `15` → `16` → `17`.
6. `FASE4-RAZONAMIENTO/README.md` → `01_ARQUITECTURA_RAZONAMIENTO.md` → protocolos `02`–`09`
   (si la tarea es operar el asistente, añadir los recursos raíz:
   `PROMPT_MAESTRO_ADJ_ZAI.md` y sus tres protocolos).
7. `FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md` — lecciones del primer lote real.
8. `DOCUMENTACION/estructura_del_corpus.md` y `convenciones_de_nombres.md`.
9. Consulta puntual de datos: `INVENTARIO/inventario_general.csv`, índices de `ANALISIS/`, CSV de
   ambas carpetas `EVIDENCIA/`.

## 12. Checklist del agente sucesor

- [ ] Leí este archivo completo y las reglas del §3.
- [ ] Verifiqué el estado del repo (`git log --oneline`; el árbol coincide con §5/§7; `FASE4-RAZONAMIENTO/`
      está incorporada — si no, pedirla al usuario, ver §7).
- [ ] Recorrí el orden de lectura del §11 (al menos 1–7).
- [ ] Entiendo que las fases 1–4 están COMPLETAS y que la siguiente fase la define el usuario en su
      siguiente mensaje. Punto de partida previsto de la Fase 5: implementar el agente funcional que
      ejecute `FASE4-RAZONAMIENTO/` (validación previa con `10_PRUEBAS_RAZONAMIENTO.md`); entre
      tanto, ADJ ya puede operarse manualmente con los recursos raíz de sesión (§5/§10).
- [ ] Entiendo el modo de trabajo del §8: sin commits directos, salvo la excepción vigente del §8.6
      (recursos operativos, con el corpus histórico intocable); fuera de ese alcance, entrego
      archivos/patch/zip y el usuario aplica.
- [ ] Respondo en español y uso la zona horaria de Ecuador para fechas relativas.

*Documento redactado por el agente original al cerrar su participación y actualizado al completar la
Fase 4 y al registrar el primer lote operativo (2026-12-17). Cualquier cifra citada aquí está
verificada contra los archivos del repositorio en la fecha indicada.*
