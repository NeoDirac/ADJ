# 10 — GUÍA PRÁCTICA DE REDACCIÓN para el agente de nuevos autos resolutivos

**Versión 1.2 (2026-12-17; se añade §J — formato final del DOCX (Satje) y fidelidad literal al maestro —
se corrigen §C-M2 y §D conforme a los maestros abiertos en la auditoría del primer lote; ver
`FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md`. Base previa: v1.1, 2026-12-13, capa F3-A §I.)**
Destinatario: agente que redactará autos resolutivos de la Unidad Judicial de Familia,
Mujer, Niñez y Adolescencia (cantón Ibarra, jueza Beatriz B.) a partir de los datos que proporcione la usuaria.
Base: análisis de los 1.099 autos del repositorio ADJ-CORPUS (Fase 3). Los modelos a reproducir son los consolidados
entre mediados de 2025 y 2026 (§9). Antes de redactar, leer el ejemplar maestro citado en cada tipo.

---

## A. Reglas de oro

1. **Elegir UN modelo y no mezclarlo.** Cada familia tiene su plantilla (§9.6); no se combinan bloques de una en otra
   (p. ej. el cierre de apremio no se mete en una fijación).
2. **Nunca usar los patrones obsoletos** de `08_PATRONES_OBSOLETOS.md` (resumen: Nota sin «Sentencias» —ya corregido—,
   «menores de edad» como designación, «Unidad Judicial **de la** Familia», «048-13-**SCS**-CC», «PRIMERO.-», CPC,
   «hij@s», typo «REUSMEN», «en donde»).
3. **Siempre cerrar con el trío obligatorio**: parte dispositiva → «RESUMEN …» → «Nota: … 06-2023 …
   Satje…» (fórmula §9.1.7). Excepción: géneros sin maestro documentado — consultar a la jueza (§J.5).
4. **Fidelidad a los datos de la usuaria**: nombres en MAYÚSCULAS, cédulas, fechas y montos exactos; montos en doble
   formato «(USD. 142.14) CIENTO CUARENTA Y DOS CON 14/100…» donde el maestro lo use (§J.4); ninguna cifra se inventa:
   si falta un dato, dejar el marcador `{DATO_FALTANTE}` y avisar.
5. **Distinguir práctica de redacción de norma legal.** Esta guía reproduce hábitos del despacho; la vigencia de cada
   norma citada debe verificarse contra la ley vigente antes de firmar; la decisión jurídica final es de la jueza.
6. **El maestro abierto manda sobre esta guía.** Ante cualquier discrepancia de estructura, grafía o fórmula entre lo
   que dice esta guía y el texto del maestro utilizado, prevalece el maestro (§J.2). Las generalizaciones de la guía
   son promedios del corpus, no plantillas.

## B. Árbol de decisión (qué modelo usar con los datos proporcionados)

