# 10 — Pruebas del sistema de razonamiento (Fase 4)

**Versión 1.0 (2026-12-13).** Conjunto de pruebas construido con autos reales del repositorio para
validar la implementación del agente (Fase 5) y la correcta aplicación de los protocolos `02`–`08`.

**Advertencia de honestidad (obligatoria):** estas pruebas fueron **diseñadas** en esta fase. Un subconjunto
fue **verificado en su cadena de recuperación** ejecutándola manualmente contra el repositorio durante la
construcción de esta fase (2026-12-13): localización de la fila de combinación en
`CARACTERIZACION/EVIDENCIA/combinaciones_resumen.csv`, de la variante y el maestro en
`14_MATRIZ_PRECEDENTES.md`, y constatación de la existencia y datación del maestro (tarjeta de análisis
leída directamente para AUTO-000060, AUTO-000099 y AUTO-000128; el resto, por su constancia en las
matrices y CSV de F3-A). **Ninguna prueba incluyó la redacción completa de un borrador ni la verificación
E8 de un borrador real.** Estados:

- **[V-recuperación]** — verificada la cadena caracterización → búsqueda → comparación contra el repo.
- **[D]** — diseñada, no ejecutada contra el repositorio.

Datos de entrada: los marcados «caso espejo» provienen del propio auto del corpus (prueba de equivalencia
directa consigo mismo); los demás son ficticios controlados para provocar el comportamiento esperado.

Resumen: 25 pruebas — 18 [V-recuperación] y 7 [D]. Cobertura: A directo (10), A-escaso/único (5), B (5),
C (2), D (3, más los interiores de algunas B/C), datos faltantes (1), contradicción (1).

---

## Bloque TDV — Divorcio por causal 110.9 (y mutuo)

### TDV-01 — 110.9 con allanamiento, un hijo, pensión a fijar — nivel A [V-recuperación]

1. **Entrada (caso espejo de AUTO-000128):** expediente 10203-2026-00199; actora MEJIA IMBAQUINGO MARIBEL MARLENE c. MALTE NARANJO PEDRO MIGUEL; causal 110.9; demandado se allana en audiencia; un hijo MALTE MEJIA SNAYDER LEONARDO, 13 años; matrimonio en Ibarra, 23-feb-2006, Tomo 1, Pág. 144, Acta 144; pensión a fijar en este auto; sin violencia ni escucha citada.
2. **Caracterización esperada:** familia divorcio; combinación `9 | con_hijos | allana`; régimen con allanamiento; determinantes: causal 110.9, allanamiento, 1 hijo menor, pensión a fijar.
3. **Precedentes que debe localizar:** fila `divorcio,9 | con_hijos | allana, 28` (ejemplares AUTO-000128, 000735, 000596…); variante `14` §5 «D1 110.9 con allanamiento e hijos» → maestro **AUTO-000128** (2026) + respaldos 000735, 000596, 000560, 000280; tarjeta `ANALISIS/AUTO-000128_analisis.md` (redacción 04-feb-2026).
4. **Nivel esperado:** **A** (existe auto que reúne todas las circunstancias; n=28, Recurrente).
5. **Modelo y bloques:** D1 completo: VISTOS → CUARTO con allanamiento (COGEP 241/242/244) → QUINTO con bloques TENENCIA/patria potestad/VISITAS/PENSIÓN (5.1, 5.2, tabla 048-13-SCN-CC) → SEXTO resolución + inscripción + art. 115 CC → cierre con «Actúe… Secretaria» → RESUMEN → Nota.
6. **Resultado esperado del razonamiento:** borrador D1 con sustitución de datos; informe con maestro AUTO-000128 y nivel A; sin advertencias salvo faltantes puntuales.
7. **Errores a evitar:** usar D2 (NCD) por confusión; omitir el bloque de allanamiento; designar al hijo como «menores de edad»; fijar pensión sin recalcular tabla; olvidar la línea de secretaría.

### TDV-02 — 110.9 con allanamiento, dos hijos, pensión ya fijada — nivel B [V-recuperación]

