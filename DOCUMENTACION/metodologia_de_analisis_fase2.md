# Metodología de análisis — Fase 2

Fecha: 2026-12-12. La Fase 2 enriquece el corpus construido en la Fase 1 con metadatos
extraídos **del texto completo de cada auto** (no ya del nombre de archivo). No modifica los
originales de Drive ni los Markdown de `AUTOS_RESOLUTIVOS/`; todo se materializa en la nueva
carpeta `ANALISIS/` y en columnas nuevas del inventario (`*_f2`, `fecha_redaccion`, etc.).

## Aclaración clave sobre la numeración de expedientes (aportada por el usuario)

El número de expediente (p. ej. `10203-2024-1545`) tiene tres segmentos:

1. **Código de jurisdicción** (`10203`): identifica la unidad judicial donde se sustancia
   (10203 = Unidad Judicial de la Familia, Mujer, Niñez y Adolescencia del cantón Ibarra,
   según la aclaración del usuario). Otros códigos presentes en el corpus (04306, 04951,
   13318, 17203, …) corresponden a otras unidades/jurisdicciones y se dejan como constan,
   sin atribución inventada.
2. **Año de apertura del expediente** (`2024`): año en que se **abrió** el expediente.
   **No** es el año en que se redactó el auto.
3. **Número identificador** del expediente en esa jurisdicción y año.

Por eso en la Fase 2 se registran **siempre por separado**:

- `anio_apertura_expediente` (segmento 2 del número de expediente);
- `fecha_redaccion` / `anio_redaccion` (fecha del propio auto, extraída de su texto) y, en su
  defecto, `anio_redaccion_estimado` (por carpeta de entrega de Drive).

La **actualidad de un auto** (para reutilización como modelo) se determina por su fecha de
**redacción**, nunca por el año de apertura de su expediente. Un expediente abierto en 2018
puede contener autos redactados en 2025.

## Qué se extrae y de dónde

| Campo | Fuente en el texto | Confianza |
|---|---|---|
| `unidad_judicial` | frase «Unidad Judicial…» en la apertura (VISTOS) | literal |
| `canton` | «cantón …» en la apertura | literal |
| `secretaria` | fórmula «Actúe … en calidad de Secretaría/Secretario» | literal (poco frecuente) |
| `materia_confirmada` | frase de controversia («la controversia … que ha propuesto X en contra de Y») y, en su defecto, términos inequívocos del cuerpo | frase textual |
| `tipo_resolucion` | verbo resolutivo que aparece **más temprano** en la parte resolutiva / «RESUMEN DE FÁCIL COMPRENSIÓN» | verbo textual |
| `partes` | fusión de dos fuentes: `parties` del frontmatter (Fase 1) y frase «propuesto por X en contra de Y» (Fase 2) | literal |
| `fecha_redaccion` | fecha literal en la **parte resolutiva** (p. ej. «rige desde el 6 de febrero de 2023») o en el resumen de fácil comprensión | literal |
| `anio_redaccion_estimado` | solo si no hay fecha literal: año de la carpeta de Drive «entregados AAAA» | estimación documentada |
| `fundamentos_citados` | menciones de normas y artículos en el cuerpo (COGEP, Constitución, Ley Reformatoria al Título V LII CNA, Código Civil, CADH, jurisprudencia) | mención textual |
| `parte_resolutiva_extracto` | transcripción desde «RESUELVO/RESUELVE» hasta «NOTIFÍQUESE» | cita |
| `resumen_facil` | transcripción del «RESUMEN DE FÁCIL COMPRENSIÓN» redactado por el propio juzgado | cita |

## Reglas de honestidad de la extracción

1. **Null antes que inventar:** si el patrón no aparece, el campo queda `null`/vacío. Nunca se
   infiere materia, fecha, parte o tipo de resolución.
2. **El juez casi nunca consta:** los autos se redactan en primera persona («en mi calidad de
   Jueza…»), de modo que `juez_texto` permanece null salvo mención literal. El campo `judge`
   de la Fase 1 se **descarta** en Fase 2 porque capturaba por error nombres de juristas citados
   en la doctrina (p. ej. «Dr. Juan Larrea Holguín» citado como autor doctrinal).
3. **Fechas de citación ≠ fecha de redacción:** el texto contiene muchas fechas (oficios,
   audiencias, certificados, doctrina). Solo se toma como fecha de redacción la que aparece en la
   propia parte resolutiva o resumen del auto. El ejemplo típico de error evitado: decenas de
   autos de extinción citan el oficio 00603-SP-CNJ-**2018**; eso no los hace autos de 2018.
4. **Estimación etiquetada:** la estimación por carpeta «entregados AAAA» se marca como tal
   (`anio_redaccion_estimado`, `fecha_redaccion_fuente` vacío) y nunca se mezcla con fechas
   literales.