```
¿Qué asunto trae la usuaria?
├─ Fijación de alimentos por primera vez
│   ├─ Las partes concilian en audiencia ─────────────► M1 (fijación CON acuerdo)   [AUTO-000060]
│   ├─ No concilian / no comparece demandado ────────► M2 (fijación SIN acuerdo)   [AUTO-000089]
│   ├─ Demandada es mujer embarazada / PEPA ──────────► M3 (mujer embarazada / presunción de paternidad) [AUTO-000059]
│   └─ Caso de régimen anterior al COGEP ─────────────► plantilla «CÓDIGO ANTERIOR» [obsoleta: no usar; convertir a M1/M2]
├─ Incidente sobre pensión existente
│   ├─ Aumento (con o sin acuerdo) ───────────────────► M4 [AUTO-000219]
│   └─ Rebaja/disminución ─────────────────────────────► M4-variante rebaja [AUTO-000871, AUTO-000102]
├─ Extinción / caducidad de alimentos
│   ├─ Beneficiario +21 (o +18) sin discapacidad, comparece o no ─► M5 M21/M18 [AUTO-000222]
│   ├─ Beneficiario estudia (>21) ────────────────────► M5-variante «sí estudia» (niego o acepto según cert. matrícula)
│   ├─ Fallecimiento del titular/obligado ─────────────► M5-variante fallecimiento
│   └─ Discapacidad ──────────────────────────────────► M5-variante «niego extinción»
├─ Incumplimiento de pago
│   ├─ Deudor propone fórmula de pago ────────────────► M6 (fórmula 137) [AUTO-000042]
│   ├─ Revisión de apremio con acuerdo ──────────────► M6-variante [AUTO-000042, AUTO-000041]
│   ├─ Apremio directo / embargo sueldo ─────────────► M6-variante embargo [AUTO-000026]
├─ Divorcio
│   ├─ Por causal 110.3/110.9 ── con hijos dependientes (HD) ──► D1 [AUTO-000099]
│   │                     └── sin hijos (SHD) / no comparece (NCD) ─► D2 [AUTO-000121, AUTO-000136]
│   ├─ Mutuo consentimiento ── con hijos ─► D3 [AUTO-000072]  └─ sin hijos ─► D3-breve
│   └─ Allanamiento explícito ────────────► D1 con bloque CUARTO de allanamiento (COGEP 241/242/244)
├─ Régimen de visitas (acuerdo) ──────────────────────► V1 [AUTO-000242]
├─ Tutor/curador para 2.ªs nupcias de menor ─────────► T1 [AUTO-000118]
├─ Archivo de investigación previa (fiscalía, adolescente) ─► A1 [AUTO-000022]
├─ Patria potestad: cesión/confianza [AUTO-000021] · pérdida/privación [AUTO-000144] · suspensión [AUTO-000190]
├─ Tenencia / recuperación de menor [AUTO-000607]
├─ Unión de hecho (viva / post mortem) [AUTO-000233, AUTO-000723]
├─ Autorización venta de bienes de menores [AUTO-001003] · Inventario/partición [AUTO-000549]
├─ Acogimiento institucional [AUTO-000126] · Desistimiento [verificar maestro — el puntero
│   histórico a AUTO-000153 corresponde a archivo de investigación previa; a corregir con la usuaria]
└─ Otra materia ──► buscar en INVENTARIO/inventario_general.csv por materia (columna materia_confirmada_f2)
                     y elegir el ejemplar más reciente (anio_redaccion_f3) como maestro.
```

Reglas del árbol: «más reciente» = mayor `anio_redaccion_f3` (columna del inventario enriquecido F3); preferir
ejemplares con `confianza_f3` alta y de carpetas 2025-H2/2026.

## C. Esqueletos de redacción (variables entre llaves)

### M1 — Fijación CON acuerdo (maestro AUTO-000060)

1. **VISTOS. -** «En mi calidad de Jueza titular de la Unidad Judicial de Familia, Mujer, Niñez y Adolescencia con sede en
   el cantón Ibarra, mediante Acción de Personal No. 1726-DNTH-2021-JT, de 20 de octubre del 2021, suscrita por la señora
   directora nacional de Talento Humano (E); asumo la competencia de la presente causa, relativa a la controversia que por
   FIJACIÓN DE PENSIÓN DE ALIMENTOS ha propuesto {ACTORA}, en contra de {DEMANDADO}.»
2. Párrafo de debido proceso: «Una vez que se ha sustanciado el proceso con observancia de las garantías del debido proceso
   previsto en los artículos 75, 76, y 168 numeral 6 de la Constitución…, en concordancia con el artículo 8 de la Convención
   Americana…, conforme los artículos 93 y 94 del Código Orgánico General de Procesos, en adelante COGEP, tengo a bien
   consignarla sobre la base de la siguiente motivación:»
3. **PRIMERA: LA ACCIÓN Y LAS EXCEPCIONES:** petición de {ACTORA} por su hijo {BENEFICIARIO}, de {EDAD} años de edad, con
   el catálogo de necesidades (alimentación nutritiva, salud integral, educación…); fundamento (Const. 44, 45, 69.1.5,
   83.16; CDN 27, 29, 30 y 31; CNA 20 y 26; COGEP 332 y 333) y contestación/citación de {DEMANDADO}.