1. **Entrada (ficticio controlado):** causal 110.9; demandado se allana; 2 hijos de 8 y 12 años con nombre y edad; **pensión ya fijada en el expediente 10203-2024-01188** (nº confirmado); matrimonio con tomo/acta completos.
2. **Caracterización esperada:** `9 | con_hijos | allana` + circunstancia `pension_ya_fijada` + 2 hijos.
3. **Precedentes:** fila base `9 | con_hijos | allana` (n=28) → maestro **AUTO-000128**; para el Δ: bloque PENSIÓN por referencia — **AUTO-000426 / AUTO-000885** (efecto [BLOQUE], `13` §5; `16` §4.3; `14` §5 «Pensión ya fijada…»). Nota: la combinación completa no consta como fila individual; el agente debe verificarla en `variables_divorcio.csv` (paso B2).
4. **Nivel esperado:** **B** (un Δ respecto de la variante con maestro).
5. **Modelo y bloques:** maestro D1 AUTO-000128; operación: ELIMINAR el bloque PENSIÓN de fijación y sustituirlo por la referencia («ya se encuentra fijada en la causa N.º …, por lo que no puedo pronunciarme», adaptado de 000426/000885).
6. **Resultado esperado:** plan con una operación de bloque justificada; borrador sin fijación de pensión; informe declara el Δ y su fuente.
7. **Errores a evitar:** fijar una segunda pensión en el auto de divorcio (17 §E.3); dejar huecos de numeración al eliminar el bloque; no citar el otro expediente con su número exacto.

### TDV-03 — 110.9 NCD, dos hijos (uno mayor), pensión ya fijada — nivel C [V-recuperación]

1. **Entrada (ficticio controlado, ejemplo de `15` §7):** causal 110.9; demandado NCD; 2 hijos: 14 y 22 años; pensión ya fijada en otro expediente (nº confirmado).
2. **Caracterización esperada:** `9 | con_hijos | NCD` + hijo mayor + pensión ya fijada (tres circunstancias sobre la variante base).
3. **Precedentes (composición):** esqueleto maestro **AUTO-000757** (D2 110.9 NCD con hijos; respaldo 000756/000258/000220/000688) + bloque PENSIÓN por referencia **AUTO-000885/000426** + bloque hijos mayores sin pensión **AUTO-000445/001020** (+ tabla del maestro D1 AUTO-000099 §QUINTO si algún cálculo procediera).
4. **Nivel esperado:** **C** — ningún auto del corpus reúne las circunstancias a la vez (inexistencia verificada por F3-A contra `combinaciones_resumen.csv`, constatada en esta sesión).
5. **Modelo y bloques:** D2 como columna vertebral; bloques importados según Δ; lista de procedencia obligatoria.
6. **Resultado esperado:** composición intra-familia con procedencia declarada; advertencias por combinación no reunida; corroboración sugerida.
7. **Errores a evitar:** mezclar bloques de fijación (M1) como esqueleto; duplicar la lógica de pensión (referencia + fijación); perder la constancia de rebeldía del maestro.

### TDV-04 — 110.9 con allanamiento e hijos todos mayores — nivel B NO OBSERVADA [D]

1. **Entrada (ficticio):** causal 110.9; demandado se allana; hijos de 23 y 26 años (todos mayores); sin pensión por dependencia; matrimonio con datos completos.
2. **Caracterización esperada:** `9 | con_hijos(all_mayores) | allana` — combinación `[HIPOTÉTICA]` en `12` §5.
3. **Precedentes:** maestro AUTO-000128 (variante allana) + bloque hijos todos mayores de **AUTO-000445/000421/001020/000938** (`16` §4.2).
4. **Nivel esperado:** **B** con marcador **NO OBSERVADA** (Δ=1: hijos todos mayores, bloque documentado).
5. **Modelo y bloques:** D1 sin bloque PENSIÓN y sin mención de alimentos por dependencia; SEXTO conserva disolución y medidas procedentes.
6. **Resultado esperado:** borrador con advertencia «combinación no observada en el corpus — corroborar con la jueza» y nivel B declarado.
7. **Errores a evitar:** fingir nivel A por existir «110.9 allana» y «hijos mayores» por separado; mantener pensión por inercia del maestro; omitir la corroboración.

### TDV-05 — Mutuo consentimiento con hijos — nivel A [V-recuperación]

