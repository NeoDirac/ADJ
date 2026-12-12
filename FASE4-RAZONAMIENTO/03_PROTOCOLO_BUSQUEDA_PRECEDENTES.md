# 03 — Protocolo de búsqueda y recuperación de precedentes (Fase 4)

**Versión 1.0 (2026-12-13).** Procedimiento para consultar el repositorio GitHub `NeoDirac/ADJ` y
localizar los precedentes aplicables al caso caracterizado (AT-2 + AT-3). Produce AT-4: precedentes con
identificación `AUTO-XXXXXX`, ruta de origen, razón de selección y datación.

La búsqueda **no es por palabras clave ni por materia aislada**: se realiza por variables y
circunstancias del caso contra las estructuras de conocimiento de F3-A (catálogo, matrices, evidencia CSV),
y solo después se abren los autos concretos.

---

## 1. Rutas de trabajo (todas relativas a la raíz del repo)

| Recurso | Ruta | Uso |
|---|---|---|
| Autos históricos (texto íntegro) | `AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md` | Abrir el maestro y los bloques fuente |
| Tarjeta de análisis por auto | `ANALISIS/AUTO-XXXXXX_analisis.md` | Metadatos verificados (materia, tipo de resolución, fecha de redacción, partes, fundamentos) |
| Evidencia por familia | `FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/variables_<familia>.csv` | Fila por auto con variables detectadas |
| Combinaciones observadas | `FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/combinaciones_resumen.csv` | Fila por combinación con nº de autos y ejemplares recientes |
| Matriz de variantes | `FASE3-EVOLUCION/CARACTERIZACION/12_MATRIZ_VARIANTES.md` | Clase de frecuencia y representativos |
| Matriz de precedentes | `FASE3-EVOLUCION/CARACTERIZACION/14_MATRIZ_PRECEDENTES.md` | **Maestro + respaldo por variante** |
| Casos sin equivalencia | `FASE3-EVOLUCION/CARACTERIZACION/16_CASOS_SIN_EQUIVALENCIA.md` | Abordajes por precedentes parciales |
| Catálogo de variables | `FASE3-EVOLUCION/CARACTERIZACION/11_CATALOGO_VARIABLES.md` | Marcas textuales y autos fuente por variable |
| Mapa de efectos | `FASE3-EVOLUCION/CARACTERIZACION/13_MAPA_EFECTOS.md` | Qué bloque aporta cada variable |
| Árbol de decisión | `FASE3-EVOLUCION/10_GUIA_REDACCION.md` §B | Familia/modelo y maestro por defecto |
| Inventario | `INVENTARIO/inventario_general.csv` | Materia/tipo/datación por auto cuando haga falta recencia |
| Índices de expedientes | `ANALISIS/indice_expedientes.md`, `EXPEDIENTES/<nº>/expediente.md` | Historia del proceso y procesos conexos |

Exclusiones fijas: `AUTO-000657`, `AUTO-000673`, `AUTO-000760` (fuente borrada; no citables).

## 2. Algoritmo de recuperación (B1–B9)

**B1 — Familia operativa.** Con E2 completado, fijar la familia y su CSV de evidencia:

| Familia | CSV | Volumen |
|---|---|---|
| Fijación | `variables_fijacion_alimentos.csv` | 279 autos |
| Extinción | `variables_extincion_alimentos.csv` | 128 autos |
| Apremio/incumplimiento | `variables_apremio_incumplimiento.csv` | 207 autos |
| Divorcio | `variables_divorcio.csv` | 152 autos |
| Rebaja | `variables_incidentes.csv` (rebaja) | 62 autos |
| Aumento | `variables_incidentes.csv` (aumento) | 48 autos |
| Otras familias | `variables_otras_familias.csv` | 223 autos |

**B2 — Consulta del CSV familiar.** Localizar las filas cuyo patrón de variables coincida con las
determinantes CONFIRMADAS del caso (modo/actitud, beneficiario, nº de hijos, circunstancias calificadas).
Las columnas del CSV son las marcas textuales de `11`. Usar las filas para: confirmar que la combinación
existe, ver cuántos autos la tienen y cuáles son recientes.

**B3 — Fila de combinación.** Buscar la combinación en `combinaciones_resumen.csv`
(`familia,combinacion,n_autos,ejemplares_recientes`). Resultados posibles: fila exacta (anotar n y
ejemplares), fila parcial, o ausencia (combinación no observada → marcador del protocolo 04).

**B4 — Matriz de variantes (`12`).** Confirmar la clase de frecuencia (Recurrente ≥ 20 · Frecuente 5–19 ·
Ocasional 2–4 · Excepcional 1) y los autos representativos listados. Las combinaciones marcadas
`[HIPOTÉTICA]` en `12` **no** existen en el corpus: si el caso coincide con una, tratar como NO OBSERVADA.