5. **La materia de la Fase 1 (por nombre de archivo) se conserva** en su columna original;
   la confirmada en Fase 2 vive en `materia_confirmada_f2`. Donde difieren, manda la del texto
   (con evidencia textual registrada en `materia_evidencia`).

## Vocabularios controlados

- **Materias:** `alimentos, incremento_alimentos, rebaja_alimentos, extincion_alimentos,
  incumplimiento_alimentos, divorcio, tenencia, regimen_visitas, patria_potestad,
  union_de_hecho, impugnacion_paternidad, curador_tutor, interdiccion, inventario_particion,
  autorizacion_venta_bienes, acogimiento, desistimiento, conciliacion_acuerdo, recusacion,
  archivo` y `sin_confirmar` cuando el texto no permite determinarla.
- **Tipos de resolución:** `acepta_demanda, acepta_acuerdo, acepta_propuesta_pago,
  acepta_parcialmente, acepta_desistimiento, niega, archivo, declara_extincion, fija_pension,
  fija_rebaja, gira_boleta_apremio` y `sin_determinar` cuando no se localiza.

## Artefactos generados

- `ANALISIS/AUTO-XXXXXX_analisis.md` — tarjeta de análisis por auto (1099).
- `ANALISIS/indice_materias.md`, `indice_tipos_resolucion.md`, `indice_cronologico.md`,
  `indice_expedientes.md`, `indice_fundamentos.md`, `resumen_estadistico.md`.
- `ANALISIS/fase2_extracciones.json` — consolidado crudo por documento.
- `INVENTARIO/inventario_general.csv` — columnas nuevas de la Fase 2.
- `METADATOS/documentos_completos.json` — bloque `fase2` por documento.
- `EXPEDIENTES/*/expediente.md` — sección «Cronología (Fase 2)» por expediente (854).

## Scripts (reproducibilidad)

- `scripts/adj_fase2.py` — extracción por rangos de `AUTO` (lotes reanudables;
  salida `ANALISIS/extraccion_loteNN.json`).
- `scripts/adj_fase2_generar.py` — consolida lotes y genera todos los artefactos anteriores.

Ejecución: `python3 scripts/adj_fase2.py <ini> <fin> <n>` (por lote) y
`python3 scripts/adj_fase2_generar.py` (consolidación). Re-ejecutable de principio a fin.

## Adenda F2.1 (2026-12-13)

**Vocabulario de materias ampliado** (patrones textuales verificados en el propio cuerpo del auto):
`archivo` («AUTO DE ARCHIVO»), `declaracion_paternidad` («declaración judicial de paternidad»),
`adopcion` («declaratoria de ADOPCIÓN»), `adolescente_infractor` («audiencia de juzgamiento»),
`abandono_instancia` («separación tácita» / «abandono de instancia», Arts. 380 y 388 CPC),
`ejecucion_remate` («remate llevado a cabo» / «calificación de posturas» / «adjudicación del…»), y el
patrón de `autorizacion_venta_bienes` ampliado a «autorización judicial para la enajenación»
(petición de representante legal de menor, Art. 297 del Código Civil). Materia confirmada: 1092/1099;
los 7 restantes no son autos resolutivos de la unidad (aval institucional, oficios administrativos,
doctrinas de consulta, sentencias de referencia) y quedan en `sin_confirmar`.

**Capa de fechas de Drive y datación final.** Verificación directa (muestra de 4 carpetas / 109
archivos): el `createdTime` de Drive es 2026-12-11 para todos (preparación del árbol «Resoluciones»),
sin valor de datación; el `modifiedTime` (guardado como snapshot en la Fase 1) refleja eventos de
copia (2025-03-07: 542 autos; 2026-02-09: 31) y es posterior a la redacción (mediana +143 días), por
lo que **no se usa como fecha de redacción**. La datación final (`anio_redaccion_final` con
`fuente_anio_final`) sigue la jerarquía: **texto_literal > regla_apertura_usuario (año de apertura
del expediente cuando este es 2024-2026; validada en 86-94% de los autos con fecha literal) >
carpeta_entrega («entregados AAAA», año de entrega, 61% de coincidencia)**. Resultado: 908/1099 autos
con año; 191 expedientes antiguos quedan sin datación (null antes que inventar). Detalle y evidencias
en `ANALISIS/reporte_fechas_drive.md` y `METADATOS/drive_fechas.json`.

**Contexto aportado por el usuario (2026-12-13).** El corpus corresponde al despacho de una única
jueza (Beatriz B., según el usuario; algunos autos fueron dictados por jueces encargados cuando
consta en el texto). La producción real era de 10 a 20 autos por jornada, por lo que más de 30
archivos con la misma fecha de Drive solo puede ser un evento de copia. La fecha de creación
verdadera de cada archivo solo consta en el archivo local de Windows del usuario; su importación
como capa de datación definitiva quedó acordada como siguiente paso. Las carpetas numeradas de
Drive («07052025», «0312», …) corresponden a lotes de copia con la fecha en el nombre.
