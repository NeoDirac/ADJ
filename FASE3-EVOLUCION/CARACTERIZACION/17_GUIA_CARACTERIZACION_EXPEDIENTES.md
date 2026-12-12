# 17 — Guía de caracterización de expedientes (F3-A)

**Versión 1.0 (2026-12-13).** Estructura de información que debería recibir el futuro agente ADJ para
caracterizar un caso antes de buscar precedentes. Diseñada a partir de las variables que realmente
discriminaron los autos del corpus (`11`), no de una lista genérica: cada campo existe porque su
presencia o ausencia cambió el modelo, un bloque o un dato en autos históricos.

Formato: campos **obligatorios** (sin ellos no se puede seleccionar modelo) y **condicionales**
(se piden solo si otro campo los activa). Los valores entre «…» son las opciones documentadas.

---

## A. Identificación del expediente (todas las materias)

| Campo | Obligatorio | Valores / notas |
|---|---|---|
| Número de proceso | sí | Convención `10203-AAAA-NNNN` (código de jurisdicción · año de apertura · id.); el año del expediente **no** es el año de redacción del auto. |
| Unidad judicial y cantón | sí | «Unidad Judicial de Familia, Mujer, Niñez y Adolescencia (y Adolescentes Infractores) con sede en el cantón Ibarra». |
| Materia / tipo de auto solicitado | sí | fijación · rebaja · aumento · extinción · apremio/fórmula · divorcio · visitas · tutor/curador · patria potestad · tenencia · unión de hecho · venta de bienes · inventario · acogimiento · desistimiento · archivo · otra. |
| Fecha de audiencia y de presentación de la demanda | sí | La exigibilidad de la pensión corre «desde la fecha de presentación de la demanda» (dato literal del auto). |
| Secretaría (secretaria titular del auto) | sí | Línea «Actúe…» de divorcio/tutor. |
| Estado civil de los litigantes | sí en familia | «cónyuges» (vigente el vínculo) vs unión de hecho vs solteros. |

## B. Partes

| Campo | Obligatorio | Notas |
|---|---|---|
| Actora/accionante y demandado: nombres en MAYÚSCULAS + cédula | sí | El texto reproduce cédulas en comparecencias (divorcio/tutor). |
| ¿Quién no compareció a la audiencia? | sí | valores: «ambos» · «demandado» (NCD) · «accionante» (inasistencia → CNJ 04-2018) · «nadie». |
| ¿Hubo contestación escrita? | sí | sí/no + contenido (oposición o allanamiento). |
| Allanamiento expreso del demandado | en divorcio/fijación | sí/no — activa el bloque CUARTO con COGEP 241/242/244. |

## C. Beneficiarios / NNA (matriz por persona)

| Campo | Obligatorio | Notas |
|---|---|---|
| Nombre completo y **edad (o fecha de nacimiento)** | sí | El auto redacta «su hijo {N}, de {edad} años de edad»; la edad decide mayoría/pensión/escucha. |
| Relación con el obligado | sí | hijo · hija · cónyuge · mujer embarazada (PEPA) · otro pariente. |
| ¿Asiste a estudios (nivel/institución)? | condicional (edad ≥ 18) | «certificado de matrícula»: decide fijación 18–21 y extinción «sí estudia». |
| ¿Tiene discapacidad (porcentaje y certificado CONADIS)? | condicional | activa ayuda técnica en fijación y niega la extinción. |
| Escucha del NNA en audiencia | condicional (edad ≥ 12 aprox.) | activa medida de protección psicológica en el dispositivo. |
| Situación alimentaria actual | sí en fijación/divorcio | ¿pensión ya fijada en otro expediente (número)? ¿provisional? |

## D. Por materia (campos condicionales específicos)

**Fijación:** monto pactado o pretendido; ingreso del obligado (rol/nivel de tabla, IESS, IETRI o
confidencial); SBU aplicable; acuerdo («concilian») o no; fecha desde la que se debe la pensión;
código SUPA si existe cuenta abierta.

**Incidente (rebaja/aumento):** monto vigente y su expediente de origen; variación pretendida
(porcentaje o monto); motivo (cambio de ingresos, más necesidades); acuerdo o contencioso.

**Extinción:** edad exacta del titular; ¿estudia? (matrícula vigente); certificado CONADIS; ¿falleció
(quién, partida)?; comparecencia del titular; monto y saldo SUPA a cesar.

**Apremio/fórmula:** saldo y código SUPA; propuesta de cuotas (número, montos, fechas); ¿acepta el
acreedor?; situación del deudor (capacidad de pago, discapacidad/enfermedad, empleo para embargo);
¿se requiere allanamiento del domicilio (dirección)?; ¿apelación verbal en audiencia?

**Divorcio:** causal (110.3 / 110.9 / acumuladas / mutuo consentimiento); fecha y lugar del matrimonio,
tomo/acta/página; hijos (nombre y edad de **cada uno**, incluidos los mayores); pactos de tenencia,
visitas, patria potestad y pensión (o número del expediente donde ya fue fijada); violencia denunciada
(proceso, juzgado, medidas); escucha reservada; apelación.

**Visitas:** régimen pretendido o pactado (días, horas, pernoctas, «abierto»); punto de encuentro;
terapia de vinculación; fecha de inicio.

**Tutor/curador (2.ª nupcias):** contrayente; curador propuesto (idoneidad: antecedentes, catastro);
bienes del menor; oposición de parientes.

**Patria potestad:** supuesto (cesión/confianza · pérdida/privación · suspensión) y hecho que lo
fundamenta.

**Tenencia:** situación actual del NNA; antecedentes de violencia (proceso conexo); propuesta de
cuidado.

**Unión de hecho:** viva o post mortem; tiempo de convivencia; testigos; oposición de herederos.

**Venta de bienes de menores:** bien, avalúo, edictos, destino del dinero.

**Inventario/partición:** causante, fecha de fallecimiento, herederos y su comparecencia.

## E. Reglas de validación básicas (derivadas del corpus)

1. Si el año de apertura del expediente no coincide con el año de la audiencia, no es error: el año
   del auto se toma de la fecha de la audiencia/redacción, no del expediente (regla F2.1 del usuario).
2. Edad ≥ 18 de un hijo sin estudios ni discapacidad → revisar si el objeto es fijación válida
   (posible M2-estudiante) o extinción, no fijación por tabla de menor.
3. «Pensión ya fijada en otro expediente» + divorcio → no fijar pensión en el auto de divorcio
   (bloque por referencia).
4. NCD en fijación → la pensión se fija de oficio con la prueba de ingresos de la actora
   (documentos confidenciales/IETRI/IESS).
5. Todo monto en doble formato (USD y letras); ninguna cifra puede inventarse: si falta, marcar
   `{DATO_FALTANTE}` y reportar (`10` §A.4).

## F. Correspondencia campo → decisión

| Si la ficha dice… | El agente consulta… |
|---|---|
| Materia + acuerdo + beneficiario hijo | `12` §1 (M1) → maestro `14` §1 |
| Materia + NCD | M2-NCD → maestro AUTO-000856 |
| PEPA | M3 → AUTO-000059 |
| Edad ≥ 21 sin estudios/discapacidad | M21 → AUTO-000222 |
| Discapacidad registrada | extinción negada → AUTO-000301/000917 (nivel C) |
| Saldo SUPA + fórmula | M6 → AUTO-000042 |
| Divorcio + causal + allana + hijos | D1 → AUTO-000099 (110.3) / AUTO-000128 (110.9) |
| Mutuo consentimiento | D3 → AUTO-000224 |
| Combinación ausente en `12` | niveles B/C/D de `15` §3–§7 |