**B5 — Matriz de precedentes (`14`).** Tomar de la sección de la familia: **maestro** (ejemplar vigente
consolidado) y **respaldos**, con la razón de utilidad de cada uno y las precauciones de datación.
Si la variante del caso tiene entrada en `14`, ese maestro es el candidato principal.

**B6 — Apertura de documentos.** El índice o resumen nunca basta para redactar: el maestro seleccionado
se abre completo en `AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md`, junto con su tarjeta
`ANALISIS/AUTO-XXXXXX_analisis.md` (fecha de redacción, materia confirmada, tipo de resolución, partes).
Los respaldos se abren cuando de ellos se vaya a tomar un bloque (B7) o cuando haya que elegir entre
ejemplares de parecida datación.

**B7 — Si no hay fila exacta: búsqueda por bloques.** Descomponer el caso en las circunstancias que
difieren del maestro (protocolo 04 §3) y para cada una localizar su fuente:

1. `16_CASOS_SIN_EQUIVALENCIA.md` §de la familia: abordaje documentado con autos concretos.
2. `13_MAPA_EFECTOS.md`: qué bloque aporta la variable y ejemplos.
3. Búsqueda textual en el repo por la marca textual de la variable (`11`), p. ej.:
   `repo:NeoDirac/ADJ "ya se encuentra fijada" path:AUTOS_RESOLUTIVOS`
   o `repo:NeoDirac/ADJ "certificado CONADIS" path:AUTOS_RESOLUTIVOS`
   y, si el resultado es un bloque útil, abrir el auto completo antes de usarlo.
4. Filas del CSV familiar que tengan la columna de esa variable activa: son los autos fuente directos.

**B8 — Control de recencia.** Para cada precedente seleccionado, leer su datación en la tarjeta
(`anio_redaccion_final` y `fuente_anio_final`). Reglas: preferir 2025-H2/2026; si el maestro o bloque
provenga de un ejemplar antiguo, aplicar la actualización de redacción según
`FASE3-EVOLUCION/08_PATRONES_OBSOLETOS.md` (Nota final, cierre, sigla 048-13-SCN-CC, designación de los
hijos) y registrarlo como advertencia. Nunca usar fechas de Drive como datación (regla F2.1).

**B9 — Registro en AT-4.** Cada precedente queda con: `AUTO-XXXXXX` · ruta completa · razón de selección
(maestro de la variante / bloque fuente de la variable X / respaldo por datación) · datación y estado de
actualización. Esta lista alimenta la comparación (04) y aparece en la entrega (informe AT-9).

## 3. Casos con referencia a otros expedientes

Si el caso declara «pensión ya fijada en otro expediente», «título alimentario previo» o similar:

1. Pedir a la usuaria el número del proceso (dato obligatorio, `17` §C/D).
2. Localizar ese proceso en `EXPEDIENTES/<número>/expediente.md` y/o `ANALISIS/indice_expedientes.md`
   para **contexto** (qué autos se dictaron, en qué fechas).
3. Los datos de ese otro expediente (monto vigente, código SUPA) solo entran al borrador si la usuaria
   los confirma; la consulta del repo no sustituye su confirmación.

## 4. Reglas de idoneidad de la búsqueda

1. **Primero la estructura, luego el texto:** nunca seleccionar por coincidencia de palabras sueltas
   (coincidencia superficial ≠ equivalencia; protocolo 04 §5).
2. **Un maestro por variante:** no acumular dos maestros de la misma variante; si hay duda entre
   ejemplares, elegir por datación más reciente y registrar el otro como respaldo.
3. **Respaldos con propósito:** un respaldo entra a AT-4 solo si aporta algo (bloque, datación, matiz);
   no se listan por coleccionismo.
4. **Sin resultado ≠ sin derecho:** agotar B2–B7 antes de declarar nivel D; la ausencia de precedente
   documental no es ausencia de solución jurídica (15 §3).

## 5. Consulta puntual del inventario y de los índices

- `INVENTARIO/inventario_general.csv`: columnas `materia_confirmada_f2`, `tipo_resolucion_f2`,
  `anio_redaccion_final` — para recencia o para la vía «otra materia» del árbol (10 §B: buscar por
  materia y elegir el ejemplar más reciente).
- `ANALISIS/indice_materias.md` / `indice_tipos_resolucion.md`: conteos por materia para confirmar que
  la familia existe en el corpus.
- `ANALISIS/indice_fundamentos.md`: frecuencias de citas normativas — material de apoyo para el
  protocolo 08, no para validar vigencias.

## 6. Cuándo abrir autos completos (resumen)

| Situación | Abrir completo |
|---|---|
| Maestro seleccionado (siempre) | Sí, `AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md` + tarjeta |
| Bloque a importar | Sí, el auto fuente del bloque |
| Elegir entre ejemplares de datación similar | Sí, al menos los dos candidatos |
| Confirmar existencia de una combinación | No basta el CSV/`12` solo si hay duda razonable; entonces sí |
| Verificar una cifra o nombre del borrador | Sí, el auto fuente específico |