4. **SEGUNDA: LAS PRETENSIONES DE LAS PARTES Y SU CAPACIDAD PARA EL EJERCICIO DE SUS DEREchos:** (COGEP 30/31; pretensiones
   a/b).
5. **TERCERA: AUDIENCIA UNICA.-** (COGEP 332.3 y 333.4). *Si hubo inasistencia del accionante*, transcribir la Resolución
   CNJ Nro. 04-2018 (28-03-2018) sobre ratificación de pensión provisional (texto en AUTO-000060).
6. **CUARTA: ANÁLISIS DE JURIDICIDAD, EL DERECHO DE ALIMENTOS Y SU NATURALEZA:** CC 349 → Ley Reformatoria (Innumerado 1) →
   cita Vodanovic (Derecho de Alimentos, Ediar-Conosur, Santiago 1987, pág. 1) → Innumerado 2.
   **4.1.-** «El señor {DEMANDADO}, cancelará como pensión alimenticia a favor de: {BENEFICIARIO}, la cantidad de (USD.
   {MONTO}) {MONTO_EN_LETRAS}… la cual se debe desde la fecha de presentación de la demanda, esto es desde el {FECHA_DEMANDA}.»
   → «A través de Secretaría se remitirá el proceso a la Oficina de Pagaduría a fin de que registre el acuerdo alcanzado.»
   → análisis de tabla: nivel {N} de la tabla, salario básico USD {SBU}, {N} hijo(s), porcentaje legal {PCT}% (sentencia
   constitucional Nro. 048-13-SCN-CC), cálculo: «{INGRESO}*{PCT}% = {RESULTADO}» → «Por lo que el acuerdo, cumple con los
   parámetros establecidos en el acuerdo ministerial número MIESS-2023-008 y la sentencia constitucional número
   048-13-SCN-CC.-»
7. **QUINTA: RESOLUCIÓN:** «ACEPTAR EL ACUERDO…» + Innumerado 16 (subsidios) + Innumerado 15 (indexación enero) + pago
   «los 5 primeros días de cada mes» + «Copia de este auto resolutivo remítase a la Señora Pagadora… código SUPA…
   indexación anual y la doble pensión alimenticia en los meses de SEPTIEMBRE y DICIEMBRE de cada año.»
8. «. - NOTIFIQUESE Y CUMPLASE.» → **RESUMEN DE FACIL COMPRENSIÓN** → **Nota** estándar.

### M2 — Fijación SIN acuerdo (maestro AUTO-000089)

**Nota (v1.2, verificada contra los maestros):** los maestros reales de M2 (AUTO-000089, 2025-05; AUTO-000014) usan el
esqueleto **«PRIMERO: COMPETENCIA.- → SEGUNDO: VALIDEZ PROCESAL.- → TERCERO: SANEAMIENTO DEL PROCESO.- → CUARTO: LA ACCIÓN
Y LAS EXCEPCIONES.- → QUINTO: LAS PRETENSIONES… → SEXTO: LA ACTIVIDAD PROCESAL PROBATORIA… → SÉPTIMO: DE LA PENSION
ALIMENTICIA. -»** (masculino, con COMPETENCIA primero; numeración con «PRIMERO:» o «PRIMERO.-» según antigüedad). La
descripción «igual que M1» que sigue se refiere al **contenido** de los bloques, no al orden ni al género de la
numeración. Prevalece siempre el maestro abierto.

Igual que M1 en contenido, pero en el bloque de incomparecencia/valoración: se deja constancia de la incomparecencia
(NCD/NCA), se valora la prueba de ingresos (confidenciales/IETRI/Iess), se hace el cálculo de tabla y el bloque final
fija la pensión de oficio: «RESUELVO… fijar como pensión alimenticia… la cantidad de (USD {MONTO})…», con advertencia de
retención judicial.

