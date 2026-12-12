# 15 — Criterios de comparación y adaptación de precedentes (F3-A)

**Versión 1.0 (2026-12-13).** Procedimiento que el futuro agente podrá usar para comparar un caso
nuevo con los autos históricos y decidir si adapta un modelo o construye una resolución por
composición. No se propone una puntuación numérica: se usan **factores determinantes vs secundarios**
y cuatro niveles de equivalencia justificados cualitativamente.

---

## 1. Factores determinantes (deben coincidir o casi coincidir)

Un caso nuevo y un precedente solo son comparables si coinciden en:

1. **Materia y procedimiento** (fijación vs incidente vs extinción vs apremio vs divorcio causal/mutuo
   vs visitas…): determina el esqueleto completo (`12` §matrices).
2. **Régimen de decisión** (con acuerdo / sin acuerdo / de oficio / negatoria): cambia la parte
   resolutiva y el bloque de análisis (4.1 vs valoración de prueba).
3. **Estructura de sujetos del derecho**: quién es el titular (hijo menor, PEPA, cónyuge,
   mayor de 18–21 que estudia, persona con discapacidad), número de beneficiarios.
4. **Circunstancia jurídicamente calificada** que activa un bloque propio: escucha reservada,
   violencia denunciada, fallecimiento, allanamiento del domicilio, embargo, pensión ya fijada en
   otro expediente, hijos todos mayores.

## 2. Factores secundarios (tolerables con adaptación)

- Nombres, cédulas, domicilios, cantón, fechas, montos, número de expediente, secretaria.
- Edades concretas de los NNA y número de hijos cuando el modelo ya contempla enumeración.
- SBU y año de la tabla (recalcular).
- La antigüedad del precedente, siempre que se actualicen Nota, cierre y siglas vigentes
  (`08_PATRONES_OBSOLETOS.md` + §9).
- Matices de redacción dentro del mismo bloque (fórmulas de apertura reintegrada/asumo/avoco).

## 3. Niveles de equivalencia

| Nivel | Definición | Consecuencia para el agente |
|---|---|---|
| **A — Equivalente directo** | Coinciden los 4 factores determinantes; los secundarios son sustituibles. | Copiar el maestro de la variante (`14`), sustituyendo datos ({VARIABLES} de `10` §C/F). |
| **B — Equivalente con adaptación de bloques** | Coinciden materia y régimen de decisión; difieren una circunstancia calificada o la estructura de sujetos (p. ej. maestro con 1 hijo y caso con 3; maestro sin violencia y caso con denuncia). | Partir del maestro e incorporar/suprimir el bloque del precedente que sí contiene esa circunstancia (mapa `13`). |
| **C — Composición de precedentes parciales** | Ningún auto reúne todas las circunstancias (combinación ocasional/excepcional de `12`). | Construir por bloques: esqueleto del maestro familiar + bloque X del precedente 1 + bloque Y del precedente 2 (§4). |
| **D — Sin precedente aplicable** | Materia o combinación no documentada en el corpus. | Redacción razonada con fundamentación propia; señalar explícitamente la ausencia de precedente del despacho. La falta de precedente documental no es falta de solución jurídica. |

## 4. Procedimiento de comparación (paso a paso)

1. **Caracterizar el caso nuevo** con la ficha de `17_GUIA_CARACTERIZACION_EXPEDIENTES.md`
   (familia, régimen de decisión, sujetos, circunstancias calificadas, datos).
2. **Localizar la fila de la matriz de variantes** (`12`) más próxima: primero por familia y régimen
   de decisión; después por circunstancias calificadas. Si la combinación exacta existe → nivel A.
3. **Si no existe exacta, descomponer la diferencia** en una lista de variables Δ (p. ej. «maestro D1
   110.3 allanamiento 2 hijos; caso: 2 hijos + pensión ya fijada + escucha»). Cada Δ apunta al
   precedente que la resuelve (`14`).
