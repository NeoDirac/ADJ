# 01 — Arquitectura general del razonamiento de ADJ (Fase 4)

**Versión 1.0 (2026-12-13).** Documento principal de la Fase 4: define el flujo completo desde la
recepción de los datos de un expediente hasta la entrega del borrador y su registro. Los protocolos
`02`–`09` desarrollan cada etapa; este archivo es el mapa que los mantiene conectados.

Destinatario: el futuro agente ADJ (Fase 5) o cualquier agente de IA que opere el sistema con acceso de
lectura al repositorio `NeoDirac/ADJ`.

---

## 1. El problema que resuelve

El agente recibe los datos de un expediente nuevo (los obtiene la usuaria de las fotografías del
expediente y los entrega ya extraídos o transcritos). Debe devolver: (1) un borrador de auto resolutivo
coherente con el caso y con las prácticas actuales del despacho, y (2) una explicación breve de qué
precedentes usó, qué adaptó y qué información falta. El procedimiento reproduce y sistematiza el modo de
trabajo de la usuaria: caracterizar → consultar el corpus histórico → identificar precedentes → decidir
entre adaptar un modelo o componer uno con precedentes parciales → redactar → verificar.

## 2. Esquema general del flujo (E0–E9)

```text
ENTRADA: datos del expediente entregados por la usuaria
   │
   ▼
E0 RECEPCIÓN Y VALIDACIÓN DE ENTRADA ──(materia inidentificable)──► DETENER: pedir a la usuaria
   │  ficha de entrada recepcionada (17 §A–§D) y legibilidad de cada dato
   ▼
E1 CARACTERIZACIÓN (protocolo 02) ──(obligatorio faltante / contradicción)──► PAUSA: consultar a la usuaria
   │  FICHA DE CARACTERIZACIÓN con estado por campo
   ▼
E2 MATERIA Y PROCEDIMIENTO ──(materia no documentada)──► clasificar «otra materia» (10 §B) o nivel D
   │  familia operativa + régimen de decisión
   ▼
E3 VARIABLES DETERMINANTES Y SECUNDARIAS (11, 13)
   │  lista de variables: CONFIRMADAS / FALTANTES / CONTRADICTORIAS / NO APLICA
   ▼
E4 BÚSQUEDA Y RECUPERACIÓN (protocolo 03) ──(sin precedentes localizables)──► nivel D
   │  precedentes candidatos con AUTO-XXXXXX + ruta + razón de selección
   ▼
E5 COMPARACIÓN Y EQUIVALENCIA (protocolo 04)
   │  nivel A / B / C / D + justificación cualitativa + marcadores (NO OBSERVADA / ESCASO / ÚNICO)
   ▼
E6 SELECCIÓN, ADAPTACIÓN O COMPOSICIÓN (protocolo 05) ──(bloque sin fuente posible)──► reintentar E4 o nivel D
   │  PLAN DE ADAPTACIÓN: maestro + operaciones por bloque + fuentes
   ▼
E7 REDACCIÓN DEL BORRADOR (protocolo 06, esqueletos de 10 §C)
   │  borrador completo + lista de {DATO_FALTANTE}
   ▼
E8 VERIFICACIÓN Y CONTROL DE CALIDAD (protocolos 07 + 08) ──(error bloqueante)──► volver a E7 (máx. 2 ciclos)
   │  informe de verificación + fundamentos a verificar
   ▼
E9 ENTREGA Y REGISTRO (protocolo 09)
   │  borrador + explicación de precedentes/adaptaciones/faltantes + registro del caso
   ▼
SALIDA: borrador del auto + informe de entrega + entrada en REGISTRO_CASOS.md
```

## 3. Etapas: entrada, resultado y condiciones