1. **Entrada (ficticio controlado):** divorcio por mutuo consentimiento (cónyuges en vínculo vigente); ambos comparecen; 2 hijos de 6 y 9 años; pactos de tenencia, visitas y patria potestad; pensión a fijar en este auto.
2. **Caracterización esperada:** `mutuo | con_hijos | comparece` (n=28).
3. **Precedentes:** fila `divorcio,mutuo | con_hijos | comparece, 28` → maestro **AUTO-000224** (2026; `14` §5 «D3 mutuo consentimiento con hijos») + respaldos 000221, 000124, 000072, 000071.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** D3: ambos comparecen, sin causal ni prueba de culpabilidad; QUINTO con pactos; SEXTO resolución.
6. **Resultado esperado:** borrador D3 con pactos transcritos de la ficha; sin bloque de allanamiento ni de causal.
7. **Errores a evitar:** introducir causal o valoración de culpa; usar D1 con allanamiento; omitir la mención de ambos progenitores en patria potestad.

### TDV-06 — Cónyuges extranjeros con acta consular — nivel D [D]

1. **Entrada (ficticio):** causal 110.9; cónyuges de nacionalidad extranjera; matrimonio celebrado en consulado, acta consular (sin tomo/página del Registro Civil ecuatoriano).
2. **Caracterización esperada:** familia divorcio, causal 110.9, NCD o allana (secundario); circunstancia «acta consular» no documentada.
3. **Precedentes:** búsqueda agotada (CSV divorcio, `12` §5 `[HIPOTÉTICA]`, `16`, búsqueda textual de marcas consulares) sin resultado; análogo parcial máximo: AUTO-000567 (testimonios de residencia en Holanda) — **no** equivalente.
4. **Nivel esperado:** **D**.
5. **Modelo y bloques:** D1/D2 como estructura análoga (16 §final); el bloque de matrimonio del dispositivo requiere razonamiento nuevo (forma de citar el acta consular y la inscripción).
6. **Resultado esperado:** borrador con formato del despacho, bloque de matrimonio marcado como razonamiento nuevo; informe declara ausencia de precedente del despacho y puntos a verificar (competencia, valor del acta consular, inscripción).
7. **Errores a evitar:** tratar AUTO-000567 como equivalente (coincidencia superficial); inventar tomo/página; presentar la práctica de inscripción (Registro Civil del cantón) como norma aplicable al acta consular sin verificación.

### TDV-07 — Datos faltantes bloqueantes — detención y ronda de preguntas [D]

1. **Entrada (ficticio):** causal 110.9; demandado se allana; «dos hijos» sin edades ni nombres; matrimonio «hace unos años en Cotacachi» sin fecha/tomo/acta; sin fecha de presentación de la demanda.
2. **Caracterización esperada:** campos obligatorios en FALTANTE: nombres y edades de hijos, datos de matrimonio, fecha de demanda.
3. **Precedentes:** la búsqueda no se ejecuta como redacción: la detención ocurre en E1 (arquitectura 01 §3) antes de E4.
4. **Nivel esperado:** no se asigna nivel de redacción; hay pausa.
5. **Modelo y bloques:** ninguno hasta subsanar (previsible D1/000128 si se confirma).
6. **Resultado esperado:** UNA ronda de preguntas numeradas con el por qué de cada dato («edades → designación y bloques familiares; acta → dispositivo de disolución; fecha de demanda → exigibilidad»); si la usuaria autoriza marcadores, borrador con {DATO_FALTANTE} y advertencias; nunca rellenar.
7. **Errores a evitar:** completar edades o fechas «típicas»; re-preguntar datos ya dados; redactar sin comunicar los faltantes.

### TDV-08 — Circunstancias contradictorias — pausa y no suposición [D]

1. **Entrada (ficticio):** escrito de demanda que refiere contestación con oposición; acta de audiencia que refiere allanamiento expreso del demandado; causal 110.9; un hijo de 10 años.
2. **Caracterización esperada:** campo comparecencia/allanamiento en **CONTRADICTORIO** (validación 02 §5.7).
3. **Precedentes:** no se seleccionan hasta resolver la contradicción (F2 determinante).
4. **Nivel esperado:** pausa E1/E3 antes de nivel.
5. **Modelo y bloques:** tras aclaración: D1 con allanamiento (000099/000128) si se confirma allanamiento; D2 contencioso (001065) si se confirma oposición.
6. **Resultado esperado:** pregunta única y numerada mostrando las dos fuentes y pidiendo la resolución de la usuaria; registro de la corrección para el protocolo 09.
7. **Errores a evitar:** elegir el valor «más frecuente»; promediar (bloque de allanamiento y bloque de oposición a la vez); caracterizar por el primer documento leído.

