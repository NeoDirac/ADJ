# 11 — Catálogo de variables por materia y procedimiento (F3-A)

**Versión 1.0 (2026-12-13).** Ampliación de la Fase 3: variables que distinguen un caso de otro,
derivadas del texto real de los 1.099 autos (`AUTOS_RESOLUTIVOS/`), no de listas genéricas.
Evidencia trazable: `EVIDENCIA/variables_*.csv` (una fila por auto, seis archivos por familia operativa) y
`EVIDENCIA/combinaciones_resumen.csv` (frecuencia de cada combinación observada).

Convenciones: «n=X» = autos en que la variable fue detectada en el texto (detección por patrones,
verificada contra muestras leídas; los límites del detector se listan al final). Las marcas `[REDACCIÓN]`
se usan igual que en el resto de la Fase 3. Este catálogo describe **circunstancias del caso**; las
características de redacción de cada plantilla están en `05`–`07` y `09`, y no se repiten aquí.

---

## 1. Fijación de pensión alimenticia (279 autos; modelos M1/M2/M3 de `05` §1)

| Variable | Qué caracteriza | Marca textual de detección | n | Fuente documental (ejemplos) |
|---|---|---|---:|---|
| Acuerdo en audiencia | M1 vs M2 (selección de modelo) | tipo resolutivo «ACEPTAR EL ACUERDO» (columna `tipo_resolucion_f2`) vs «fijar» | 154 / 107 | M1: AUTO-000060, AUTO-000874, AUTO-000266 (2026); M2: AUTO-000089, AUTO-000856, AUTO-000259 |
| Comparecencia del demandado | Contesta / comparece sin escribir / NCD | «dando contestación a la demanda» · «No comparece por lo que se aplica…» · fórmula de rebeldía | 132 contesta · 52 NCD | NCD: AUTO-000856, AUTO-000259, AUTO-000268 |
| Beneficiario = hijo menor | El caso prototípico (tabla por hijo) | «su hijo {N}, de {edad} años de edad» | 151 (<18 detectada) | AUTO-000060, AUTO-000874 |
| Nº de hijos | Nº de beneficiarios y de cálculos de tabla | «procrearon DOS/TRES hijos» · edades «de 15 y 18 años» | 1: 150 · 2: 51 · 3: 7 | 3: AUTO-000146, 000528, 000962, 001091 |
| Beneficiario = mujer embarazada / PEPA | Modelo M3: fija prenatal, presunción de paternidad | «en su condición de mujer embarazada» · «controversia que por Alimentos con presunción de paternidad» | 45 (3 M1 · 40 M2) | AUTO-000059 (2026), AUTO-000791, AUTO-000122 |
| Beneficiario = cónyuge (congruos) | Fijación entre cónyuges, no por tabla de hijo | «congruos» · pretensión a favor del cónyuge | 5 | AUTO-000416, AUTO-000417, AUTO-001019, AUTO-000456 |
| Beneficiario mayor de edad que estudia | Pensión a hijo 18–21/estudiante | «se encuentra estudiando» · «matriculada en» | 5 | AUTO-000359, AUTO-000372, AUTO-000849, AUTO-000065 |
| Beneficiario con discapacidad | Pensión con ayuda técnica/rehabilitación (Innumerado 9) | «porcentaje de discapacidad» · «ayuda técnica» | 5 | AUTO-000598, AUTO-000192, AUTO-000647, AUTO-000152 |
| Inasistencia de la actora | Ratifica pensión provisional (CNJ 04-2018) | «quien presentó la demanda… no comparece» | 2 | AUTO-000088 (PEPA), AUTO-000431 |
| Apelación en audiencia | Constancia de apelación oral | «presenta apelación de manera verbal» | 6 | AUTO-000047, AUTO-000089, AUTO-000647, AUTO-000968 |
| Pensión ya fijada en otro expediente | No vuelve a fijar en este proceso | «ya se encuentra fijada… en la causa…» | 2 | AUTO-000221, AUTO-001045 |
| Existencia de alimentos provisionales | Ratificación de pensiones provisorias | «pensión provisional» + CNJ 04-2018 | 139 (mención) | AUTO-000060 §TERCERA |
| Monto acordado / de oficio | Dato numérico (doble formato) | «(USD. {monto}) {letras}» | — | Todos los M1/M2 con monto |

Efectos estándar presentes en casi toda la familia (no son variables de caso, sino de plantilla):
SUPA (271), indexación (229), doble pensión septiembre/diciembre (183), tabla 048-13-SCN-CC (221).

## 2. Incidentes de rebaja (62) y aumento (48) (M4 de `05` §2)

