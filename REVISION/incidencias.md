# Incidencias

1. **Volumen del corpus:** 1109 documentos inventariados en el árbol `Resoluciones` de Google Drive
   (1102 autos resolutivos + 7 auxiliares/temporales). **1099 autos convertidos a Markdown** (lotes 1-17;
   estado por documento en `INVENTARIO/inventario_general.csv`).
2. **Archivos auxiliares:** hojas de cálculo de tablas de pensiones (xlsx/xlsm) y archivos temporales de Office (~$…)
   están inventariados pero no se convierten (no son autos resolutivos).
3. **Fuentes eliminadas en Drive:** 3 archivos figuran en el inventario pero Drive responde 'File not found' al
   intentar descargarlos (posiblemente eliminados, movidos o restringidos tras el inventario inicial). Quedan en estado
   `failed_source_deleted`, sin borrarse ningún registro: AUTO-000657 (Resoluciones/entregados 2025/1202), AUTO-000673 (Resoluciones/entregados 2025/1403), AUTO-000760 (Resoluciones/entregados 2025/2310).
4. **Carpetas sincronizadas:** el 2026-12-12 se verificó directamente en Drive que la carpeta pendiente
   `Resoluciones/ALIMENTOS/Nueva carpeta` está **vacía**; no quedan carpetas sin enumerar ni autos sin inventariar.
5. **Trazabilidad:** cada Markdown enlaza a su original de Drive (nombre, ruta, URL, id, fecha de modificación,
   formato, fecha de proceso y estado). Los originales de Drive **no se modifican ni se eliminan**; el corpus
   completo es una copia de trabajo derivada.
6. **Metadatos observables únicamente:** fechas, unidad judicial, juez, partes y audiencias se extraen del texto
   con expresiones regulares; cuando el patrón no aparece, el campo queda `null` (nunca se inventa). La clasificación
   por materia es preliminar (por nombre de archivo) y quedó pendiente de confirmación en Fase 2.

## Fase 2 (análisis documental, 2026-12-12)

7. **Fechas de redacción:** solo 379 autos traen fecha literal en su parte resolutiva o resumen;
   415 solo permiten estimación por carpeta de entrega («entregados AAAA») y 305 carecen de fecha.
   El año del número de expediente es el de apertura del expediente (aclaración del usuario) y no
   se usa como año del auto.
8. **Campo `judge` de la Fase 1 descartado:** en Fase 1 había capturado nombres de juristas citados
   en la doctrina (p. ej. «Dr. Juan Larrea Holguín»). Los autos se redactan en primera persona y el
   nombre del juez casi nunca consta; en Fase 2 el campo queda null salvo mención literal.
9. **Materia sin confirmar:** en el primer pase de la Fase 2 (2026-12-12) fueron 82 autos; tras la
   ampliación del vocabulario (2026-12-13) quedan 7 (ver incidencia 14). 305 autos quedaron sin
   ninguna datación literal en ese primer pase (hoy: 191 sin datación, ver incidencia 12).
10. **Extracción verificable:** cada campo de la Fase 2 registra su evidencia textual
    (`materia_evidencia`, extractos resolutivos, transcripciones) en las tarjetas de `ANALISIS/`.

11. **Fechas de Drive (F2.1, 2026-12-13):** la fecha de creación de Drive es 2026-12-11 para toda la
    muestra directa consultada (4 carpetas, 109 archivos) — el momento de preparación del árbol
    «Resoluciones» en Drive; no guarda la fecha de creación original. La fecha de modificación
    (snapshot guardado en la Fase 1) refleja eventos de copia: 2025-03-07 (542 autos) y 2026-02-09
    (31). Esto confirma la regla del usuario: más de 30 archivos con la misma fecha de Drive = evento
    de copia, no producción real (10-20 autos por jornada). La fecha de redacción sigue siendo la del
    texto; las fechas de Drive no se usan para datar. Ver `ANALISIS/reporte_fechas_drive.md`.

12. **Datación final (F2.1):** 908/1099 autos con año de redacción asignado: texto literal (379);
    regla del usuario por año de apertura del expediente, validada en 86-94% de los fechables (282);
    año de carpeta «entregados AAAA», 61% de coincidencia (247). 191 autos de expedientes antiguos
    quedan sin datación hasta importar el listado local de Windows del usuario (fuente autoritaria
    pendiente: la fecha de creación real de cada archivo solo consta en su equipo).

13. **Anomalías de fechas:** 6 autos con fecha literal en el texto posterior a la fecha de
    modificación de Drive (AUTO-000042, 000044, 000059, 000140, 000720, 000754); se mantienen las
    fechas literales con su fuente registrada, sin alterar nada.

14. **Materia sin confirmar (7):** documentos que no son autos resolutivos de la unidad judicial
    (aval institucional de la jueza, oficios administrativos, doctrina de consulta, sentencias de
    referencia): AUTO-000239, 000324, 000375, 000376, 000384, 000397, 000514. Quedan en
    `sin_confirmar` para decisión del usuario (no se les inventa materia).