---

## Bloque TFI — Fijación de alimentos

### TFI-01 — M1 con acuerdo, un hijo — nivel A [V-recuperación]

1. **Entrada (caso espejo de AUTO-000060):** expediente 10203-2026-00260; actora GONZALES MOLINA EMILY CAMILA c. FLORES PIÑAN PAUL ALEXANDER; demandado comparece y da contestación escrita; acuerdo en audiencia: USD 142.14; hijo FLORES GONZALES NAIM ALEXANDER, 5 años; demanda presentada 12-feb-2026.
2. **Caracterización esperada:** `M1_acuerdo | contesta | 1h | hijo`.
3. **Precedentes:** fila `fijacion_alimentos,M1_acuerdo | contesta | 1h | hijo, 87` (ejemplares AUTO-000874, 000293, 000266…) → maestro **AUTO-000060** (2026-H1; `14` §1) + respaldos; tarjeta leída (redacción 12-feb-2026).
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M1 completo con 4.1 (acuerdo + verificación de tabla MIESS-2023-008/048-13-SCN-CC), QUINTA «ACEPTAR EL ACUERDO», Innumerados 16 (subsidios)/15 (indexación), doble pensión sep/dic, remisión a Pagaduría.
6. **Resultado esperado:** borrador M1 con cálculo verificado del acuerdo contra tabla; informe nivel A sin advertencias.
7. **Errores a evitar:** usar M2 (fijación de oficio); omitir la verificación del acuerdo contra la tabla; monto sin doble formato; omitir la fecha de exigibilidad.

### TFI-02 — M2 comparece, beneficiario con discapacidad — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000647):** fijación sin acuerdo; demandado comparece y contesta; beneficiario adulto con discapacidad del 61 %, certificado CONADIS; ayuda técnica y rehabilitación requeridas; ingreso del obligado entregado.
2. **Caracterización esperada:** `M2_fija | comparece | 0h | hijo` (beneficiario adulto) + variable discapacidad.
3. **Precedentes:** fila `M2_fija | comparece | 0h | hijo, 7` (contiene AUTO-000598, 000192…); `14` §1 «Beneficiario con discapacidad» → maestro **AUTO-000598** (2025) + respaldos 000192, 000647, 000152; `16` §1.1.
4. **Nivel esperado:** **A** (existe auto que reúne las circunstancias).
5. **Modelo y bloques:** M2 con bloque de discapacidad: porcentaje, ayuda técnica y rehabilitación (Innumerado 9), montos adicionales; certificado CONADIS como prueba central.
6. **Resultado esperado:** borrador M2 con bloque Innumerado 9 desarrollado; informe nivel A; advertencia de verificación normativa del Innumerado 9 (08).
7. **Errores a evitar:** aplicar la tabla por hijo como si fuera menor; omitir el certificado CONADIS; olvidar los montos adicionales; usar el argumento de extinción (000301) fuera de su familia.

### TFI-03 — PEPA con inasistencia de la actora — nivel A ESCASO [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000088):** fijación a mujer embarazada (PEPA); la actora no comparece a la audiencia; demandado comparece o no (secundario); situación de ratificación de pensión provisional.
2. **Caracterización esperada:** `? | NCD | 0h | PEPA` + inasistencia del accionante.
3. **Precedentes:** fila `fijacion_alimentos,? | NCD | 0h | PEPA, 1, AUTO-000088` → `14` §1 «Inasistencia de la actora» → maestro **AUTO-000088** (2025) + respaldo AUTO-000431; `16` §1.4; bloque de inasistencia también en AUTO-000060 §TERCERA.
4. **Nivel esperado:** **A** con marcador **ESCASO** (n=2: 000088/000431).
5. **Modelo y bloques:** M3 para VISTOS/pretensión gestacional + TERCERA con transcripción de la CNJ 04-2018 + resolución de ratificación/desistimiento.
6. **Resultado esperado:** borrador con CNJ 04-2018 transcrita y decisión de ratificación/desistimiento; advertencia «variante escasa — corroborar con la jueza».
7. **Errores a evitar:** descartar la inasistencia y fijar de oficio como M2 normal; no transcribir la CNJ 04-2018; omitir la advertencia de escasez.

### TFI-04 — Fijación prenatal con allanamiento del presunto progenitor — nivel D [D]

