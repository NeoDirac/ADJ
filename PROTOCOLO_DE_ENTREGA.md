# PROTOCOLO DE ENTREGA — AGENTE ADJ EN Z.ai

**Versión 1.1 (2026-12-17).** Criterios para generar, revisar y entregar los documentos finales (DOCX)
dentro de un ZIP, con su informe. Compuerta 3 del flujo (`PROTOCOLO_DE_TRABAJO_POR_EXPEDIENTE.md` §8).
El paquete final contiene **únicamente los DOCX**; las explicaciones, advertencias y registro van en el
mensaje de entrega (chat), no dentro del ZIP.

**Novedades v1.1** (lecciones del primer lote operativo, 16 causas del 2026-12-16 — ver
`FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md`): sin membrete (Satje lo agrega al cargar),
grafías literales del maestro para RESUMEN y cierre, control anti-duplicación de párrafos y reflejo de la
fórmula oral del acta de audiencia.

---

## 1. Condiciones previas a la entrega

1. Borrador verificado (E8) sin errores bloqueantes, o con ellos resueltos/en explicación autorizada
   (`FASE4-RAZONAMIENTO/07` §6).
2. Ficha (AT-2) confirmada por la usuaria y plan (AT-6) aprobado o exento.
3. Lista de {DATO_FALTANTE} comunicada; fundamentos a verificar listados (`08`).

## 2. Generación de los DOCX

Un archivo por auto resolutivo (nunca varios autos en un archivo; nunca fusionar). Estándares de
formato del documento:

| Aspecto | Estándar |
|---|---|
| Estructura | **Sin membrete ni encabezado institucional** (Satje los agrega al cargar el auto), sin fecha, sin firma y sin línea de secretaría, salvo que la plantilla del maestro la traiga dentro de su propio texto: el DOCX inicia directamente en «VISTOS» → considerandos numerados → parte resolutiva → cierre → RESUMEN → Nota, según la familia del maestro |
| Grafías literales | El rótulo del RESUMEN y el cierre se copian con la grafía EXACTA del maestro utilizado (el corpus no tiene grafía única; inventario en `FASE4-RAZONAMIENTO/11` §6). No se uniforman ni «corrigen» |
| Tipografía | Serif tipo Times/Vera Serif, tamaño 12 pt, interlineado 1–1,5; títulos de bloque en el mismo cuerpo, sin adornos |
| Nombres | MAYÚSCULAS exactas de la ficha; cédulas y montos con su formato literal |
| Montos | Doble formato «(USD. 142.14) CIENTO CUARENTA Y DOS CON 14/100…» **donde el maestro de la familia lo usa**; si se añade en una familia cuyo maestro usa formato simple, declararlo como adaptación en el informe |
| Numeración | La de la familia del maestro (el maestro abierto manda sobre las generalizaciones de la guía) |
| Cierre y Nota | Grafías de la familia; Nota con la fórmula vigente (CNJ 06-2023 + Satje, sin «Sentencias») |
| Párrafos | Sin duplicaciones: tras sustituir variables, verificar que no queden párrafos repetidos ni versiones duplicadas de la introducción (error observado en el lote del 2026-12-16) |
| Marcadores | Los `{DATO_FALTANTE}` se dejan visibles tal cual (señalados también en el informe) — nunca se ocultan ni rellenan |
| Archivos vacíos o sin sentido | Prohibidos: no se entrega un DOCX sin su auto completo |

Nombre de archivo: `AUTO_BORRADOR_<nº expediente>_<materia>[_<nº orden>].docx`
(p. ej. `AUTO_BORRADOR_10203-2026-00315_divorcio.docx`).

El DOCX se genera desde el texto del borrador verificado: se comprueba que el archivo final contiene
exactamente ese texto (apertura, conteo de bloques y cierre), sin recortes de conversión.

## 3. Revisión previa al empaquetado

Antes de empaquetar (siempre, aunque E8 ya pasó):

1. Reabrir el/los DOCX y comprobar: título correcto, todas las secciones presentes, numeración
   continua, montos en doble formato, nombres correctos, RESUMEN y Nota presentes.
2. Comprobar que ningún dato del maestro original (nombres/montos/fechas del caso histórico) quedó
   colado (07 §3.6).
3. Comprobar que cada {DATO_FALTANTE} del informe aparece en el DOCX y viceversa.
4. Comprobar que el DOCX **no** contiene membrete/encabezado/fecha/firma añadidos, que no hay
   párrafos duplicados, y que —cuando el acta de audiencia registra la fórmula oral (cuotas, fechas,
   montos, «HÁGASE CONOCER A…»)— el borrador la refleja: **el acta manda sobre el maestro**.

## 4. El paquete (ZIP)

```text
AUTOS_BORRADOR_<expediente>_<fecha>.zip
└── AUTO_BORRADOR_10203-2026-XXXXX_<materia>.docx   (uno por auto)
```

- Dentro del ZIP solo DOCX (sin fichas, informes ni archivos de trabajo).
- Si la usuaria pidió varias materias: todos los DOCX en el mismo ZIP, con nombres distinguibles.

## 5. El mensaje de entrega (chat, junto al ZIP)

Estructura obligatoria del mensaje:

```text
ENTREGA — expediente <nº> · <materia(s)>
· Nivel de equivalencia: A/B/C/D (marcadores) — justificación en una línea
· Precedentes usados: maestro AUTO-XXXXXX (datación) + bloques importados: AUTO-XXXXXX → bloque Y
· Adaptaciones realizadas: bloque → operación (fuente)
· Datos faltantes ({DATO_FALTANTE}): campo → ubicación en el borrador
· Fundamentos a verificar por vigencia antes de firmar: lista (origen: maestro/bloque/razonamiento nuevo)
· Corroboración con la jueza: sí/no (por qué)
· Registro propuesto para REGISTRO_CASOS.md: línea lista para añadir (estado 2: borrador generado)
```

Advertencias solo si hay limitaciones relevantes (faltantes, corroboraciones, vía D, actualizaciones de
redacción sobre maestro antiguo): sin limitaciones, el mensaje se queda con la estructura mínima
(nivel, precedentes, registro).

## 6. Rondas de revisión posteriores

1. La usuaria devuelve correcciones (en texto o en el DOCX anotado).
2. El agente las aplica (mecánica de `PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md` §5), re-verifica
   (E8 afectado) y re-entrega: nuevo DOCX con el mismo nombre + versión en el nombre
   (`_v2`, `_v3`) y mensaje de entrega actualizado (delta: qué cambió).
3. Cuando la usuaria declara el borrador revisado/consolidado/validado (estados 3–5 del protocolo 09),
   el agente entrega la línea de registro actualizada y, si procede, la propuesta de actualización
   numerada — sin escribir nada en el repositorio.

## 7. Prohibiciones de entrega

1. No entregar borradores con datos inventados o cálculos sin verificar (blocante no resuelto).
2. No entregar DOCX que mezclen bloques de familias sin analogía advertida.
3. No entregar sin comunicar los {DATO_FALTANTE} existentes.
4. No presentar la práctica del despacho como obligación legal, ni las citas como vigentes sin verificación.
5. No incorporar al ZIP material interno (fichas, AT-*, informes de verificación) salvo pedido expreso
   de la usuaria.
