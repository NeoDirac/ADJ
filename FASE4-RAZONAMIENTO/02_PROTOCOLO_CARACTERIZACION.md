# 02 — Protocolo de caracterización del expediente (Fase 4)

**Versión 1.0 (2026-12-13).** Cómo transformar los datos entregados por la usuaria en una representación
estructurada del caso (AT-2) y en la lista de variables con estado (AT-3), antes de buscar precedentes.

Base: `FASE3-EVOLUCION/CARACTERIZACION/17_GUIA_CARACTERIZACION_EXPEDIENTES.md` (campos por materia),
`11_CATALOGO_VARIABLES.md` (variables que discriminan) y `13_MAPA_EFECTOS.md` (qué modifica cada una).
Este protocolo no repite los catálogos: define **cómo se llenan, se validan y se controlan**.

---

## 1. Estados de campo (obligatorio para todo dato)

| Estado | Definición | Tratamiento posterior |
|---|---|---|
| **CONFIRMADO** | La usuaria lo dijo/explicitó, o consta en el documento fuente que ella entregó, y es legible | Se usa en redacción (origen D de la puerta única) |
| **FALTANTE** | No fue proporcionado y el campo procede | Marcador `{DATO_FALTANTE}`; no se rellena jamás |
| **ILEGIBLE** | El documento fuente lo trae pero no puede leerse con certeza | Igual que FALTANTE, indicando el documento donde constaría |
| **CONTRADICTORIO** | Dos fuentes proporcionan valores incompatibles (o un dato es internamente imposible) | Pausa: consultar a la usuaria; no se elige «el más probable» |
| **NO APLICA** | El campo no procede para la materia/combinación (p. ej. allanamiento en mutuo consentimiento) | Se omite de la ficha activa; queda registrado |
| **DERIVADO** | Calculado a partir de CONFIRMADOS (p. ej. edad desde fecha de nacimiento) | Se marca con la operación realizada; si la fuente es dudosa, vuelve a FALTANTE |

Nunca se solicita de nuevo un campo que ya conste con cualquier estado. Nunca un campo FALTANTE se
completa con valores del corpus, del precedente o de suposición.

## 2. Contenido de la ficha (AT-2)

La ficha adopta los campos de `17` §A–§D sin modificación (identificación del expediente, partes,
beneficiarios por persona y campos condicionales por materia). El agente la materializa como formulario
de texto con una línea por campo:

```text
[estado] campo: valor (fuente: documento/declaración de la usuaria)
```

Ejemplo (fijación, fragmento):

```text
CONFIRMADO materia: fijación de pensión alimenticia (fuente: demanda, folio 1)
CONFIRMADO numero_proceso: 10203-2026-00260 (fuente: demanda)
CONFIRMADO actora: GONZALES MOLINA EMILY CAMILA (fuente: demanda)
CONFIRMADO demandado: FLORES PIÑAN PAUL ALEXANDER (fuente: demanda)
CONFIRMADO comparecencia_demandado: comparece y da contestación escrita (fuente: acta de audiencia)
CONFIRMADO beneficiario_1: FLORES GONZALES NAIM ALEXANDER, 5 años (fuente: demanda)
CONFIRMADO acuerdo: sí, en audiencia — pensión USD 142.14 (fuente: acta de audiencia)
CONFIRMADO ingreso_obligado: [según tabla rol nivel 2 / IESS / IETRI según lo entregado]
FALTANTE secretaria: (no consta en lo entregado)
NO APLICA allanamiento: (fijación con acuerdo)
```

Reglas de llenado:

1. La ficha se llena **una sola vez**; las correcciones de la usuaria cambian el estado y el valor, y
   quedan anotadas (corrección, fecha) para el registro del protocolo 09.
2. Cada beneficiario es una subficha con: nombre completo, edad o fecha de nacimiento, relación, estudios
   (si edad ≥ 18), discapacidad (porcentaje + certificado), escucha en audiencia, situación alimentaria
   (pensión ya fijada en otro expediente con su número, provisional, ninguna).
3. Los campos condicionales de la materia (`17` §D) se activan exactamente cuando su campo disparador
   está CONFIRMADO; en caso contrario se marcan NO APLICA en vez de omitirse en silencio.

## 3. Identificación de materia y procedimiento (E2)

1. Determinar la materia con el árbol de `FASE3-EVOLUCION/10_GUIA_REDACCION.md` §B (qué asunto trae la
   usuaria → familia M1–A1). Si la materia no figura en el árbol, clasificar «otra materia» y seguir el
   mecanismo de `10` §B (búsqueda por materia en inventario; ejemplar más reciente como maestro).
2. Determinar el **régimen de decisión** con la parte resolutiva esperada: con acuerdo / sin acuerdo /
   de oficio / negatoria. Es un factor determinante (15 §1.2): su discrepancia invalida el precedente
   elegido (15 §6.2).