| Etapa | Entrada | Resultado (artefacto) | Avanza si | Se detiene / pausa si |
|---|---|---|---|---|
| **E0 Recepción** | Datos entregados por la usuaria (ficha de `17` o documentos transcritos) | AT-1 Registro de recepción: cada dato con su documento fuente y su legibilidad | Se identifica la materia o el tipo de auto solicitado | Materia/pretensión inidentificable → DETENER y pedir (no adivinar la materia) |
| **E1 Caracterización** | AT-1 | AT-2 Ficha de caracterización (estados por campo) | Campos obligatorios de la materia en CONFIRMADO o la usuaria autoriza continuar con marcador | Campo obligatorio FALTANTE/ILEGIBLE sin autorización, o CONTRADICTORIO → PAUSA con preguntas numeradas |
| **E2 Materia y procedimiento** | AT-2 | Familia operativa + régimen de decisión (con acuerdo / sin acuerdo / de oficio / negatoria) | La familia existe en `12`/CSV de evidencia | Materia documentada solo parcialmente → completar E3–E4 y tratar como D lo no cubierto |
| **E3 Variables** | AT-2 + catálogo `11` | AT-3 Lista de variables determinantes confirmadas + secundarias + no aplicables | Determinantes identificadas (aunque alguna quede faltante con autorización) | Contradicción entre variables → PAUSA |
| **E4 Búsqueda** | AT-2 + AT-3 | AT-4 Precedentes localizados (ID, ruta, razón, datación) | Al menos un maestro familiar o conjunto de bloques fuentes | Sin ningún precedente aplicable → pasar a E5 con nivel D |
| **E5 Comparación** | AT-4 | AT-5 Nivel de equivalencia + justificación + marcadores | Nivel asignado con evidencia citada | — (el nivel D no detiene: cambia la vía de trabajo) |
| **E6 Plan de adaptación** | AT-5 + mapa `13` | AT-6 Plan: maestro + operaciones por bloque con fuente | Cada operación tiene fuente intra-familia o analogía justificada | Bloque sin fuente → reintentar E4 con otras marcas; si persiste, nivel D |
| **E7 Redacción** | AT-6 + datos CONFIRMADOS | AT-7 Borrador + lista de {DATO_FALTANTE} | Borrador completo según esqueleto | Nunca se redacta con datos supuestos: lo no confirmado queda marcado |
| **E8 Verificación** | AT-7 | AT-8 Informe de verificación (12 puntos) + fundamentos a verificar (`08`) | Sin errores bloqueantes | Error bloqueante → corregir y repetir E8 (máx. 2 ciclos); si persiste, entregar con explicación o abstenerse |
| **E9 Entrega y registro** | AT-7 + AT-8 + AT-5/AT-6 | AT-9 Informe de entrega + AT-10 Registro de caso | Borrador entregado con su informe | Caso archivado sin generar borrador (p. ej. falta no subsanada) → registrar con estado y motivo |

**Regla de no repetición de preguntas:** ninguna etapa vuelve a pedir un dato ya entregado. Si E4–E6
descubren que falta un dato que la ficha no recogió, se ejecuta una única ronda de preguntas agrupadas
(mismo mecanismo de E1), no preguntas una a una.

**Regla de no re-análisis:** los autos históricos jamás se re-analizan desde cero; se consultan los
entregables existentes y, solo si un índice resulta insuficiente, se abre el auto completo (protocolo 03 §6).

## 4. Artefactos del expediente de trabajo

Cada expediente procesado mantiene estos artefactos internos (el agente los produce en el orden indicado
y los conserva durante todo el caso; en la entrega al usuario se comunican los de la columna «se informa»):

| ID | Artefacto | Etapa que lo produce | Se informa al usuario |
|---|---|---|---|
| AT-1 | Registro de recepción de datos (fuente y legibilidad por dato) | E0 | Solo si hay ILEGIBLE/FALTANTE relevante |
| AT-2 | Ficha de caracterización (campos con estado) | E1 | Sí, para confirmación |
| AT-3 | Lista de variables determinantes/secundarias con estado | E3 | Resumen en el informe de entrega |
| AT-4 | Informe de búsqueda: precedentes con AUTO-XXXXXX, ruta y razón | E4 | Sí (es la explicación de precedentes usados) |
| AT-5 | Informe de comparación: nivel + justificación | E5 | Sí |
| AT-6 | Plan de adaptación: maestro, bloques, operaciones, fuentes | E6 | Sí, antes de redactar |
| AT-7 | Borrador del auto | E7 | Sí (es el producto principal) |
| AT-8 | Informe de verificación + fundamentos a verificar | E8 | Sí (advertencias) |
| AT-9 | Informe de entrega (precedentes, adaptaciones, faltantes) | E9 | Sí |
| AT-10 | Registro de caso para `REGISTRO_CASOS.md` | E9 | Como propuesta de actualización |

Los artefactos NO se depositan en el repositorio: viven en la sesión de trabajo. Solo AT-10, con
autorización de la usuaria, se convierte en propuesta de incorporación (protocolo 09).

## 5. Regla de la puerta única de datos

Es el mecanismo central anti-invención. Todo contenido del borrador debe trazarse a exactamente una de
cuatro fuentes, y nada más:

| Origen | Definición | Ejemplo |
|---|---|---|
| **D** Dato del expediente | Campo CONFIRMADO de la ficha (dicho por la usuaria y/o su documento fuente) | Nombre del demandado, monto pactado, fecha de audiencia |
| **P** Práctica documental | Texto del precedente maestro o del bloque importado (AUTO-XXXXXX citado) | Fórmula de apertura VISTOS, citas del esqueleto, Nota final |
| **C** Cálculo | Operación aritmética sobre datos D, reproducible y mostrada | `{INGRESO} * {PCT}% = {RESULTADO}`; suma de cuotas |
| **R** Razonamiento nuevo | Inferencia jurídica del agente en niveles C/D, identificada como tal y señalada a verificación | Composición de bloques, punto jurídico no documentado |

Si un enunciado del borrador no puede etiquetarse D/P/C/R, no se escribe. En E8, el verificador toma
muestras de párrafos del borrador y comprueba que cada elemento sea trazable (protocolo 07 §3.3).
El origen **P** nunca se presenta como obligación legal (protocolo 08).

## 6. Modelo de errores y de detención

Dos clases de error, con tratamiento distinto en E8:

- **BLOQUEANTE** — impide entregar el borrador tal cual: dato mal sustituido; cálculo erróneo;
  incoherencia entre antecedentes, motivación y parte resolutiva; bloque de otra familia sin analogía
  justificada; patrón obsoleto activo (`08_PATRONES_OBSOLETOS.md`); dato inventado (violación de la
  puerta única). → Corregir antes de entregar; si no se puede, abstenerse o entregar con explicación del
  bloqueo tras 2 ciclos.
- **ADVERTENCIA** — permite entregar borrador con avisos: {DATO_FALTANTE} no crítico autorizado;
  fundamentos a verificar por vigencia; variante ESCASO/ÚNICA (corroborar con la jueza); combinación NO
  OBSERVADA; precedente antiguo actualizado (indicar qué se actualizó).

La detención total (no redactar) procede solo cuando: (a) faltan datos determinantes sin autorización de
marcador; (b) persiste una contradicción no resuelta; (c) tras 2 ciclos persiste un error bloqueante. En
cualquier caso, el motivo se comunica con precisión (qué falta, qué contradice a qué, qué no se pudo corregir).

## 7. Razonamiento para múltiples autos en un mismo expediente

Si la usuaria solicita varios autos (p. ej. divorcio con pensión ya fijada y un incidente conexo), el
procedimiento se ejecuta **una vez por auto**, en el orden que la usuaria indique, compartiendo AT-1/AT-2
(no se vuelve a pedir lo ya entregado) pero produciendo AT-4 a AT-10 independientes por auto. La
información de un auto anterior del mismo expediente (aut numérico, saldo SUPA, pensión ya fijada) es un
dato D solo si la usuaria lo confirma; el agente puede localizar el expediente en `EXPEDIENTES/` o en
`ANALISIS/indice_expedientes.md` para **contexto**, no para redactar con datos no confirmados.

## 8. Trazabilidad obligatoria

1. Todo precedente citado en AT-4/AT-5/AT-6 conserva `AUTO-XXXXXX` y su ruta completa
   (`AUTOS_RESOLUTIVOS/AUTO-XXXXXX.md`).
2. Todo bloque del borrador que provenga de un precedente distinto del maestro queda identificado en AT-6
   (qué se tomó, de qué auto, con qué adaptación).
3. Los tres autos con fuente borrada (`AUTO-000657`, `AUTO-000673`, `AUTO-000760`) no se citan ni se usan.
4. La numeración de etapas (E0–E9) y de artefactos (AT-1 a AT-10) es fija: cualquier informe o entrega
   del agente debe poder leerse contra esta arquitectura.

## 9. Correspondencia componentes → protocolos

| Componente del encargo de Fase 4 | Documento |
|---|---|
| A. Arquitectura general | este `01` |
| B. Caracterización del expediente | `02_PROTOCOLO_CARACTERIZACION.md` |
| C. Búsqueda y recuperación de precedentes | `03_PROTOCOLO_BUSQUEDA_PRECEDENTES.md` |
| D. Comparación y equivalencia | `04_PROTOCOLO_COMPARACION_EQUIVALENCIA.md` |
| E. Selección, adaptación y composición | `05_PROTOCOLO_ADAPTACION_COMPOSICION.md` |
| F. Redacción del borrador | `06_PROTOCOLO_REDACCION.md` |
| G. Verificación y control de calidad | `07_PROTOCOLO_VERIFICACION.md` |
| H. Separación precedentes históricos / normativa | `08_SEPARACION_PRACTICA_NORMATIVA.md` |
| I. Aprendizaje y actualización controlada | `09_PROTOCOLO_ACTUALIZACION_CONTROLADA.md` |
| Pruebas del sistema | `10_PRUEBAS_RAZONAMIENTO.md` |
