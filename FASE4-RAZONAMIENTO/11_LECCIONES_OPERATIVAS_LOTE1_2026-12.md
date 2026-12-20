# 11 — LECCIONES OPERATIVAS DEL PRIMER LOTE (16 causas, 2026-12-16)

**Versión 1.0 (2026-12-17).** Registro del primer lote operativo del agente ADJ en Z.ai: 16 autos borradores (extinción ×6, fijación ×2, incidentes de rebaja/aumento ×2, fórmula de pago/apremio ×2, divorcio ×2, archivo por inactividad ×1, retiro de demanda ×1), generados el 2026-12-16 a partir de 84 fotografías de expedientes y **ya presentados por la jueza**. Recoge el feedback recibido, la auditoría post-entrega (comparación contra los maestros del corpus abiertos en `AUTOS_RESOLUTIVOS/` y cruce de cada dato contra las transcripciones de las fotografías), las reglas que de ahí se derivan y las preguntas abiertas.

> Subido bajo autorización expresa de la usuaria (mensaje del 2026-12-17: «eres libre de actualizar el repo para que el trabajo mejore»), registrada en `PROMPT_MAESTRO_CONTINUIDAD.md` §8. El corpus histórico no fue modificado.

---

## 1. Feedback de la jueza (incorporado)

1. **El encabezado institucional lo agrega Satje** al momento de cargar el auto: el DOCX debe empezar directamente en «VISTOS», como los maestros del corpus. (La primera versión del lote llevaba membrete; corregido en regeneración del mismo día.)
2. Percepción general: los borradores «distan» de sus documentos antiguos; hay «cosas que normalmente no están». La auditoría de §2–§5 descompone esa percepción en causas concretas y separa lo que es error corregible de lo que es fidelidad a un maestro que ya contiene la rareza.

## 2. Método de la auditoría

- Reapertura de los maestros citados por familia (`14_MATRIZ_PRECEDENTES` / `10_GUIA_REDACCION` §9.6) y comparación párrafo a párrafo de estructura, fórmulas de apertura/cierre, grafías y fundamentos.
- Cruce automático de nombres, cédulas, montos y fechas de cada borrador contra las transcripciones de las 84 fotografías del lote.
- Verificación aritmética de los cálculos de tabla (nivel/porcentaje/resultado).

## 3. Hallazgos por expediente