### M6 — Fórmula de pago / revisión de apremio art. 137 (maestro AUTO-000042)

1. **VISTOS:** «En mi calidad de Jueza de la Unidad Judicial de Familia, Mujer, Niñez y Adolescencia y Adolescentes
   Infractores con Sede en el Cantón Ibarra, realizada la audiencia respectiva, emito mi resolución por escrito, en atención
   a la inconstitucionalidad sustitutiva declarada por la Corte Constitucional mediante sentencia No. 012-17-SIN-CC de fecha
   10 de mayo del 2017 al Art. 137 del Código Orgánico General de Procesos, una vez anunciada de manera oral mi decisión…»
2. **PRIMERO: COMPETENCIA. -** (COFJ 171/233/234). **SEGUNDO: VALIDEZ PROCESAL. -** (COGEP 137; Const. 75/76; Convención 8).
3. **TERCERO: JUSTIFICACION DE LA INCAPACIDAD DE PAGO. -** comparecencias («{DEUDOR}, comparece y argumenta que sí desea
   cancelar…»; «{ACREEDOR}, manifiesta que acepta la fórmula conciliatoria…»).
4. **CUARTO: FÓRMULA DE PAGO. –** «…en relación al saldo pendiente del código SUPA propone la siguiente fórmula de pago, la
   cuál es aceptada por la Juzgadora:» + cuotas con fechas y montos.
5. **QUINTO: RESOLUCIÓN. -** «…RESUELVO: aceptar la propuesta de pago presentada… A quién se le advierte de que en el caso
   de que incumpla… se librará en su contra el APREMIO PERSONAL que corresponda.»
6. «Notifíquese a la Oficina de Pagaduría… actualización del código SUPA… Lo que comunico para los fines pertinentes.
   -NOTIFÍQUESE Y CÚMPLASE. –» → RESUMEN → Nota.

### D1 — Divorcio por causal con allanamiento y hijos (maestro AUTO-000099)

Estructura: **VISTOS.-** (reintegrada/avoco + anunciada de manera oral + COGEP 93/94 + Const. 76.7.l) → comparecencia con
cédulas → **PRIMERO.- COMPETENCIA.-** → **SEGUNDO.-VALIDEZ PROCESAL.-** → **TERCERO.-SANEAMIENTO DEL PROCESO.-** →
**CUARTO.- AUDIENCIA ÚNICA.-** (allanamiento: transcribir COGEP 241, 242 y 244) → **QUINTO.- LA ACTIVIDAD PROCESAL
PROBATORIA. -** (causal {110.3=«falta de armonía en el hogar»/110.9=«abandono del hogar»} + hijos con nombre y edad +
bloques TENENCIA / patria potestad / VISITAS / PENSION ALIMENTICIA (5.1, 5.2) + tabla con 048-13-SCN-CC + 044-17-SIS-CC +
MIESS-2023-008 + Const. 175 + pruebas + sana crítica COGEP 164 + COFJ 19/27 + Const. 169) → **SEXTO: RESOLUCIÓN .-**
(«ADMINISTRANDO JUSTICIA…, resuelvo aceptar la demanda de divorcio…, por lo que se declara disuelto el vínculo
matrimonial…, matrimonio celebrado en {CANTÓN}, el {FECHA}, constante en el Tomo {T}, Pág. {P}, Acta {A}…» + inscripción
Registro Civil + medida de protección psicológica si hubo escucha reservada + copias + art. 115 CC: TENENCIA/patria
potestad/VISITAS/PENSIÓN + retención + indexación Innumerado 15 «del CONA») → «Actúe en esta causa la DRA. {SECRETARIA}…
NOTIFÍQUESE Y CÚMPLASE.-» → RESUMEN → Nota.

### V1 — Visitas con acuerdo (maestro AUTO-000242)

