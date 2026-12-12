# 05 — Protocolo de selección, adaptación y composición de modelos (Fase 4)

**Versión 1.0 (2026-12-13).** Cómo elegir el modelo principal, adaptarlo o componer una solución con
varios precedentes parciales, y justificar cada modificación. Produce AT-6 (plan de adaptación), que es
la entrada directa de la redacción (06).

Base: `14` (maestros), `13` (efectos), `15` §4/§7 (procedimiento y composición), `16` (abordajes),
`10_GUIA_REDACCION.md` §A/§I (reglas de redacción y de composición).

---

## 1. Selección del maestro (cuando hay varios candidatos)

Reglas en orden de aplicación:

1. **Máxima coincidencia de factores determinantes** F1–F4 (04 §1) con el caso.
2. Entre candidatos igualados: **datación más reciente** (`anio_redaccion_final` de la tarjeta; preferir
   2025-H2/2026), luego `confianza_f3` alta.
3. Si `14` ya designa maestro para la variante, ese es el punto de partida por defecto; solo se cambia
   (anotándolo en AT-5) si hay un ejemplar más reciente de la misma variante verificado en B2–B6.
4. El maestro se abre completo (03 §B6). No se redacta nunca desde memoria del índice.

## 2. Operaciones por bloque

El plan se expresa como operaciones sobre los bloques del esqueleto del maestro (nombres de bloque según
los esqueletos de `10` §C y `05`–`07` de FASE3):

| Operación | Cuándo | Control |
|---|---|---|
| **CONSERVAR** | El bloque del maestro sirve tal cual (solo datos) | Listarlo como conservado |
| **SUSTITUIR DATOS** | Solo cambian nombres/cédulas/fechas/montos/edades dentro del bloque | Variables del 06 §3 |
| **MODIFICAR CONTENIDO** | El bloque existe pero su contenido cambia (p. ej. valoración de prueba del caso concreto) | Indicar qué secciones cambian y por qué |
| **ELIMINAR** | El bloque no procede en el caso (p. ej. PENSIÓN cuando ya fue fijada en otro expediente) | Dejar constancia de la eliminación y su razón |
| **INCORPORAR** | Falta un bloque que el caso exige y otro precedente intra-familia lo contiene | Citar AUTO-XXXXXX fuente + adaptación de numeración |

Cada operación queda en AT-6 con justificación en una línea. Ninguna operación puede apoyarse en un auto
que no esté en AT-4 (fuente localizada y abierta).

## 3. Flujo de trabajo Δ (del mapa de efectos a las operaciones)

Para cada diferencia entre el caso y el maestro (lista Δ de AT-5):

1. Buscar la variable correspondiente en `11` y su **efecto** en `13`.
2. Convertir el efecto en operación:
   - `[DATOS]` → SUSTITUIR DATOS (secundaria; no cambia el nivel).
   - `[BLOQUE]` → INCORPORAR o ELIMINAR el bloque, con fuente del precedente que contiene esa
     circunstancia (`14`/`16`/B7).
   - `[ESTRUCTURA]` → reordenar/eliminar bloques enteros; registrar el nuevo orden.
   - `[FUNDAMENTO]` → MODIFICAR CONTENIDO ajustando citas (verificado según protocolo 08).
   - `[MODELO]` → la diferencia no es adaptable: cambiar de maestro/variante (volver a 04 §2).
3. Anotar la operación en AT-6 con el bloque exacto del esqueleto afectado.

## 4. Reglas de coherencia entre maestro y bloques importados

1. **Un solo esqueleto:** el maestro aporta la estructura completa; los bloques importados se integran
   en su numeración y puntuación (p. ej., un bloque QUINTO importado al divorcio se renumera como
   corresponde dentro de QUINTO, no con su número original de otro auto).
2. **Numeración y puntuación por familia** (femenina en fijación 2026, masculina en divorcio/apremio;
   `10` §C/D y FASE3 `02` §2): los bloques importados adoptan la del maestro.