| Expediente | Familia / maestro | Hallazgo |
|---|---|---|
| 10203-2013-13535 | extinción / AUTO-000222 | **Corregir**: párrafo «En relación a la controversia…» duplicado (×2); el duplicado desplazó el bloque de comparecencia del actor que el maestro sí tiene. Nombres tomados de certificados (fotos 73–74) por carátula ilegible. La carátula lista además a «ROBELLY QUISTANCHALA JOAN ALEXANDER» como demandado, no mencionado en el borrador — confirmar. |
| 10203-2013-5929 | fórmula 137 / AUTO-000042 | Fiel al maestro. Deuda USD. 795.68 y 10 cuotas constan en el acta (foto 3). El acta registra además «HÁGASE CONOCER A…» que el borrador no recoge. La primera actora de la carátula (ANGULO GONZALEZ MAYDELIN ANAYELI) no aparece en el borrador — confirmar. |
| 10203-2013-7086 | apremio 137 / AUTO-000042 + composición | Bloques «suspensión del código SUPA», oficio al empleador y «HÁGASE CONOCER A PAGADURÍA» no constan en el maestro (composición; «HÁGASE CONOCER» sí es fórmula de las actas de audiencia — foto 3). Empleador «SHEMLON S.A.» sin respaldo legible en fotos — confirmar. Acta de revisión de apremio = foto 34 (07-12-2026). |
| 10203-2013-7093 | extinción / AUTO-000222 | Fiel (intro ×1 + comparecencia correctas). |
| 10203-2014-1862 | extinción / AUTO-000222 | Fiel. |
| 10203-2015-02870 | extinción / AUTO-000222 | **Corregir**: intro duplicada (párrafo extra tras «LA ACCIÓN Y LAS EXCEPCIONES»); comparecencia presente. |
| 10203-2017-00858-2 | incidente aumento | Estructura competencia-primero coherente con la familia fijación. Monto acordado (USD. 105.00) y cálculos sin respaldo fotográfico — confirmar (compuerta 1). «…DOLARES AMERICANOS 00/100»: el «00/100» tras las letras no se observa en los maestros leídos. |
| 10203-2019-00584 | incidente rebaja | Ídem (USD. 110.00). Además «DRA. KARINA VILLALBA»: nombre abreviado — en el corpus va completo o como fórmula del maestro. |
| 10203-2021-01968 | archivo por inactividad | **Sin maestro documentado** en el corpus para este género; sin RESUMEN ni Nota; estructura propia (ANTECEDENTES/NATURALEZA JURÍDICA/DECISIÓN). Datos verificados (razón de secretaría 08-12-2026 17h17; última actuación 22-11-2021). Validar práctica con la jueza. |
| 10203-2022-00810 | extinción / AUTO-000222 | **Corregir**: intro duplicada; comparecencia presente. |
| 10203-2026-00015 | divorcio causal NCD / AUTO-000121 | Fiel (incluye corrección de erratas del maestro). Testigos (BENDUIDES ROSALES, NARVAEZ GONZALEZ) sin respaldo fotográfico — confirmar (compuerta 1). |
| 10203-2026-00287 | divorcio mutuo / AUTO-000072 | Fiel, incluida la triple repetición de bloques TENENCIA/VISITAS (patrón del propio maestro, no error). Cédulas verificadas (fotos 14–16). La apertura toma la fórmula «reintegrada + AccIÓN de Personal» de AUTO-000121; el maestro del mutuo dice «licencia por enfermedad» sin Acción de Personal — mezcla intra-familia a declarar. |
| 10203-2026-00686 | fijación con acuerdo + fórmula / AUTO-000089 + bloques M1 | Híbrido correcto; USD. 142.14 consta en el acta (foto 30). **Corregir**: «RESUMEN DE FACIL COMPRENSION» (sin tildes) — grafía no observada en ningún maestro; «la cantidad (USD. 142.14)» sin «de» en OCTAVO. Abono USD. 400 y cuenta No. 2216324720 sin respaldo fotográfico — confirmar. |
| 10203-2026-00977 | fijación sin acuerdo / AUTO-000089 | Fiel. Montos verificados contra roles de pagos (fotos 7 y 9: total USD. 1.477,82, Fuerza Terrestre). Menor: «USD. 1.477,82» con coma decimal (los maestros usan punto: «USD. 698.02»). Oficio a la Dirección de Talento Humano de la Fuerza Terrestre: bloque importado razonable, declarable. |
| 10203-2026-01489 | retiro de demanda | **Sin maestro documentado**: el puntero «Desistimiento [AUTO-000153]» del árbol §B de la guía corresponde en realidad a archivo de investigación previa (corregir puntero). Sin RESUMEN ni Nota; conserva {DATO_FALTANTE: fecha del escrito}. Validar práctica con la jueza. |
| 14304-2020-00377 | extinción / AUTO-000222 | **Corregir**: intro duplicada + falta comparecencia (el escrito de la foto 47 contiene texto de la demanda utilizable para restaurarla). Proceso de la Unidad Judicial Multicompetente de Sucúa tramitado en Ibarra (fotos 44–48): datos respaldados. |

## 4. Hallazgos transversales (las «cosas que normalmente no están»)

1. **Membrete** (ya corregido): Satje agrega el encabezado; el DOCX inicia en «VISTOS».
2. **Géneros sin maestro**: archivo por inactividad y retiro de demanda no existen como familia documentada; se compusieron con una estructura no observada en el corpus y sin el trío final (RESUMEN + Nota). El género archivo documentado (A1, AUTO-000153/AUTO-000022) usa «I. Antecedentes / II. Análisis Jurídico / III. Decisión», RESUMEN, Nota y cierre «NOTIFÍQUESE y CÚMPLASE».
3. **Bloques compuestos no documentados en maestros** (7086): suspensión del SUPA + «HÁGASE CONOCER A PAGADURÍA». La fórmula «HÁGASE CONOCER A…» sí consta en las actas de audiencia como resolución oral de la jueza (foto 3 del lote). Regla derivada: **el acta manda sobre el maestro** — si el acta registra la fórmula oral, el borrador debe recogerla (el 5929 no la recogió; el 7086 sí).
4. **Montos en doble formato** («(USD. 795.68) SETECIENTOS…») aplicados donde el maestro de la familia usa formato simple («USD 2.000») — regla §A.4 de la guía aplicada fuera del patrón del maestro. Declararlo como adaptación o seguir el formato del maestro.
5. **Formato visual del DOCX** (negritas en rótulos, RESUMEN centrado y en negrita, sangría de primera línea, interlineado 1,15) no reproduce el aspecto de los originales de Satje. Satje reformatea al cargar, pero la lectura/impresión previa se ve distinta. Pendiente: calibrar con un DOCX original si la jueza lo desea.
6. **Menores**: nombres de secretaría abreviados; separador decimal con coma; «00/100» redundante tras las letras.

## 5. Lo que SÍ está conforme