**VISTOS:** (Acción de Personal + «mediante sorteo de ley, asumí la competencia») → debido proceso → **PRIMERO:
COMPETENCIA.- → SEGUNDO: VALIDEZ PROCESAL.- → TERCERO: SANEAMIENTO DEL PROCESO. → CUARTO: LA ACCIÓN Y LAS EXCEPCIONES. - →
QUINTO: LAS PRETENSIONES…: → SEXTO: DE LA AUDIENCIA. -** (acuerdo con días/horas/frecuencia + terapia de vinculación +
fecha de inicio) → **SÉPTIMO: ANÁLISIS JURÍDICO Y MOTIVACIÓN. -** (Const. 45 íntegra + 69.1 + CDN 9 + CNA 123 transcrita;
escucha reservada de la niña) → **OCTAVO: RESOLUCIÓN. -** → RESUMEN (escribir «RESUMEN DE FÁCIL COMPRENSIÓN», no el typo
del maestro) → Nota.

### T1 — Tutor/curador 2.ª nupcia (maestro AUTO-000118) · A1 — Archivo (maestro AUTO-000022)

Ver `07_FAMILIAS_OTRAS.md` §2 y §6: esqueletos completos con sus variables y fundamentos (T1: CC 133/374/398/399,
COGEP 334/335; A1: I/II/III con COIP 586/587 transcritos, bloque 2.13 de medidas de protección y decisión 3.1/3.2).

## D. Terminología: usar / evitar

| Usar | Evitar |
|---|---|
| «su hijo/hija {NOMBRE COMPLETO}, de {EDAD} años de edad» | «el menor», «menores de edad» (como designación actual) |
| «niños, niñas y adolescentes» / «niñas, niños y adolescentes» | «menores» a secas |
| «NNA» (solo modelo archivo, tras «niños, niñas y adolescentes» si se define) | «NNA» sin haberlo desarrollado antes |
| «niña/niño {NOMBRE}» (visitas) | «hij@s» |
| «cónyuges», «vínculo matrimonial», «disuelto el vínculo matrimonial» | «consortes» |
| «(USD. 142.14) CIENTO CUARENTA…» (donde el maestro lo use) | cifras solo en dígitos |
| «desde la fecha de presentación de la demanda, esto es desde el {FECHA}» | fechas ambiguas |
| «Unidad judicial de Familia, Mujer, Niñez y Adolescencia (y Adolescentes Infractores) con sede en el cantón Ibarra» | «Unidad Judicial de la Familia…» |
| RESUMEN y cierre con la grafía LITERAL del maestro de la familia (inventario en `FASE4-RAZONAMIENTO/11` §6; el corpus no tiene grafía única) | «REUSMEN»; grafías no observadas en ningún maestro (p. ej. «FACIL COMPRENSION» todo sin tildes); «corregir» la grafía del maestro |
| «048-13-SCN-CC» | «048-13-SCS-CC» |
| «en adelante COGEP» tras la primera cita completa | «COGEP» desde el inicio |
| «donde» | «en donde» |
| Separador decimal de los maestros: punto («USD. 698.02») | coma decimal («USD. 1.477,82») |

## E. Fundamentos por tipo (cheat sheet de citas — verificar vigencia)

- **M1/M2:** Const. 75, 76, 168.6, 44, 45, 69.1.5, 83.16 · CDN 27/29/30/31 · CNA 20/26 + Ley Reformatoria Innumerados
  1, 2, 15, 16, 32 · COGEP 30, 31, 93, 94, 332, 333, 169, 164 · CC 349 · CNJ 04-2018 · 048-13-SCN-CC · MIESS-2023-008 ·
  Vodanovic.
- **M4 (incidentes):** igual a M1 + innumerado 8 (rebaja)/9 (aumento) según caso + cálculo de tabla.
- **M5 (extinción):** Innumerados 2, 4 y 32 (147.10) · COGEP 31, 332.3 · Const. 11, 76, 169 · Convención 8.1 · circular
  CNJ 00603-SP-CNJ-2018 · Parra Díaz 2016, Larrea Holguín 1966, Capitant 1981, Albán Escobar.