3. **Cierre y Nota según la familia** del maestro (bifurcación de cierre documentada en `00` §4).
4. **Coherencia antecedentes → motivación → resolutiva:** si un bloque importado cambia la motivación
   (p. ej. prueba de violencia), la parte resolutiva debe reflejarlo (régimen de visitas con cautelas);
   verificación explícita en 07 §4.
5. **Prácticas actuales:** aplicar el filtro de `08_PATRONES_OBSOLETOS.md` a TODO el borrador (también a
   los bloques importados), no solo al maestro.

## 5. Reglas de composición (nivel C)

Heredadas de `15` §7 y consolidadas aquí como obligatorias:

1. **Intra-familia:** no se mezclan bloques de familias distintas; la excepción de «analogía justificada»
   requiere identificar el análogo estructural y explicarlo (y constituye advertencia a la jueza).
2. **El maestro aporta la columna vertebral** (regla práctica del despacho: la mayor parte del texto);
   cada bloque importado es minoritario y se adapta al maestro.
3. **Procedencia declarada:** AT-6 lista qué se tomó de cada auto (esto aparece en el informe de entrega).
4. **Citas normativas de bloques importados:** se marcan para verificación de vigencia (protocolo 08),
   nunca se dan por válidas por estar en el precedente.
5. Si un bloque necesario no existe intra-familia → el nivel efectivo de trabajo es D (05 §7), y la
   propuesta a la jueza debe decirlo.

## 6. Ejemplo real de composición (documentado en `15` §7)

Caso: divorcio 110.9, NCD, 2 hijos (uno mayor de edad), pensión ya fijada en otro expediente.

| Pieza | Fuente | Qué aporta |
|---|---|---|
| Esqueleto maestro D2-110.9-NCD | `AUTO-000757` | VISTOS, rebeldía, valoración de la causal |
| Bloque PENSIÓN por referencia | `AUTO-000885` / `AUTO-000426` | «ya se encuentra fijada… no puedo pronunciarme» |
| Bloque hijos mayores (sin pensión) | `AUTO-000445` / `AUTO-001020` | QUINTO/SEXTO sin pensión, medidas procedentes |
| Tabla cuando sí corresponda fijar | `AUTO-000099` §QUINTO | Cálculo por combinación de hijos |

Ningún auto del corpus reúne las cuatro circunstancias a la vez (verificado por F3-A contra
`combinaciones_resumen.csv`): la composición es la única vía. Este caso es la prueba TDV-03 de `10_PRUEBAS_RAZONAMIENTO.md`.

## 7. Vía del nivel D (sin precedente aplicable)

1. **Identificar el punto jurídico nuevo** y el análogo estructural más próximo (`16` §final: p. ej. una
   tutela extraordinaria se acerca a T1; un incidente no regulado, a M4).
2. **Construir la fundamentación** con las normas vigentes — cuya vigencia debe verificarse por vía
   independiente (protocolo 08; el corpus no la valida) — y la doctrina ya usada por el despacho
   (`04_FUNDAMENTACION.md`).
3. **Mantener el formato del despacho:** bloques VISTOS → considerandos con títulos del repertorio →
   resolutiva → RESUMEN DE FÁCIL COMPRESIÓN → Nota CNJ 06-2023/Satje (`09_PRACTICAS_ACTUALES.md` §9.1):
   el estilo es transferible aunque el contenido jurídico sea nuevo.
4. **Señalar en el informe** la ausencia de precedente del despacho y las decisiones tomadas; la
   validación de la usuaria se registra luego como nuevo precedente (protocolo 09).

## 8. Salida de la etapa

AT-6 (plan de adaptación) con esta tabla mínima:

```text
MAESTRO: AUTO-XXXXXX (datación) — razón de elección
| Bloque del esqueleto | Operación | Fuente (si hay incorporación) | Justificación (Δ → efecto 13) |
```

más las advertencias acumuladas (marcadores del 04, actualizaciones de redacción, corroboraciones
pendientes). El plan se muestra a la usuaria antes de redactar (compuerta de interacción) salvo en nivel A
puro sin marcadores, donde basta el informe final.
