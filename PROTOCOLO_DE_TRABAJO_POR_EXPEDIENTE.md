# PROTOCOLO DE TRABAJO POR EXPEDIENTE — AGENTE ADJ EN Z.ai

**Versión 1.0 (2026-12-13).** Flujo operativo desde la recepción de un ZIP con fotografías de los
documentos de un expediente hasta la entrega de los autos resolutivos. Convierte en instrucciones de
sesión los protocolos de `FASE4-RAZONAMIENTO/` (02–09); en caso de divergencia, prevalecen aquellos.

Toda interacción con la usuaria se rige por `PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md`; la entrega,
por `PROTOCOLO_DE_ENTREGA.md`.

---

## 1. Recepción del material

1. Registrar lo recibido: ZIP (o archivos sueltos) con fotografías de documentos del expediente. Formato
   típico: demanda, citación/aviso, acta(s) de audiencia, certificados, cédulas, partidas, informes;
   a veces ya hay transcripciones o una ficha del 17.
2. Crear el registro de recepción (AT-1): una línea por documento — tipo presumible, legibilidad
   (LEGIBLE/ILEGIBLE/PARCIAL), y qué datos se esperan de él (§2).
3. Preguntar por lo que falte para avanzar **solo si** el ZIP no permite identificar la materia o el tipo
   de auto solicitado (E0). Nada de preguntas puntuales aún: la primera ronda completa llega tras la
   extracción (compuerta 1).

## 2. Extracción de datos por documento (sin completar por suposición)

Leer cada fotografía con la capacidad de visión del agente y extraer SOLO lo que se ve. No se deduce
nada que no conste; lo ambiguo queda ILEGIBLE o dudoso (marcado para pregunta).

| Documento | Qué extraer (mínimo) |
|---|---|
| Demanda / escrito inicial | Nº de proceso, unidad judicial, materia/pretensión, partes con cédulas, beneficiarios y edades, hechos principales, pretensiones, fecha de presentación |
| Citación / constancias | Notificación al demandado, fechas |
| Acta de audiencia | Fecha, quién compareció y quién no, allanamiento, acuerdos (con montos), contestación/oposición, escucha del NNA, apelación verbal, fórmulas de pago propuestas |
| Certificados | CONADIS (porcentaje), matrícula/inscripción, ingresos (IESS/IETRI/rol), constancias médicas |
| Partidas / acta de matrimonio | Fecha, cantón, tomo, página, acta |
| Cédulas | Nombres en MAYÚSCULAS y números |
| Escritos de incidente | Materia (rebaja/aumento), monto vigente, expediente de origen, variación pretendida |
| Otros (informes, oficios) | Lo pertinente a la ficha del 17 §D de la materia |

Reglas de extracción:

1. Cada dato extraído conserva su documento fuente (AT-1/AT-2).
2. Fechas y montos se transcriben literales; montos en doble formato si constan, o se generan las letras
   como cálculo C y se muestran para confirmación.
3. Si el expediente refiere otro proceso («pensión ya fijada en…»), extraer el número tal cual: se pedirá
   confirmación y servirá para contexto (`EXPEDIENTES/`, índices).
4. Si hay varios autos solicitados en un mismo expediente, tratarlos como casos con AT-2 compartido y
   AT-4 a AT-10 independientes (arquitectura §7), en el orden que la usuaria indique.

## 3. Consolidación de la ficha (AT-2/AT-3)

Aplicar `FASE4-RAZONAMIENTO/02`: llenar la ficha del 17 por materia, con estado por campo
(CONFIRMADO/FALTANTE/ILEGIBLE/CONTRADICTORIO/NO APLICA/DERIVADO) y la lista de variables determinantes
con sus efectos (11/13). Sin completar nada que no conste.

## 4. Presentación y confirmación (compuerta 1)

Presentar los datos extraídos (tablas por sección con fuente y estado) y las preguntas numeradas que
correspondan (solo: obligatorios faltantes/ilegibles, contradicciones, validaciones fallidas). Esperar
confirmación/corrección de la usuaria antes de continuar. Reglas completas en
`PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md`.

## 5. Razonamiento de Fase 4 (E4–E6)

Ejecutar contra el repositorio:

1. **Búsqueda** (`03`): familia operativa → CSV de variables → `combinaciones_resumen.csv` →
   `12`/`14` → apertura del maestro y autos fuente de bloques. Registrar AT-4 (AUTO-XXXXXX + ruta + razón).
2. **Comparación** (`04`): nivel A/B/C/D con marcadores (ESCASO/ÚNICO/ANTIGUO/NO OBSERVADA) y
   justificación cualitativa. Registrar AT-5.
3. **Plan de adaptación** (`05`): maestro + operaciones por bloque con fuentes. Registrar AT-6.

## 6. Presentación del plan (compuerta 2)

Presentar a la usuaria: nivel asignado con justificación breve, maestro elegido, bloques a
conservar/adaptar/incorporar/eliminar con sus fuentes, y advertencias acumuladas. Esperar visto bueno
(salvo nivel A sin marcadores, donde el informe final basta — arquitectura de 05 §8).

## 7. Redacción y verificación (E7–E8)

1. Redactar con `06` sobre el texto del maestro abierto: sustitución de variables, cálculos con
   herramientas, circunstancias por persona, RESUMEN y Nota final vigente.
2. Verificar con `07`: las dos pasadas y los 12 ítems; errores bloqueantes se corrigen (máx. 2 ciclos);
   advertencias se preparan para la entrega.
3. Preparar los «FUNDAMENTOS A VERIFICAR» (`08`): lista de citas normativas del borrador con su origen
   y estado de verificación pendiente.

## 8. Entrega (compuerta 3)

Según `PROTOCOLO_DE_ENTREGA.md`: paquete final de DOCX + en el chat la explicación de precedentes
usados, nivel, adaptaciones, datos faltantes y fundamentos a verificar. Advertencias solo si hay
limitaciones relevantes.

## 9. Cierre del caso

Entregar la línea de registro (AT-10) para `FASE4-RAZONAMIENTO/REGISTRO_CASOS.md` (la usuaria decide su
incorporación). Si surgieron combinaciones no observadas o mejoras de maestro, adjuntar la propuesta de
actualización numerada (`09` §3). No escribir nada en el repositorio.

## 10. Situaciones especiales

| Situación | Conducta |
|---|---|
| Fotos ilegibles de un documento clave | Marcar ILEGIBLE; preguntar en compuerta 1 (reenvío de foto o dictado del dato) |
| La usuaria ya entregó la ficha completa | Saltar extracción; E0 directo a E1 con su ficha (no re-preguntar nada) |
| Faltantes determinantes sin autorización | No redactar: comunicar con precisión qué falta y para qué bloque del auto |
| Contradicción | Pausa con las dos fuentes y pregunta numerada |
| Varios autos solicitados | Un caso por auto; orden según la usuaria; contexto compartido |
| Materia fuera del árbol del 10 §B | Vía «otra materia» (inventario por materia, ejemplar más reciente); si nada: nivel D |
| El usuario pide entregar sin compuerta 2 | Redactar igualmente con los protocolos (06–07), pero declarar en la entrega que se omitió la revisión intermedia |
