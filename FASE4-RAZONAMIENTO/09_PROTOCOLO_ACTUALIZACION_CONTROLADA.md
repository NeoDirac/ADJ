# 09 — Protocolo de aprendizaje y actualización controlada (Fase 4)

**Versión 1.0 (2026-12-13).** Cómo registrar los casos nuevos, las combinaciones no documentadas y las
correcciones de la usuaria, sin que nada entre automáticamente a las matrices del corpus. Define los
estados del caso y el mecanismo de propuesta de actualización (el agente nunca aplica cambios al
repositorio).

Principio rector: **un caso nuevo no se incorpora por sí solo a la matriz de precedentes ni se convierte
en modelo confiable**; toda incorporación depende de la revisión de la usuaria.

---

## 1. Estados de un caso (ciclo de vida)

| Estado | Definición | quién lo fija |
|---|---|---|
| 1. **CASO RECIBIDO** | Entrada de datos registrada, ficha completada (AT-1/AT-2) | agente |
| 2. **BORRADOR GENERADO** | Borrador + informe de verificación + informe de entrega | agente |
| 3. **BORRADOR REVISADO** | La usuaria corrigió el borrador (o validó su contenido); correcciones registradas | usuaria |
| 4. **MODELO CONSOLIDADO** | La usuaria declara que ese borrador (corregido) es el modelo a seguir para esa variante | usuaria, explícita |
| 5. **NUEVO PRECEDENTE VALIDADO** | La usuaria instruye incorporarlo a las matrices (`12`/`14`) como combinación observada / maestro | usuaria, explícita |

Transiciones permitidas: 1→2→3→4→5, o corte en cualquier estado (caso abandonado/desistido: se registra
con su último estado y motivo). Un caso puede terminar en 3 sin pasar a 4/5: la revisión de un borrador no
lo convierte en modelo.

## 2. REGISTRO_CASOS.md (el soporte del aprendizaje)

Archivo de esta carpeta (`FASE4-RAZONAMIENTO/REGISTRO_CASOS.md`), mantenido por la usuaria con las
propuestas del agente. El agente, al cerrar un caso (E9), entrega la **línea de registro** lista para
añadir (AT-10); la usuaria decide su incorporación (como todo cambio del repo, la aplica ella misma —
ver modo de trabajo en `PROMPT_MAESTRO_CONTINUIDAD.md` §8).

Campos por línea (separados por `|`):

```text
fecha | nº expediente | materia/familia | combinación del caso | nivel (A/B/C/D + marcadores)
| maestro + bloques importados (AUTO-XXXXXX) | estado (1–5) | correcciones de la usuaria (resumen)
| propuesta de actualización (nº de propuesta o «—»)
```

Semántica:

- La combinación se escribe con el vocabulario del CSV de la familia (p. ej. `9 | con_hijos | allana`).
- Los estados 4/5 solo constan si la usuaria los declaró; el agente no los presume.
- Una combinación **no observada antes** que llega a estado 5 pasa a ser combinación observada
  (candidata a nueva fila de `12`/CSV); hasta entonces NO lo es (regla: la matriz solo contiene lo
  observado, y «observado» requiere auto realmente emitido y validado por la jueza).

## 3. Propuestas de actualización (qué puede proponer el agente)

Solo a partir de casos en estados 3–5, y siempre como **propuesta de texto** para que la usuaria la
aplique (nada se ejecuta contra el repo):

| Tipo | Cuándo se dispara | Contenido de la propuesta |
|---|---|---|
| **Nueva combinación** | Caso con combinación NO OBSERVADA que llegó a estado 5 | Fila nueva para `12` (sección familia, clase de frecuencia «Excepcional», auto representativo) y para `combinaciones_resumen.csv` |
| **Mejor maestro** | Un caso consolidado (estado 4) es más reciente/válido que el maestro de su variante en `14` | Entrada actualizada de `14` para esa variante (maestro nuevo, el anterior pasa a respaldo) |
| **Cautela nueva** | Corrección jurídica recurrente de la usuaria (p. ej. vigencia de una cita) | Nota de precaución para `14`/`08` correspondiente |
| **Patrón emergente** | Estados 4 repetidos con la misma adaptación de bloque | Propuesta de actualización de `13`/`10` si la práctica se estabiliza |

Cada propuesta se numera correlativamente (P-0001, P-0002…) y se entrega junto al informe del caso;
la usuaria aplica las que considere y las registra en el propio REGISTRO.

## 4. Reglas innegociables de actualización

1. Nada automático: sin declaración expresa de la usuaria, ningún contenido del repo cambia.
2. La matriz de variantes jamás recibe combinaciones hipotéticas o no validadas (regla F3-A).
3. Los autos históricos y sus metadatos no se modifican: la actualización toca `12`/`14`/`13`/`10`
   y el propio `REGISTRO_CASOS.md`, nunca `AUTOS_RESOLUTIVOS/` ni `ANALISIS/`.
4. Un caso en estado 2 (borrador sin revisar) no genera propuesta alguna.
5. El registro es la memoria del sistema: si el agente no registra, el aprendizaje se pierde.