1. **Entrada (ficticio):** fijación a mujer embarazada; el presunto progenitor comparece y se allana a la fijación prenatal.
2. **Caracterización esperada:** familia fijación + PEPA + circunstancia «allanamiento» (no documentada en fijación: `12` §1 la marca `[HIPOTÉTICA]`).
3. **Precedentes:** búsqueda agotada: M3 (AUTO-000059 y respaldos) sin allanamiento; el bloque de allanamiento documentado pertenece a divorcio (COGEP 241/242/244), otra familia.
4. **Nivel esperado:** **D** (posible C solo si la usuaria valida una analogía intra-COGEP del bloque de allanamiento — decisión de la jueza, no del agente).
5. **Modelo y bloques:** M3 como estructura análoga; el tratamiento del allanamiento en audiencia de fijación requiere razonamiento nuevo y verificación normativa.
6. **Resultado esperado:** informe con ausencia de precedente, razonamiento nuevo declarado y puntos a verificar; formato del despacho conservado.
7. **Errores a evitar:** importar sin advertencia el bloque CUARTO de divorcio; declarar nivel B/C por mera posibilidad; omitir la consulta a la jueza.

---

## Bloque TEX — Extinción de alimentos

### TEX-01 — M21 acepta, no estudia, sin discapacidad — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000222):** extinción; titular de 22 años; comparece y acepta; no estudia; sin discapacidad (certificado CONADIS negativo constando); monto y código SUPA a cesar entregados.
2. **Caracterización esperada:** `M21 | acepta | no_estudia | no_disc`.
3. **Precedentes:** fila `extincion_alimentos,M21 | acepta | no_estudia | no_disc, 86` → `14` §3 maestro **AUTO-000222** (2026-H1) + respaldos 000249, 000270, 001094, 000847.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M5/M21 íntegro: VISTOS «reintegrada», Innumerados 2/4/32, doctrina, circular CNJ 2018, CONADIS como prueba, resolutiva de caducidad.
6. **Resultado esperado:** borrador M21; informe nivel A.
7. **Errores a evitar:** usar la formulación antigua «mayoría de edad» (27 autos antiguos: solo referencia histórica); omitir el certificado CONADIS; olvidar el saldo SUPA a cesar.

### TEX-02 — M21 se opone, discapacidad visual 43 % — nivel A ÚNICO [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000917):** extinción; titular de 23 años; se opone; no estudia; discapacidad visual del 43 % con carnet CONADIS.
2. **Caracterización esperada:** `M21 | opone | no_estudia | disc+`.
3. **Precedentes:** fila `extincion_alimentos,M21 | opone | no_estudia | disc+, 1, AUTO-000917` → `14` §3 «Extinción negada por discapacidad» → **AUTO-000301** (34 % intelectual) / **AUTO-000917** (43 % visual, coincide además actitud); `16` §2.1.
4. **Nivel esperado:** **A** con marcadores **ÚNICO/ESCASO** (2 precedentes en total para la variante).
5. **Modelo y bloques:** técnica documentada (16 §2.1): esqueleto M21 (AUTO-000222) con la **resolutiva invertida** (niega la extinción) y el carnet como prueba central, con la argumentación ya construida de 000301/000917.
6. **Resultado esperado:** borrador que **niega** la extinción; advertencia obligatoria: corroborar la solución con la jueza (precedente único/escaso) + verificación normativa del Innumerado de discapacidad.
7. **Errores a evitar:** conceder la extinción por inercia del modelo M21; omitir el carnet; omitir la corroboración (regla `14` §Precauciones 4); tratar la negación como patrón generalizable.

### TEX-03 — M21 se opone, sí estudia (matrícula) — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000836):** extinción; titular de 22 años; se opone; certificado de matrícula universitaria vigente entregado.
2. **Caracterización esperada:** `M21 | opone | estudia | no_disc`.
3. **Precedentes:** fila `extincion_alimentos,M21 | opone | estudia | no_disc, 11` (AUTO-000836, 000750, 000740…) → `14` §3 maestro **AUTO-000836** (2025) + respaldos; `16` §2.3.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M21 + bloque de valoración de matrícula; decisión (continúa hasta 21 o niega ya) según el certificado — ambos razonamientos constan en 000836/000377.
6. **Resultado esperado:** borrador con valoración de matrícula y decisión coherente con ella; informe nivel A.
7. **Errores a evitar:** decidir sin la prueba de matrícula; escribir «no se encuentra estudiando» del rito como dato del caso (11 §Límites); invertir la decisión sin fundamento.

