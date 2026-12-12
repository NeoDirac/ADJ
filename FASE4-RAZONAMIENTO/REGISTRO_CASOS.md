# REGISTRO DE CASOS — ADJ (Fase 4)

**Versión 1.0 (2026-12-13).** Soporte del protocolo `09_PROTOCOLO_ACTUALIZACION_CONTROLADA.md`.
Mantiene la memoria de los casos procesados con el sistema de razonamiento y alimenta las propuestas de
actualización de las matrices (`12`/`14` de F3-A).

**Quién escribe:** la usuaria, aplicando las líneas de registro que entregue el agente con cada caso
cerrado (AT-10). El agente nunca escribe en este archivo por sí mismo.

**Estados (protocolo 09 §1):** 1 CASO RECIBIDO · 2 BORRADOR GENERADO · 3 BORRADOR REVISADO ·
4 MODELO CONSOLIDADO · 5 NUEVO PRECEDENTE VALIDADO.

## Formato de línea

```text
fecha | nº expediente | familia | combinación | nivel (marcadores) | maestro + bloques (AUTO-XXXXXX)
| estado (1–5) | correcciones de la usuaria (resumen) | propuesta de actualización (nº o «—»)
```

Ejemplo (ilustrativo, no es un caso real procesado):

```text
2026-01-30 | 10203-2026-00315 | divorcio | 9 | con_hijos | allana | A | AUTO-000128 | 3 | se ajustó el régimen de visitas | —
```

## Casos registrados

| fecha | expediente | familia | combinación | nivel | maestro + bloques | estado | correcciones | propuesta |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — |

*(Sin casos registrados al crearse este archivo en la Fase 4. Primera línea: primer expediente real
procesado con el sistema.)*

## Propuestas de actualización (numeradas)

*(Se numeran P-0001, P-0002… cuando existan; ver protocolo 09 §3. Ninguna propuesta existe al crearse
este archivo.)*

## Reglas de uso

1. Solo entra lo validado por la usuaria; el agente propone, no registra.
2. Una combinación «NO OBSERVADA» que llegue a estado 5 pasa a ser combinación observada y generará
   propuesta de fila nueva en `12`/CSV — nunca antes.
3. Este archivo no modifica autos históricos ni sus metadatos.
4. Al cerrar cada caso, comprobar que la línea refleja el último estado real (una línea por caso; se
   actualiza la misma línea, no se duplica).