4. **Para cada Δ, decidir el efecto** con el mapa (`13`): [DATOS] sustitución directa · [BLOQUE]
   incorporar el bloque del precedente fuente · [FUNDAMENTO] ajustar citas · [ESTRUCTURA] reordenar
   o eliminar bloques.
5. **Composición (nivel C):** elegir UN maestro como columna vertebral (el que comparta más factores
   determinantes) y tomar de los demás solo bloques sueltos, no el esqueleto. Regla del despacho
   consolidada en `10` §A.1: no se mezclan bloques de familias distintas; la composición es
   intra-familia salvo analogía justificada.
6. **Verificar la coherencia resultante:** numeración y puntuación de considerandos coherentes con el
   maestro elegido (femenina en fijación, masculina en apremio/divorcio, `02` §2); cierre y Nota
   según la familia; todos los datos del expediente reflejados; ningún {DATO_FALTANTE} sin reportar.
7. **Registrar la decisión:** la propuesta al despacho debe indicar nivel (A/B/C/D), maestro usado,
   bloques incorporados y su fuente. Ese registro permitirá ampliar la matriz de variantes en el
   futuro (mantenimiento de `12`).

## 5. Diferencias que obligan a modificar bloques importantes

- Allana/no allana (bloque CUARTO del divorcio con COGEP 241/242/244).
- Hijos presentes vs ausentes (bloques QUINTO/SEXTO del divorcio).
- Pensión ya fijada (bloque PENSIÓN sustituido por referencia).
- Escucha reservada (medida de protección en el dispositivo).
- Fallecimiento/discapacidad/estudios en extinción (invierten o difieren la decisión).
- Fórmula/boleta/allanamiento/embargo en apremio (cambian CUARTO-QUINTO).
- PEPA/cónyuge/discapacidad como titular (cambia pretensión y fundamentación en fijación).

## 6. Diferencias que invalidan un precedente

1. **Otra materia o procedimiento** (p. ej. usar fijación para un incidente).
2. **Otro régimen de decisión** sin reordenar bloques (usar M1 cuando no hay acuerdo).
3. **Plantilla obsoleta sin actualizar** (`08`: Nota con «Sentencias», «SCS-CC», «menores de edad»,
   CPC, cerrado sin secretaria en divorcio antiguo…): el auto puede servir de fuente de bloque, no
   de maestro.
4. **Datación dudosa o fuente borrada** (AUTO-000657/000673/000760).
5. **Circunstancia decidida por única vez y dependiente de prueba específica** (apremio negado,
   extinción negada por discapacidad): usar solo como fundamento de estructura, corroborando la
   solución jurídica con la jueza.

## 7. Aprovechar varios precedentes sin coincidencia completa

Método de «precedentes parciales» (nivel C), aplicado a un ejemplo real del corpus:
*divorcio 110.9, NCD, 2 hijos de los cuales uno es mayor, pensión ya fijada en otro expediente.*

- Esqueleto: maestro D2-110.9-NCD (AUTO-000757) → aporta VISTOS, rebeldía, valoración de la causal.
- Bloque PENSIÓN por referencia: AUTO-000885/AUTO-000426 («ya se encuentra fijada… no puedo pronunciarme»).
- Bloque hijos mayores (sin pensión): AUTO-000445 / AUTO-001020.
- Cálculo cuando sí corresponda fijar: tabla del maestro D1 (AUTO-000099 §QUINTO).

Ningún auto del corpus reúne las cuatro circunstancias a la vez (verificado en
`EVIDENCIA/combinaciones_resumen.csv`); la composición es la única vía y así queda documentado
para el futuro agente. Reglas de oro de la composición: (i) el maestro aporta el 80 % del texto;
(ii) cada bloque importado se adapta a la numeración y puntuación del maestro; (iii) toda cita
normativa del bloque importado se verifica contra la ley vigente (comprobación independiente, no
validación integral de este análisis); (iv) se lista en la propuesta qué se tomó de cada auto.