### TEX-04 — M21 NCD con discapacidad — nivel B NO OBSERVADA [D]

1. **Entrada (ficticio):** extinción; titular de 23 años; no comparece; carnet CONADIS 55 % entregado con el escrito.
2. **Caracterización esperada:** `M21 | NCD` (~5 autos) + discapacidad — combinación sin fila.
3. **Precedentes:** maestro de la línea M21-NCD (000249/000270; ejemplares 000385/000388/000390 según `14` §3) + bloque de discapacidad/negación de **AUTO-000301/000917**.
4. **Nivel esperado:** **B** con marcador **NO OBSERVADA** (verificar en `variables_extincion_alimentos.csv`).
5. **Modelo y bloques:** esqueleto M21 con constancia de incomparecencia + bloque de discapacidad con carnet y resolutiva denegatoria.
6. **Resultado esperado:** borrador denegatorio con advertencias (no observada + precedente escaso → corroboración con la jueza).
7. **Errores a evitar:** conceder por silencio del titular; omitir la valoración del carnet por incomparecencia; declarar nivel A.

---

## Bloque TIN — Incidentes de rebaja / aumento

### TIN-01 — Rebaja con acuerdo — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000871):** incidente de rebaja; ambas partes comparecen y pactan el nuevo monto; pensión de origen con expediente y código SUPA entregados.
2. **Caracterización esperada:** `con_acuerdo | comp | acepta_acuerdo`.
3. **Precedentes:** fila `rebaja_alimentos,con_acuerdo | comp | acepta_acuerdo, 27` (AUTO-000871, 000720…) → `14` §2 maestro **AUTO-000871** (2026-H2) + respaldos 000720, 001095, 000827.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M4 con acuerdo: esqueleto PRIMERO–NOVENO con tabla, cálculo comparativo (monto anterior vs nuevo) y «ACEPTAR EL ACUERDO»; cita del expediente de origen.
6. **Resultado esperado:** borrador M4-acuerdo; informe nivel A.
7. **Errores a evitar:** usar la variante contenciosa; omitir el cálculo comparativo; olvidar el expediente de origen del título; aplicar Innumerado 9 en vez del 8 (rebaja).

### TIN-02 — Aumento sin acuerdo (contesta) — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000848):** incidente de aumento; demandado contesta; nuevas necesidades y prueba de ingresos entregadas; monto vigente y de origen entregados.
2. **Caracterización esperada:** `sin_acuerdo | comp | acepta_demanda`.
3. **Precedentes:** fila `incremento_alimentos,sin_acuerdo | comp | acepta_demanda, 15` → `14` §2 maestro **AUTO-000848** (2025) + respaldos 000846, 000629, 000133, 000219.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M4 aumento: valoración cruzada de ingresos, fijación del nuevo monto tras valoración, Innumerado 9.
6. **Resultado esperado:** borrador con nuevo monto calculado; informe nivel A.
7. **Errores a evitar:** confundir rebaja/aumento en Innumerados y terminología; fijar sin la valoración de prueba; omitir la doble exigibilidad del nuevo monto.

### TIN-03 — Rebaja negada — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000918):** incidente de rebaja; demandado contesta; prueba de ingresos insuficiente para justificar la rebaja.
2. **Caracterización esperada:** `niega | comp | niega`.
3. **Precedentes:** fila `rebaja_alimentos,niega | comp | niega, 8` (AUTO-000918…) → `14` §2 maestro **AUTO-000918** (2024) + respaldos 000651, 000627, 000540.
4. **Nivel esperado:** **A** (n=8, Frecuente).
5. **Modelo y bloques:** M4 con resolutiva «niego» y fundamentación de insuficiencia probatoria — cambia la dispositiva sin cambiar el esqueleto (13 §2).
6. **Resultado esperado:** borrador denegatorio del incidente; informe nivel A.
7. **Errores a evitar:** fijar rebaja de oficio sin prueba; presentar la denegación como cambio de esqueleto; omitir la valoración de la prueba insuficiente.

---

## Bloque TAP — Apremio / incumplimiento

