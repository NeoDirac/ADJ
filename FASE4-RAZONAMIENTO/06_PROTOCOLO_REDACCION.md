# 06 — Protocolo de redacción del borrador (Fase 4)

**Versión 1.0 (2026-12-13).** Procedimiento para convertir el plan de adaptación (AT-6) en un borrador
completo (AT-7). La redacción se hace siempre **sobre el texto del maestro abierto**
(`AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md`), bloque a bloque, aplicando el plan: nunca sobre una plantilla
recordada de memoria.

Base de redacción: `FASE3-EVOLUCION/10_GUIA_REDACCION.md` (esqueletos §C, terminología §D,
fundamentos §E, procedimiento §F). Este protocolo añade el control de procedimiento, la fidelidad de
datos y las reglas de circunstancias concretas.

---

## 1. Precondiciones (se comprueban antes de escribir)

1. AT-2 sin campos obligatorios en FALTANTE/CONTRADICTORIO sin autorización expresa de la usuaria.
2. AT-5 con nivel asignado y AT-6 con plan completo (toda incorporación tiene fuente abierta).
3. Maestro y autos fuente de bloques abiertos en la sesión.
4. Datos de cálculo disponibles (ingresos, SBU, montos, cuotas) o marcados como faltantes.

## 2. Orden de trabajo por bloques

1. **VISTOS** (fórmula de la familia: asumo/avoco/reintegrada + Acción de Personal 1726-DNTH-2021-JT
   según el maestro; en M6, la referencia a la sentencia 012-17-SIN-CC y la resolución anunciada oralmente).
2. **Considerandos** en el orden del esqueleto, con sus títulos del repertorio y la numeración/puntuación
   de la familia (femenina en fijación 2026, masculina en divorcio/apremio).
3. **Parte resolutiva** (QUINTA/QUINTO/SEXTO según familia): la decisión, con montos en doble formato y
   la fecha de exigibilidad («desde la fecha de presentación de la demanda, esto es desde el {FECHA}»).
4. **Cierre** según la familia (bifurcación NOTIFÍQUESE con/sin tilde; línea «Actúe… Secretaria» en
   divorcio/tutor si consta).
5. **RESUMEN DE FÁCIL COMPRENSIÓN** (repetir lo dispositivo en llano, con las grafías correctas — nunca
   el typo «REUSMEN»).
6. **Nota final** con la fórmula vigente (CNJ 06-2023 + Satje, sin la palabra «Sentencias»).

## 3. Sustitución de variables (catálogo operativo)

Sustituir las variables del esqueleto (`10` §C/F) con los datos D de la ficha, aplicando:

| Variable | Regla |
|---|---|
| `{ACTORA}` `{DEMANDADO}` `{BENEFICIARIO}` y nombres de NNA | MAYÚSCULAS exactas de la ficha; nunca «el menor»/«menores de edad» como designación |
| `{EDAD}` | Edad CONFIRMADA por persona («su hijo {N}, de {edad} años de edad») |
| `{MONTO}` | Doble formato: «(USD. 142.14) CIENTO CUARENTA Y DOS CON 14/100…» — la parte en letras se genera a partir del número y se muestra al usuario (origen C) |
| `{FECHA_DEMANDA}` `{FECHA}` | Fecha completa literal de la ficha |
| `{SBU}` `{NIVEL}` `{PCT}` | Del cálculo §4; si no constan, {DATO_FALTANTE} |
| `{SECRETARIA}` | Solo si CONFIRMADO; si no, {DATO_FALTANTE} + advertencia |
| `{INGRESO}` `{RESULTADO}` | Del cálculo §4 |
| Datos del matrimonio (tomo/página/acta) | Del dispositivo: solo datos D |
| Código SUPA / dirección de allanamiento / fechas de cuotas | Solo datos D |

Cualquier otro hueco del maestro que no tenga dato D queda `{DATO_FALTANTE}` y se añade a la lista de
faltantes del AT-7. **Nunca** se rellena con texto del propio maestro de otro caso.

## 4. Cálculos (origen C: reproducibles y verificados)

1. **Tabla de alimentos:** nivel del ingreso → porcentaje legal por nº de hijos según tabla
   MIESS-2023-008 / 048-13-SCN-CC → operación literal «{INGRESO}*{PCT}% = {RESULTADO}» reproducida en el
   bloque de análisis, como en el maestro. Verificar aritméticamente el resultado.
2. **Acuerdo:** verificar que el monto acordado cumple el mínimo de tabla y decirlo como el maestro
   («el acuerdo, cumple con los parámetros…»).
3. **Fórmulas de pago:** sumar cuotas contra el saldo; comprobar que el plan cuadra y transcribirlo.
4. **Indexación/doble pensión** (Innumerados 15/16) y fecha de exigibilidad: aplicar según el maestro.
5. Todo cálculo se anota en AT-7 para la verificación (07 §3.2).

## 5. Circunstancias concretas de cada persona (no sustitución ciega de plantilla)

1. La **valoración de prueba** de cada considerando se redacta con las pruebas que la ficha reporta
   (documentos confidenciales/IETRI/IESS en NCD; acta de audiencia; certificados CONADIS; matrícula;
   partida de defunción; denuncias): sin pruebas reportadas, no se describen pruebas.
2. Cada beneficiario aparece con sus circunstancias: enumeración por hijo con edad; matrícula del
   estudiante; porcentaje de discapacidad y ayuda técnica; escucha y medida de protección; régimen de
   visitas del caso (días/horas/frecuencia) — con los datos D, no con los del maestro.
3. Los bloques del plan (INCORPORAR/ELIMINAR) se aplican en el punto exacto del esqueleto previsto por
   `13`; la numeración resultante se reordena para quedar continua y coherente.
4. Coherencia dispositivo ↔ análisis: la parte resolutiva repite exactamente lo decidido en la
   motivación (nº de beneficiarios, montos, medidas, fechas).

## 6. Prohibiciones absolutas

1. No inventar hechos, pruebas, comparecencias, acuerdos, fechas, normas ni actuaciones procesales
   (puerta única de datos, 01 §5).
2. No mezclar bloques de familias distintas sin analogía justificada y advertencia.
3. No reproducir patrones obsoletos (`08_PATRONES_OBSOLETOS.md`: «menores de edad» como designación,
   «048-13-SCS-CC», «PRIMERO.-» en familias que ya migraron, CPC, Nota con «Sentencias», «hij@s»,
   typo «REUSMEN», «Unidad Judicial de la Familia» con «de la»).
4. No citar el COGEP sin la primera cita completa + «en adelante COGEP».
5. No dejar ningún `{DATO_FALTANTE}` sin listar en AT-7 y comunicar.
6. No transcribir del maestro datos de su caso original (nombres, montos, fechas) — solo su texto
   estructural.
7. No «corregir» el estilo del despacho hacia variantes no documentadas (la fidelidad es al maestro).

## 7. Salida de la etapa

AT-7: borrador completo + lista de {DATO_FALTANTE} + lista de cálculos realizados + lista de bloques
tomados de otros autos (de AT-6). El borrador pasa a verificación (07) sin mostrarse aún a la usuaria,
salvo su petición expresa de verlo antes.