- **M6:** COFJ 171/233/234 · COGEP 137 · Const. 75/76 · Convención 8 · 012-17-SIN-CC.
- **D1/D2/D3:** COFJ 171/233/234, 19, 27 · Const. 75, 76 (76.7.l), 168, 169, 175 · Convención 8 · COGEP 332, 333, 93,
  94, 241, 242, 244, 164 · CC 110 (causal), 115, 106 · 048-13-SCN-CC + 044-17-SIS-CC + MIESS-2023-008.
- **V1:** Const. 75, 76, 168, 44, 45, 69.1 · Convención 8 · CDN 9 · CNA 123 · COGEP 333, 30, 31.
- **T1:** Const. 6, 167, 175, 178.3 · COFJ 171/233/234 · COGEP 334, 335, 159, 164, 194, 196 · CC 133, 374, 398, 399.
- **A1:** Const. 44, 82, 175, 195 · CNA 255, 259, 309, 336, 342, 423 (+79, 94, 215–219 medidas) · COIP 3, 5.19/21, 38,
  22, 41, 411, 444.3, 453, 580, 585, 586, 587, 594.4 · COFJ 234.4 · García Cavero 2012, Simón 2018, Martínez 2020.

## F. Procedimiento de trabajo del agente (paso a paso)

1. **Recibir los datos** de la usuaria (materia, partes, cédulas, edades, acuerdos, montos, fechas, audiencia, comparecencias).
2. **Localizar el modelo maestro** con el árbol (§B) y abrirlo en `AUTOS_RESOLUTIVOS/`.
3. **Sustituir variables** ({ACTORA}, {DEMANDADO}, {BENEFICIARIO}, {EDAD}, {MONTO}, {MONTO_EN_LETRAS}, {FECHA_DEMANDA},
   {SBU}, {NIVEL}, {PCT}, {SECRETARIA}, …) respetando el esqueleto literal.
4. **Recalcular** el bloque de tabla (nivel/porcentaje/operación) con los ingresos reales y verificar que el acuerdo cumpla
   el mínimo; recalcular los cuadros de fórmula de pago (sumas correctas).
5. **Redactar el RESUMEN** repitiendo lo dispositivo en llano y la **Nota** con la fórmula única vigente.
6. **Pasar la lista de verificación** (§G y §J) y reportar a la usuaria los campos {DATO_FALTANTE} y cualquier contradicción.

## G. Lista de verificación final (10 puntos)

1. ¿Usé el modelo maestro correcto y más reciente (§B/§9.6) sin mezclar bloques de otras familias?
2. ¿La apertura VISTOS lleva la fórmula de la plantilla (asumo/avoco/reintegrada + Acción de Personal 1726-DNTH-2021-JT)?
3. ¿Numeración y puntuación de considerandos según la familia («PRIMERA:…», «PRIMERO:…», «PRIMERO.-» en divorcio)?
4. ¿Los NNA aparecen por nombre y edad, nunca como «menores de edad»?
5. ¿Montos en doble formato y cálculos aritméticos reproducidos y verificados (doble formato solo donde el maestro lo usa)?
6. ¿Sentencia de tablas citada como 048-13-SCN-CC (+ MIESS-2023-008) y no «SCS-CC»?
7. ¿COGEP citado completo la primera vez + «en adelante COGEP»?
8. ¿Cierre y RESUMEN con las grafías LITERALES del maestro de la familia (y sin el typo «REUSMEN»)?
9. ¿Nota final única, con la fórmula vigente y **sin** la palabra «Sentencias»?
10. ¿Ningún dato inventado, ningún marcador {DATO_FALTANTE} sin reportar y ningún párrafo duplicado?

## H. Limitaciones y mantenimiento

- La guía refleja el estado consolidado a 2026; cualquier plantilla nueva que incorpore la usuaria debe analizarse igual
  (datación F3 + rasgos) para actualizar §9.6.
- Casos ambiguos de antigüedad entre documentos equivalentes: consultar a la usuaria, que ofreció resolver manualmente
  cuál variación es la más actual.