- 12/16 borradores son adaptaciones fieles de su maestro (estructura, apertura, cierre, fundamentos), varios incluso corrigiendo erratas del maestro sin alterar su fórmula.
- La **Nota CNJ 06-2023** se copió con la fórmula exacta vigente en los 14 autos que la llevan.
- Datos verificados contra transcripciones: cédulas (00287, fotos 14–16), roles de pagos (00977, fotos 7 y 9), pensión del 00686 (foto 30), deuda y cuotas del 5929 (foto 3), proceso del 14304-2020-00377 (fotos 44–48), razón de inactividad del 01968.
- Cálculos de tabla verificados aritméticamente (p. ej. 00977: 1.204,58 × 49,51 % = 596,39; /2 = 298,19).

## 6. Inventario de grafías literales (maestros abiertos en esta auditoría)

| Maestro | Familia (datación) | RESUMEN literal | Cierre literal |
|---|---|---|---|
| AUTO-000222 | extinción (2026) | RESUMEN DE FÁCIL COMPRENSIÓN | «. - NOTIFIQUESE y cúmplase. -» |
| AUTO-000089 | fijación sin acuerdo (2025-05) | RESUMEN DE FACIL COMPRENSIÓN | «NOTIFIQUESE Y CUMPLASE. -» |
| AUTO-000014 | fijación sin acuerdo (~2023) | RESUMEN DE FÁCIL COMPRENSIÓN | «NOTIFIQUESE Y CUMPLASE.-» |
| AUTO-000042 | fórmula 137 (2026-09) | RESUMEN DE FÁCIL COMPRESIÓN | «. -NOTIFÍQUESE Y CÚMPLASE. –» |
| AUTO-000072 | divorcio mutuo (2026-08) | RESUMEN DE FÁCIL COMPRENSIÓN | «NOTIFÍQUESE Y CUMPLASE.-» |
| AUTO-000121 | divorcio causal NCD (2026-06) | RESUMEN DE FACIL COMPRENSIÓN | «NOTIFIQUESE Y CUMPLASE.-» |
| AUTO-000153 | archivo inv. previa (2026-02) | RESUMEN DE FÁCIL COMPRENSIÓN | «NOTIFÍQUESE y CÚMPLASE.» |

**Regla derivada:** el corpus NO tiene una grafía única de RESUMEN ni de cierre (varían por maestro, incluso dentro de una misma familia). La grafía se copia **literal** del maestro utilizado, sin uniformar ni «corregir». Las generalizaciones de `09_PRACTICAS_ACTUALES.md` §9.1 y de la tabla §D de la guía son promedios; ante duda, manda el maestro abierto.

## 7. Checklist anti-deriva (se añade a la verificación E7 / protocolo 07)

1. Sin membrete, encabezado, fecha ni firma: el DOCX inicia en «VISTOS».
2. RESUMEN y cierre con la grafía LITERAL del maestro de la familia (inventario §6).
3. Ningún párrafo duplicado: tras sustituir variables, revisar intros y bloques repetidos.
4. La fórmula de apertura del maestro se copia íntegra; no se combina con la de otro maestro salvo composición intra-familia declarada en el informe de entrega.
5. Si el acta de audiencia registra la fórmula oral («HÁGASE CONOCER A…», cuotas, fechas, montos), el borrador la refleja: **el acta manda sobre el maestro**.
6. Montos: doble formato solo donde el maestro lo usa; si se añade por regla de guía, declararlo como adaptación.
7. Nombres completos, nunca abreviados (partes, secretaría, testigos).
8. Separador decimal de los maestros: punto («USD. 698.02»).
9. Género sin maestro documentado (nivel D): preguntar a la jueza la práctica antes de redactar.
10. Todo dato sin respaldo fotográfico se lista en el informe de entrega como «confirmado por la usuaria».

## 8. Preguntas abiertas para la jueza

1. Archivo por inactividad y retiro de demanda: ¿llevan RESUMEN y Nota como los demás autos, o son providencias breves?
2. Fijación **con** acuerdo 2026: ¿estructura «PRIMERA: LA ACCIÓN…» (M1) o «PRIMERO: COMPETENCIA.-» (como AUTO-000089)?
3. 13535: ¿ROBELLY QUISTANCHALA JOAN ALEXANDER es demandado en la causa actual?
4. 5929: ¿por qué no se menciona a la actora ANGULO GONZALEZ MAYDELIN ANAYELI (primera actora de la carátula)?
5. Testigos del 00015, montos de los incidentes, empleador del 7086, abono y cuenta del 00686: confirmar que fueron datos suyos de la compuerta 1.
6. ¿Desea versiones _v2 de los 5 borradores con errores mecánicos (13535, 02870, 00810, 14304-2020-00377, 00686)?
