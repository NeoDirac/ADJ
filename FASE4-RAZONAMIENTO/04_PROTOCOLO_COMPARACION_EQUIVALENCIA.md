# 04 — Protocolo de comparación y equivalencia (Fase 4)

**Versión 1.0 (2026-12-13).** Operacionaliza `FASE3-EVOLUCION/CARACTERIZACION/15_CRITERIOS_COMPARACION.md`
(niveles A–D) en una regla determinista de asignación, con las evidencias que debe consultar el agente y
la justificación que debe producir. Produce AT-5.

**Prohibiciones heredadas de 15:** no se inventan puntuaciones numéricas ni porcentajes de similitud;
la coincidencia superficial no se confunde con equivalencia jurídica o estructural.

---

## 1. Comparación caso ↔ precedente candidato (factores determinantes)

Para cada candidato de AT-4, el agente completa esta tabla (los 4 factores de `15` §1; deben coincidir
o casi coincidir para que el candidato sea comparable):

| Factor | Pregunta de control | Fuente de la respuesta |
|---|---|---|
| F1 Materia y procedimiento | ¿Es la misma familia operativa y el mismo procedimiento? | AT-2, árbol `10` §B |
| F2 Régimen de decisión | ¿Con acuerdo / sin acuerdo / de oficio / negatoria coincide? | AT-3, `12` |
| F3 Estructura de sujetos | ¿Misma clase de titular (hijo menor, PEPA, cónyuge, 18–21 estudiante, discapacidad) y nº de beneficiarios? | AT-2 §beneficiarios, `11` |
| F4 Circunstancias calificadas | ¿Coinciden las circunstancias con bloque propio (allanamiento, escucha, violencia, fallecimiento, allanamiento de domicilio, embargo, pensión ya fijada, hijos todos mayores…)? | AT-3, `13` |

Las diferencias de factores secundarios (`15` §2: nombres, cédulas, fechas, montos, edades concretas
cuando el modelo ya contempla enumeración, SBU/año, secretaria) **no cambian el nivel**: se sustituyen
como datos en la redacción.

## 2. Regla determinista de nivel (A/B/C/D)

Secuencia de decisión; se aplica en orden y se detiene en la primera que corresponda:

1. **¿Existe un auto del corpus que reúna TODAS las circunstancias determinantes del caso**
   (fila exacta en `12`/`combinaciones_resumen.csv`, o variante con maestro en `14`, o ejemplar
   identificado en B2–B5)? → **Nivel A**. Copiar el maestro de la variante y sustituir datos.
   - Marcadores adjuntos (no cambian el nivel, solo añaden advertencias y controles):
     - **ESCASO** (la combinación tiene n ≤ 4 ejemplares): corroborar la solución con la jueza.
     - **ÚNICO** (n = 1): además de lo anterior, el abordaje recomendado de `16` (esqueleto del modelo
       general + bloque/resolutiva del precedente único) es la vía de trabajo documentada.
     - **ANTIGUO** (maestro datado pre-2025): actualizar redacción según `08_PATRONES_OBSOLETOS.md`.
2. Si no existe auto que reúna todo: **¿el caso difiere de una variante con maestro en UNA SOLA
   circunstancia calificada (o solo en la estructura de sujetos), y existe precedente intra-familia con
   el bloque correspondiente?** → **Nivel B**. Partir del maestro e incorporar/suprimir ese bloque
   (mapa `13`; fuente del bloque en `14`/`16`).
3. Si difiere en **dos o más circunstancias** (o la combinación está dispersa en varios ejemplares
   parciales), **y cada bloque necesario tiene precedente intra-familia documentado** → **Nivel C**.
   Composición: un maestro como columna vertebral + bloques importados (reglas en 05 §5).
   - Sub-regla: combinación no observada (inexistente en `12`/CSV, incluidas las `[HIPOTÉTICA]`) que
     llegue aquí por vía de composición → añadir marcador **NO OBSERVADA** (advertencia + corroboración).
4. Si **no existe maestro familiar aplicable o falta algún bloque sin precedente intra-familia** (materia
   no documentada, o bloque solo posible mediante mezcla de familias sin analogía justificada) →
   **Nivel D**. Redacción razonada con fundamentación propia, formato del despacho, ausencia de precedente
   explícita en el informe (ver 05 §7 y 08).