3. Registrar la familia operativa con el vocabulario de los CSV de evidencia
   (`fijacion_alimentos`, `divorcio`, `extincion_alimentos`, `apremio_incumplimiento`,
   `rebaja_alimentos`, `incremento_alimentos`, otras familias). Nótese: los divorcios por mutuo
   consentimiento figuran como «alimentos» en el inventario F2; la familia operativa correcta se
   determina por texto (11 §Límites).

## 4. Identificación de variables (E3)

1. Recorrer las variables documentadas de la familia en `11` y marcar, para cada una: CONFIRMADA con su
   valor / NO APLICA / FALTANTE (con consecuencia). Solo son variables del caso las que `11` lista para
   la familia; nada más entra en AT-3.
2. Clasificar cada variable confirmada como **determinante** o **secundaria** con la lista de
   `15` §1–§2 (determinantes: materia y procedimiento; régimen de decisión; estructura de sujetos;
   circunstancias jurídicamente calificadas. Secundarias: nombres, cédulas, fechas, montos, edades
   concretas cuando el modelo ya contempla enumeración, SBU/año, secretaria).
3. Adjuntar el efecto de cada variable determinante usando `13` ([MODELO]/[ESTRUCTURA]/[BLOQUE]/[DATOS]/
   [FUNDAMENTO]): esta anotación alimenta directamente el protocolo 05.

Ejemplo (divorcio, AT-3 fragmento):

```text
DETERMINANTE causal_110.9: CONFIRMADA (efecto [DATOS]/[FUNDAMENTO]: enunciado y prueba de la causal)
DETERMINANTE allanamiento: CONFIRMADA (efecto [BLOQUE]: CUARTO con COGEP 241/242/244)
DETERMINANTE n_hijos = 2, edades 8 y 12: CONFIRMADA (efecto [DATOS]: enumeración y tabla)
DETERMINANTE pension_ya_fijada: CONFIRMADA, expediente 10203-2024-01188 (efecto [BLOQUE]: PENSIÓN por referencia)
SECUNDARIA fecha_matrimonio/tomo/acta: CONFIRMADA (dato del dispositivo)
SECUNDARIA secretaria: FALTANTE → {DATO_FALTANTE} + advertencia
NO APLICA escucha_reservada (ningún NNA ≥ 12 citado en audiencia)
```

## 5. Validaciones previas a la búsqueda (adaptadas de `17` §E)

| # | Validación | Acción si falla |
|---|---|---|
| 1 | Año de apertura ≠ año de audiencia no es error (el año del auto es el de audiencia/redacción) | No tratarlo como contradicción |
| 2 | Edad ≥ 18 de un beneficiario sin estudios ni discapacidad, en pretensión de fijación | Pausa: confirmar objeto (fijación a estudiante, o extinción, o hijos de divorcio) |
| 3 | «Pensión ya fijada en otro expediente» + divorcio | No fijar pensión en el auto (bloque por referencia); pedir número del otro proceso si falta |
| 4 | NCD del demandado en fijación | Se fija de oficio con prueba de ingresos de la actora; pedir esa prueba |
| 5 | Montos: exigir doble formato (USD y letras); fechas completas | Si la usuaria dio solo cifras, el agente convierte a letras (origen C) y lo muestra; nunca al revés |
| 6 | Edades coherentes con fechas (edad vs. fecha de nacimiento vs. fecha de audiencia) | Contradictorio → pausa |
| 7 | Comparecencias coherentes entre demanda, citación y acta de audiencia | Contradictorio → pausa |
| 8 | Beneficiarios coherentes con la pretensión (mismos hijos/nº, misma PEPA) | Contradictorio → pausa |

Estas validaciones no agotan las pausas posibles: cualquier imposibilidad interna detectada en E1–E3 se
trata como CONTRADICTORIO y produce la misma pausa de preguntas numeradas.

## 6. Pausas y preguntas a la usuaria

- Solo se pregunta por: (a) campos obligatorios FALTANTE/ILEGIBLE que la arquitectura marque como
  detención, (b) contradicciones, (c) validaciones fallidas. Nada más.
- Las preguntas se agrupan en una sola ronda, numeradas, cada una con las opciones posibles y el por qué
  se necesita el dato (qué bloque del auto depende de él). Ejemplo: «3. ¿Fecha y lugar del matrimonio
  con tomo/página/acta? — se requiere para el dispositivo de disolución (bloque SEXTO)».
- La usuaria puede autorizar expresamente continuar con `{DATO_FALTANTE}` en un campo dado; esa
  autorización se registra en la ficha.

## 7. Salida de la etapa

AT-2 (ficha completa con estados y fuentes) + AT-3 (variables determinantes/secundarias con estado y
efecto) + lista de preguntas (si hubo pausa). Con esos tres elementos se pasa al protocolo 03.
