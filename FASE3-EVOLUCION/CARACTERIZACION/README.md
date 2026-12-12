# FASE 3 — AMPLIACIÓN DE CARACTERIZACIÓN DE CASOS, VARIABLES Y VARIANTES (F3-A)

Carpeta generada el 2026-12-13 como **ampliación de la Fase 3** del proyecto ADJ (Asistente Documental
Judicial), judicatura de Ibarra (Unidad Judicial de Familia, Mujer, Niñez y Adolescencia; jueza Beatriz B.).

Complementa —sin repetir— los resultados existentes de `../` (análisis histórico, familias, modelos
actuales, variantes, patrones obsoletos y guía de redacción, archivos `00`–`10`). Su propósito: preparar
el conocimiento documental para un futuro agente ADJ que caracterizará un expediente nuevo, buscará
precedentes comparables y decidirá entre adaptar un modelo o construir por composición.

**No** forma parte de esta entrega: el agente en sí, código de automatización o colección de prompts.

## Qué contiene

| Archivo | Contenido |
|---|---|
| `11_CATALOGO_VARIABLES.md` | Variables que distinguen casos dentro de cada materia/procedimiento, con marca textual, frecuencia y fuente documental (AUTO-XXXXXX). |
| `12_MATRIZ_VARIANTES.md` | Combinaciones de circunstancias **observadas** en el corpus, con clase de frecuencia y autos representativos; combinaciones hipotéticas separadas y marcadas. |
| `13_MAPA_EFECTOS.md` | Qué modifica cada variable: selección de modelo, bloques, datos, fundamentación o resolutiva; diferencias superficiales vs. estructurales. |
| `14_MATRIZ_PRECEDENTES.md` | Autos de referencia por variante (maestro + respaldo) y la razón de su utilidad. |
| `15_CRITERIOS_COMPARACION.md` | Procedimiento de comparación para el futuro agente: factores determinantes vs. secundarios, niveles de equivalencia A–D, composición de precedentes parciales. |
| `16_CASOS_SIN_EQUIVALENCIA.md` | Combinaciones poco frecuentes documentadas y cómo abordarlas con precedentes parciales (bloque a bloque). |
| `17_GUIA_CARACTERIZACION_EXPEDIENTES.md` | Estructura de información que debería recibir el agente para caracterizar un expediente (ficha por materia con campos obligatorios/condicionales). |
| `EVIDENCIA/variables_*.csv` | Detección de las 52 variables por cada uno de los 1.099 autos, en seis archivos por familia operativa (fijación, apremio/incumplimiento, extinción, divorcio, incidentes, otras). |
| `EVIDENCIA/combinaciones_resumen.csv` | Cada combinación observada con nº de autos y ejemplares recientes. |

## Método

1. **Fuente primaria:** el texto íntegro de `AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md` (1.099 autos), no los
   resúmenes. Metadatos de contexto del inventario F2 (materia, tipo de resolución, datación F3).
2. Detección por patrones (expresiones regulares) refinada en tres pasadas: cada marcador dudoso se
   verificó **leyendo su contexto** para separar circunstancia del caso de cita normativa o
   boilerplate (p. ej. «sin embargo» ≠ embargo; certificado CONADIS negativo ≠ discapacidad;
   «no se encuentra estudiando» ≠ estudia).
3. Clasificación M1/M2 por la parte resolutiva real («ACEPTAR EL ACUERDO» vs «fijar»); divorcios por
   mutuo consentimiento reasignados a su familia operativa por texto (40 autos).
4. Honestidad: nada se infiere; los límites del detector están declarados al final del catálogo.

## Advertencia metodológica permanente

Los hallazgos describen **prácticas de redacción y circunstancias observadas en el corpus del
despacho**; la reiteración no es regla legal. La vigencia normativa de cada cita debe verificarse
de forma independiente antes de redactar un auto nuevo.