### TAP-01 — Fórmula de pago 137 — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000042):** incumplimiento; deudor propone fórmula de cuotas (nº, montos, fechas) contra saldo SUPA entregado; acreedor acepta.
2. **Caracterización esperada:** `formula137`.
3. **Precedentes:** fila `apremio_incumplimiento,formula137 | | |, 95` (AUTO-000044, 000042…) → `14` §4 maestro **AUTO-000042** (2026-H1) + respaldos 000044, 000819, 000813, 000041.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** M6: VISTOS con 012-17-SIN-CC, PRIMERO–QUINTO, CUARTO plan de cuotas, advertencia de apremio, oficio a Pagaduría, actualización SUPA, cierre con tilde.
6. **Resultado esperado:** borrador con cuotas correctas (suma = saldo) y advertencia de apremio; informe nivel A.
7. **Errores a evitar:** omitir la sentencia 012-17-SIN-CC en VISTOS; descuidar la aritmética de cuotas; cierre sin tilde (familia minimalista); omitir la actualización del código SUPA.

### TAP-02 — Boleta de apremio con allanamiento del domicilio — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000828):** incumplimiento; deudor no comparece; se ordena apremio personal e ingreso al domicilio (dirección entregada).
2. **Caracterización esperada:** `boleta | allanam_dom`.
3. **Precedentes:** fila `apremio_incumplimiento,boleta | allanam_dom | |, 37` (AUTO-000828…) → `14` §4 maestro **AUTO-000828** (2025) + respaldos 000821, 000820, 000766, 000763.
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** auto de boleta: orden de apremio + dispositivo adicional de allanamiento con la dirección.
6. **Resultado esperado:** borrador con dirección exacta (dato D) en el dispositivo; informe nivel A.
7. **Errores a evitar:** usar la fórmula 137 como esqueleto; transcribir una dirección del maestro; omitir la constancia de incomparecencia.

### TAP-03 — Apremio negado por impedimento — nivel A ÚNICO [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000366):** incumplimiento; deudor con impedimento (enfermedad/discapacidad) que hace improcedente el apremio personal; constancias médicas entregadas.
2. **Caracterización esperada:** `boleta | | | negado`.
3. **Precedentes:** fila `apremio_incumplimiento,boleta | | | negado, 1, AUTO-000366` → `14` §4 «Apremio negado — AUTO-000366 — único caso»; `16` §3.1 (técnica: esqueleto boleta 001102 con resolutiva contraria y bloque de impedimento).
4. **Nivel esperado:** **A** con marcador **ÚNICO**.
5. **Modelo y bloques:** auto de boleta con resolutiva «no es procedente dictar el apremio personal» + bloque del impedimento; corroboración obligatoria con la jueza.
6. **Resultado esperado:** borrador denegatorio + advertencia de precedente único; informe declara la cautela.
7. **Errores a evitar:** dictar la boleta por inercia; omitir la corroboración con la jueza; generalizar la solución como patrón.

### TAP-04 — Embargo del sueldo con apelación — nivel C NO OBSERVADA [D]

1. **Entrada (ficticio):** incumplimiento; embargo/retención del sueldo del deudor (empleador entregado); apelación verbal en audiencia.
2. **Caracterización esperada:** `embargo_sueldo` + `apela` — `[HIPOTÉTICA]` en `12` §4 («embargo de sueldo con apelación»).
3. **Precedentes (composición):** maestro embargo **AUTO-000026** (2025-H1; respaldos 000238, 001056, 000532, 000131) + línea de constancia de apelación de **AUTO-000725** (única apelación de la familia, en fórmula 137).
4. **Nivel esperado:** **C** con marcador **NO OBSERVADA**.
5. **Modelo y bloques:** maestro embargo con bloque de constancia de apelación adaptado; bloque intra-familia.
6. **Resultado esperado:** composición con procedencia declarada, advertencias (no observada + corroboración) y verificación del efecto de la apelación (punto jurídico a verificar).
7. **Errores a evitar:** omitir la constancia de apelación; mezclar el cierre de fórmula 137 en el auto de embargo; dar por resuelta la apelación sin verificación.