| Variable | Qué distingue | n | Fuente documental |
|---|---|---:|---|
| Acuerdo de las partes | Rebaja/aumento pactado vs controvertido | 27 (rebaja) · 28 (aumento) | AUTO-000871, AUTO-000720 (2026); AUTO-000287, AUTO-000230 |
| Rebaja/aumento sin acuerdo (contencioso) | Fijación de oficio del nuevo monto | 20 rebaja · 17 aumento | AUTO-000102, AUTO-000271, AUTO-000226 (2026) |
| NCD del demandado | Rebaja concedida en rebeldía | 11 rebaja · 5 aumento | AUTO-000102, AUTO-000271, AUTO-000251 |
| Incidente desestimado (niega) | No se rebaja (prueba insuficiente) | 8 | AUTO-000918, AUTO-000651, AUTO-000627, AUTO-000540 |
| Archivo del incidente | Abandono / desistimiento del incidente | 3 | AUTO-000798, AUTO-000693, AUTO-000630 |
| Beneficiario del título preexistente | La pensión anterior viene de otro expediente (código SUPA) | 48/62 citan SUPA | AUTO-000871 §PRIMERA |

## 3. Extinción / caducidad (128) (M5 de `05` §3)

| Variable | Qué distingue | n | Fuente documental |
|---|---|---:|---|
| Beneficiario >21 sin discapacidad ni estudios (M21) | Caso prototípico: caducidad aceptada | 101 | AUTO-000222 (2026), AUTO-000249, AUTO-000270, AUTO-001094, AUTO-000847 |
| Formulación antigua «mayoría de edad» (M18 histórico) | Autos anteriores sin la cifra «21» | 27 | AUTO-000068, AUTO-000864, AUTO-000793 |
| Actitud del beneficiario | Compara y acepta / se opone / no comparece | 91 acepta · 13 opone · ~6 NCD | opone: AUTO-000836, AUTO-000750, AUTO-000740, AUTO-000609 |
| Beneficiario estudia (>21 con estudios) | M5-variante «sí estudia»: se niega o difiere la extinción según matrícula | 14 | AUTO-000377, AUTO-000836, AUTO-000750, AUTO-000390 |
| Beneficiario con discapacidad registrada | M5-variante «niego extinción» | 2 (documentadas por lectura) | AUTO-000301 (34 % intelectual), AUTO-000917 (43 % visual) |
| Fallecimiento del titular u obligado | Extinción por imposibilidad del sujeto | 6 | AUTO-000400, AUTO-000562, AUTO-000380, AUTO-000393, AUTO-000373, AUTO-000381 |
| Certificado CONADIS como prueba | Acreditación de (no) discapacidad | 101 (mención del certificado) | AUTO-000222 §II |

## 4. Incumplimiento → apremio / fórmula 137 (207) (M6 de `05` §4)

| Variable | Qué distingue | n | Fuente documental |
|---|---|---:|---|
| Fórmula de pago aceptada (art. 137) | Deudor asiste y propone cuotas; auto la acepta | 100 | AUTO-000042, AUTO-000044 (2026), AUTO-000819, AUTO-000813 |
| Boleta de apremio personal directo | Cumplimiento por coerción | 92 | AUTO-001102, AUTO-000855, AUTO-000854, AUTO-000834 |
| Orden de allanamiento del domicilio | Boleta + ingreso al domicilio para aprehender | 37 | AUTO-000828, AUTO-000821, AUTO-000820, AUTO-000766 |
| Embargo del sueldo | Medida económica en vez de prisión | 6 | AUTO-000026, AUTO-000238, AUTO-001056, AUTO-000532, AUTO-000131 |
| Apremio negado | Deudor con impedimento (discapacidad/enfermedad) | 1 | AUTO-000366 |
| Apelación en audiencia | Constancia de apelación | 1 | AUTO-000725 |
| NCD del deudor | No asiste a la audiencia de apremio | ~100 (mención «no ha comparecido») | boletas sin fórmula |
| Cuotas y saldo SUPA | Datos del plan de pago | 96 «cuotas» | AUTO-000042 §CUARTO |

## 5. Divorcio (152: 113 por causal · 39 mutuo consentimiento) (`06`)