**Nota de coherencia con F3-A:** esta regla es la forma operativa de `15` §3; el nivel A exige «existencia
de un auto que reúna las circunstancias» y las cautelas de escasez provienen de `14` §Precauciones (4) y
`16` (abordajes). Los «abordajes» de `16` describen la **técnica de trabajo** (de qué esqueleto se parte);
el nivel se asigna por esta regla. Documentado como decisión de Fase 4 (02/README §8 del proyecto).

## 3. Determinación por nivel: evidencias obligatorias

| Nivel | Evidencias que el agente DEBE haber consultado y citar en AT-5 |
|---|---|
| **A** | Fila de combinación (CSV `combinaciones_resumen.csv` o `12`) con nº de autos; entrada de la variante en `14` (maestro + respaldos); maestro abierto (B6) con su datación; coincidencia F1–F4 comprobada punto por punto |
| **B** | Variante base con su maestro (`14`); la lista Δ con UNA circunstancia; el efecto de esa circunstancia (`13`); el precedente fuente del bloque (`14`/`16` o búsqueda B7) abierto |
| **C** | La descomposición en Δ1…Δn con efecto por cada una (`13`); fuente por bloque (abierto cada auto del que se toma algo); verificación de que ningún auto reúne todo (qué se buscó: CSV + `12` + búsqueda textual) |
| **D** | Evidencia de búsqueda agotada: qué se buscó y dónde (CSV familiar, `12`, `16`, búsqueda textual por marcas) sin resultado aplicable; identificación del punto jurídico nuevo y de qué análogo estructural se acerca más (`16` §final) |

## 4. Justificación requerida (plantilla de AT-5)

Sin puntuaciones: cualitativa y trazable. Estructura obligatoria:

```text
NIVEL: A|B|C|D (marcadores: ESCASO/ÚNICO/ANTIGUO/NO OBSERVADA según correspondan)
FACTORES: F1…F4 (coinciden / difieren, y en qué)
COMBINACIÓN DEL CASO: <familia · modo · actitud · beneficiarios · circunstancias>
EVIDENCIA: fila/entrada consultada (CSV, 12, 14, 16) con autos citados
Δ RESPECTO DEL MAESTRO: lista de circunstancias que difieren (si las hay), cada una con su efecto [13]
FUENTES DE BLOQUE: por cada Δ, el AUTO-XXXXXX del que se tomará el bloque
DECISIÓN: maestro elegido y vía (copia/adaptación/composición/razonamiento nuevo)
ADVERTENCIAS: corroboraciones requeridas (jueza), datos faltantes, actualizaciones de redacción
```

La coincidencia superficial (misma materia, tema parecido, palabras comunes) **no** se aduce nunca como
equivalencia: solo cuentan los factores F1–F4.

## 5. Errores de falsa equivalencia a evitar (del corpus)

| Error | Ejemplo | Antídoto |
|---|---|---|
| Materia igual ≠ modelo igual | M1 (con acuerdo) usado para M2 (sin acuerdo) | F2 es determinante (15 §6.2) |
| Coincidencia de tema ≠ equivalencia | «alimentos» de fijación usado para un incidente de rebaja | Familia operativa (CSV) antes que la materia del inventario |
| Antigüedad disfrazada | Maestro 2017 usado sin actualizar Nota/cierre/siglas | B8 + `08_PATRONES_OBSOLETOS.md` |
| Cita textual ≠ circunstancia | «no se encuentra estudiando» (rito) leído como «no estudia» | Marcas de `11` §Límites |
| Duplicados del inventario | Usar la copia sin saberlo | Los duplicados se conservan y referencian; citar por el ID que abra el texto |
| Fuente borrada | Citar AUTO-000657/000673/000760 | Exclusión fija (03 §1) |
| Decisión de única vez tratada como patrón | Apremio negado / extinción por discapacidad usados en serie | Marcadores ESCASO/ÚNICO + corroboración con la jueza |

## 6. Registro

AT-5 queda asociado al caso con fecha, y es la base del informe de entrega («qué precedentes se usaron y
qué nivel se asignó»). Cuando el nivel resulte C o D, o haya marcadores, la usuaria debe ver la
justificación completa antes del borrador (compuerta de interacción, ver
`PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md`).