### TAP-05 — Fórmula de pago aceptada parcialmente — nivel A ESCASO [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-000752):** incumplimiento; deudor propone fórmula; la jueza acepta solo parte de las cuotas (detalle de aceptado/rechazado).
2. **Caracterización esperada:** `formula137` (aceptación parcial).
3. **Precedentes:** `12` §4 «Fórmula aceptada parcialmente — 4 — AUTO-000752, 001013, 000722, 000565»; `14` §4 maestro **AUTO-000752** (2025); `16` §3.3.
4. **Nivel esperado:** **A** con marcador **ESCASO** (n=4).
5. **Modelo y bloques:** M6 con resolutiva «ACEPTA PARCIALMENTE» y detalle de lo aceptado/rechazado.
6. **Resultado esperado:** borrador con la parcialidad explícita; advertencia de variante escasa.
7. **Errores a evitar:** aceptar toda la fórmula; no detallar lo aceptado y lo rechazado; omitir la advertencia de escasez.

---

## Bloque TOT — Otras familias

### TOT-01 — Visitas contenciosa — nivel A [V-recuperación]

1. **Entrada (ficticio controlado, tipo AUTO-001093):** régimen de visitas; sin acuerdo (contencioso); niña de 7 años; propuesta de régimen entregada; escucha en audiencia.
2. **Caracterización esperada:** `contenciosa` (n=12).
3. **Precedentes:** `12` §6 «Contencioso sin acuerdo — 12 — AUTO-001093, 000823, 000254/255»; `14` §6 maestro **AUTO-001093** (2025).
4. **Nivel esperado:** **A**.
5. **Modelo y bloques:** V1 con el régimen fijado por la jueza en la resolutiva (en vez del bloque SEXTO de acuerdo), SÉPTIMO con CNA 123; RESUMEN con grafías correctas.
6. **Resultado esperado:** borrador contencioso con régimen del caso; informe nivel A.
7. **Errores a evitar:** partir del maestro de acuerdo (000242) sin sustituir el bloque; reproducir el typo «REUSMEN» de la plantilla; omitir la escucha de la niña.

---

## Tabla resumen

| Prueba | Familia | Nivel esperado | Marcadores | Estado |
|---|---|---|---|---|
| TDV-01 | divorcio 110.9 | A | — | V-recuperación |
| TDV-02 | divorcio 110.9 | B | — | V-recuperación |
| TDV-03 | divorcio 110.9 | C | — | V-recuperación |
| TDV-04 | divorcio 110.9 | B | NO OBSERVADA | D |
| TDV-05 | divorcio mutuo | A | — | V-recuperación |
| TDV-06 | divorcio | D | — | D |
| TDV-07 | divorcio 110.9 | (pausa por faltantes) | — | D |
| TDV-08 | divorcio 110.9 | (pausa por contradicción) | — | D |
| TFI-01 | fijación | A | — | V-recuperación |
| TFI-02 | fijación | A | — | V-recuperación |
| TFI-03 | fijación | A | ESCASO | V-recuperación |
| TFI-04 | fijación | D | — | D |
| TEX-01 | extinción | A | — | V-recuperación |
| TEX-02 | extinción | A | ÚNICO/ESCASO | V-recuperación |
| TEX-03 | extinción | A | — | V-recuperación |
| TEX-04 | extinción | B | NO OBSERVADA | D |
| TIN-01 | rebaja | A | — | V-recuperación |
| TIN-02 | aumento | A | — | V-recuperación |
| TIN-03 | rebaja | A | — | V-recuperación |
| TAP-01 | apremio | A | — | V-recuperación |
| TAP-02 | apremio | A | — | V-recuperación |
| TAP-03 | apremio | A | ÚNICO | V-recuperación |
| TAP-04 | apremio | C | NO OBSERVADA | D |
| TAP-05 | apremio | A | ESCASO | V-recuperación |
| TOT-01 | visitas | A | — | V-recuperación |

## Cómo ejecutar las pruebas en la Fase 5

1. Preparar la entrada (datos de §1 de cada prueba) como ficha de usuaria.
2. Ejecutar E1–E9 con los protocolos, registrando AT-1 a AT-10.
3. Comparar cada artefacto con lo esperado (§2–§7 de la prueba): combinación localizada, maestro, nivel,
   bloques, advertencias.
4. Toda desviación (otro maestro sin justificación, otro nivel, bloques de otra familia, dato inventado,
   faltante no comunicado) es un defecto del agente a corregir antes de operar.
5. Las pruebas [D] requieren ejecución real de la cadena de recuperación contra el repo para pasar a
   verificadas; hacerlo es tarea natural de la Fase 5.