| Variable | Qué distingue | n | Fuente documental |
|---|---|---:|---|
| Causal 110.9 (abandono del hogar) | Dominante del corpus | 74 | AUTO-000128 (2026), AUTO-000735, AUTO-000596, AUTO-000560 |
| Causal 110.3 (falta de armonía) | Menos frecuente | 7 | AUTO-000099 (2026), AUTO-000278, AUTO-000017 |
| Causales acumuladas 3+9 | Doble invocación (grupo 2016) | 8 | AUTO-000445, AUTO-000439, AUTO-000426, AUTO-000425 |
| Mutuo consentimiento | Procedimiento distinto (ambos comparecen) | 39 | AUTO-000224, AUTO-000221, AUTO-000124, AUTO-000072 (2026) |
| NCD del demandado | Divorcio en rebeldía | 60 | AUTO-000756, AUTO-000258, AUTO-000220, AUTO-000757 |
| Allanamiento | Bloque CUARTO con COGEP 241/242/244 | 34 | AUTO-000128, AUTO-000735, AUTO-000596, AUTO-000099 |
| Contestación / oposición | Divorcio controvertido sin allanarse | 12 contestan | AUTO-001065, AUTO-000743 |
| Existencia de hijos | Bloques QUINTO de tenencia/visitas/pensión | ~87 con nº detectado (1: 31 · 2: 29 · 3+: 31) | AUTO-000099 (DOS HIJOS, 15 y 18), AUTO-000560 (tres hijos) |
| Hijos todos mayores de edad | Sin pensión; sólo vínculo y medidas | 20 | AUTO-000445, AUTO-000120, AUTO-000421, AUTO-001020 |
| Sin hijos | Forma D2 sin bloques familiares | 14 | AUTO-001066, AUTO-000984, AUTO-000920 |
| Nº de hijos: 1 / 2 / 3+ | Datos y cálculos de tabla | 1: 31 · 2: 29 · 3+: 31 | 3+: AUTO-000120 («cinco hijos»), grupo 2016 AUTO-000425–000447, AUTO-000189 |
| Pensión ya fijada en otro expediente | Bloque PENSIÓN sustituido por referencia | 20 | AUTO-000224, AUTO-000221, AUTO-000124, AUTO-000426, AUTO-000885 |
| Escucha reservada del NNA | Medida de protección psicológica en el dispositivo | 6 | AUTO-000099, AUTO-000017, AUTO-000524, AUTO-000278 |
| Violencia conyugal denunciada | Prueba de causal con proceso de violencia | 3 | AUTO-000567, AUTO-000931, AUTO-001065 |
| Inasistencia de ambas partes | Archivo / no divorcio | 12 | (archivos de divorcio) |
| Apelación | Constancia | 3 | — |
| Inscripción civil del acta | Dato obligatorio del dispositivo | todos | AUTO-000099 §SEXTO |

## 6. Régimen de visitas (20) (`07` §1)

| Variable | n | Fuente documental |
|---|---:|---|
| Acuerdo de visitas en audiencia | 6 | AUTO-000242 (2026), AUTO-000800 |
| Contencioso (sin acuerdo) | 12 | AUTO-001093, AUTO-000823, AUTO-000254/255 |
| NCD | 2 | AUTO-000144 (materia visitas) |
| Terapia de vinculación incorporada | 1 | AUTO-000242 §SEXTO |
| Régimen «abierto» / fines de semana | 5 | AUTO-000924 («abierto»), AUTO-000800 |
| Escucha de la niña en audiencia | (redactada en el maestro) | AUTO-000242 §SÉPTIMO |

## 7. Tutor/curador para segundas nupcias (50) (`07` §2)

Nupcias inminentes: 34; menor con edad citada: 33; curador especial insinuado con idoneidad
(AUTO-000118, 000129, 000295); bienes del menor (autodeclaración «los niños no tienen bienes»).

## 8. Otras familias (`07` §3–§11)

| Familia | Variables documentadas | Fuente documental |
|---|---|---|
| Patria potestad (8) | tipo de pérdida (cesión/confianza vs privación vs suspensión) | AUTO-000021, 000638, 000671, 000144, 000190 |
| Tenencia (11) | NCD del demandado, antecedentes de violencia | AUTO-000607, AUTO-000474 |
| Unión de hecho (12) | viva vs post mortem; convivencia 2 años con testigos | AUTO-000233, 000723 |
| Archivo de investigación previa (52) | delito imputado; silencio de la víctima | AUTO-000022 y bloque G 2026 (AUTO-000093–000107) |
| Venta de bienes de menores (10) | avalúo, edictos | AUTO-000001003, 0001064 |
| Inventario/partición (9) | oposición de herederos; NCD | AUTO-000549, 001097 |
| Acogimiento (4) | ratificación vs término | AUTO-000126, 000784 |
| Desistimiento (5) | manifestación personal | AUTO-000153 |
| Impugnación de paternidad (8) | contestación y oposición | AUTO-000983, 000926 |

---

## Límites de la detección (declarados)

1. **Nº de hijos:** se estima por el máximo entre número escrito («dos hijos») y edades distintas citadas; en autos que no
   citan edades por hijo la cifra puede quedar subestimada (bucket «0h» de fijación, 27 autos: beneficiario adulto o edad
   no citada).
2. **Causal de divorcio:** se detecta por «artículo 110 numeral N» en el cuerpo; en 22 autos antiguos no aparece y se
   recurre al nombre original del archivo (fallback documentado en los CSV de `EVIDENCIA/`, columna `causal`).
3. **Frases citadas vs. circunstancia:** los detectores excluyen citas normativas y doctrinales («no se encuentra
   estudiando» dentro del rito, certificado CONADIS negativo «no consta inscrita», «sin embargo»/«embargo», ley de
   violencia en el oficio final del apremio). La exclusión se verificó leyendo contextos; puede quedar un residuo mínimo.
4. **Materia F2:** los 40 divorcios por mutuo consentimiento constan en el inventario como «alimentos»; la columna
   `familia_operativa` los reasigna por su texto («mutuo consentimiento»). Al usar el catálogo, guíarse por esta columna.