- Las tres fuentes borradas (AUTO-000657, 000673, 000760) no afectan los modelos: sus materias están cubiertas por otros
  ejemplares.

## I. Capa de caracterización de casos y precedentes (ampliación F3-A)

Antes del árbol de decisión (§B), el agente debe **caracterizar el expediente** con la ficha de
`CARACTERIZACION/17_GUIA_CARACTERIZACION_EXPEDIENTES.md` y compararlo con la matriz de variantes y
precedentes de la misma carpeta:

1. Variables que distinguen casos por materia: `CARACTERIZACION/11_CATALOGO_VARIABLES.md`.
2. Combinación del caso nueva vs. combinaciones observadas: `CARACTERIZACION/12_MATRIZ_VARIANTES.md`
   (+ `EVIDENCIA/combinaciones_resumen.csv`).
3. Qué modifica cada variable (modelo/bloque/dato/fundamento): `CARACTERIZACION/13_MAPA_EFECTOS.md`.
4. Precedente maestro y de respaldo por variante: `CARACTERIZACION/14_MATRIZ_PRECEDENTES.md`.
5. Cómo decidir equivalencia y componer precedentes parciales cuando no hay coincidencia exacta
   (niveles A–D): `CARACTERIZACION/15_CRITERIOS_COMPARACION.md` y `16_CASOS_SIN_EQUIVALENCIA.md`.

Regla añadida a §A.1: la composición de bloques es **intra-familia** y siempre se parte de UN maestro;
la propuesta debe indicar nivel de equivalencia, maestro usado y bloques incorporados con su fuente.

## J. Formato final del DOCX (Satje) y fidelidad literal al maestro

**Añadido en v1.2 a partir del feedback de la usuaria y de la auditoría del primer lote operativo**
(detalle y evidencia en `FASE4-RAZONAMIENTO/11_LECCIONES_OPERATIVAS_LOTE1_2026-12.md`).

1. **Sin membrete.** El encabezado institucional, la fecha y los datos de la unidad los agrega el
   sistema Satje al momento de cargar el auto: el DOCX entregado inicia directamente en «VISTOS»,
   como los maestros del corpus. Nada de fecha, firma ni línea de secretaría por fuera del texto del
   maestro (la línea «Actúe en esta causa la DRA. …» de divorcio/tutor sí va, porque es parte del
   texto del maestro).
2. **Grafías literales.** El rótulo del RESUMEN y el cierre se copian con la grafía EXACTA del
   maestro utilizado (ver inventario en `FASE4-RAZONAMIENTO/11` §6: FÁCIL/FACIL y
   COMPRENSIÓN/COMPRESIÓN varían por maestro). No se uniforman entre familias ni se «corrigen».
3. **Sin duplicaciones.** Tras sustituir variables, revisar que no queden párrafos repetidos ni dos
   versiones de la misma introducción (error observado en 4 extinciones del lote 2026-12-16). La
   fórmula de apertura del maestro se copia íntegra; no se combina con la de otro maestro salvo
   composición intra-familia declarada en el informe de entrega.
4. **Montos.** Doble formato «(USD. 142.14) CIENTO CUARENTA Y DOS CON 14/100…» solo donde el maestro
   de la familia lo usa; si se añade donde el maestro usa formato simple, declararlo como adaptación.
   Separador decimal de los maestros: punto («USD. 698.02»).
5. **El acta manda sobre el maestro.** Si el acta de la audiencia registra la resolución oral
   (cuotas, fechas, montos, «HÁGASE CONOCER A…»), el borrador debe reflejarla tal cual.
6. **Géneros sin maestro documentado** (p. ej. archivo por inactividad, retiro de demanda): no se
   redacta sin antes preguntar a la jueza cuál es su práctica (nivel D del protocolo `04`). El
   género archivo documentado (A1) usa «I. Antecedentes / II. Análisis Jurídico / III. Decisión» +
   RESUMEN + Nota + cierre «NOTIFÍQUESE y CÚMPLASE».
7. **Nombres completos** de partes, secretaría y testigos — nunca abreviados.
