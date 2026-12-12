# Reporte: fechas de Drive y datación de los autos (capa F2.1)

Fecha: 2026-12-13. Responde a la pregunta del usuario (2026-12-13): *«la fecha de redacción debe
corresponder a la fecha de creación del documento, pensé que ese metadato se guardaba y se mantenía en
el Drive, cosa que ahora me doy cuenta que no pasa… mira si tal vez se guardaron algunos de esos
metadatos, pero toma en cuenta que a veces al moverse o copiarse suelen cambiarse de fecha.»*

## 1. Qué guarda realmente Drive para estos documentos

| Metadato | Qué se encontró | Valor para datar el auto |
|---|---|---|
| **createdTime** (fecha de creación) | Muestra directa de 4 carpetas (ALIMENTOS, raíz «Resoluciones», «07052025», «0312»; 109 archivos): **todos** tienen createdTime = **2026-12-11T05:37Z**, el momento en que se preparó/copió el árbol «Resoluciones» en Drive (ventana de ~2 minutos, carpetas y archivos por igual). | **Ninguno.** No es la fecha de creación del documento original. |
| **modifiedTime** (fecha de modificación) | Guardada íntegramente en la Fase 1 (TSV de listado + `drive_modified` en cada Markdown). Es la única fecha real que Drive conserva de estos archivos. | **Ninguno como fecha de redacción**: es siempre posterior a la redacción (mediana: **+143 días**; solo 3% a menos de 7 días). Refleja el último toque/copiado del archivo. |

## 2. Evidencia de los eventos de copia (regla del usuario: >30 archivos con la misma fecha = imposible)

El usuario produce en promedio 10 a 20 autos por jornada; por eso, más de 30 archivos con la misma
fecha de Drive solo puede ser un evento de copia masiva. El snapshot confirma exactamente eso:

| Fecha de Drive | Nº de archivos | Interpretación |
|---|---|---|
| **2025-03-07** | **547** (542 convertidos) | Copia masiva original de la colección a Drive. |
| **2026-02-09** | 31 | Lote de copia. |
| Resto de fechas | ≤22 por día | Compatible con la producción real por jornadas. |

Además, las **carpetas numeradas de Drive son lotes de copia con fecha en el nombre**: la carpeta
«07052025» contiene 19 archivos con modifiedTime 2025-05-07 entre 17:45 y 19:29 (una sola jornada de
copiado en secuencia); la carpeta «0312» agrupa archivos tocados el 28-11 y 03-12, etc.

## 3. Validación empírica contra los 379 autos con fecha literal en el texto

- **modifiedTime de Drive NO es la fecha de redacción**: en los 192 autos con fecha literal fuera del
  evento del 2025-03-07, la fecha de Drive es posterior a la redacción (mediana +143 días; 6/192 a
  menos de 7 días). En los 187 dentro del evento, la diferencia mediana es de ~560 días.
- **Regla del usuario (año de apertura = año de redacción): validada.** En autos con fecha literal:
  apertura 2024 → 70/79 (89%); apertura 2025 → 76/88 (86%); apertura 2026 → 18/20 (90%, 0 posteriores).
- **Carpeta «entregados AAAA»**: coincide con el año de redacción en 122/199 (61%). Es el **año de
  entrega**, no siempre el de redacción (la entrega puede tardar).

## 4. Modelo de datación final adoptado (columna `anio_redaccion_final`)

Jerarquía (siempre con la fuente registrada en `fuente_anio_final`):

1. **texto_literal** (379 autos): fecha literal del propio auto (parte resolutiva o resumen de fácil comprensión).
2. **regla_apertura_usuario** (282 autos): sin fecha literal y expediente abierto en 2024-2026 → año de apertura (regla del usuario, validada en 86-94%; para 2026 además acotada por la fecha actual).
3. **carpeta_entrega** (247 autos): expedientes antiguos sin fecha literal → año de la carpeta «entregados AAAA» (año de entrega; 61% de coincidencia).
4. **sin_datar** (191 autos): expedientes antiguos sin ninguna señal — quedan sin año, no se inventa.

**Resultado: 908/1099 autos (83%) con año de redacción asignado y trazable.**

Anomalías registradas (fecha literal del texto posterior a la fecha de modificación de Drive — se
mantienen tal cual, con su fuente): AUTO-000042, AUTO-000044, AUTO-000059, AUTO-000140, AUTO-000720, AUTO-000754.

## 5. Dónde quedó todo

- `METADATOS/drive_fechas.json` — por documento: `drive_modified` (snapshot Fase 1) y `evento_copia_drive`.
- `INVENTARIO/inventario_general.csv` — columnas nuevas: `drive_modified_snapshot`, `evento_copia_drive`,
  `anio_redaccion_final`, `fuente_anio_final`.
- `ANALISIS/AUTO-XXXXXX_analisis.md` — cada tarjeta incluye ahora sus fechas de Drive y la datación final.
- `ANALISIS/indice_cronologico.md` — tabla por año con las tres fuentes.
- Scripts: `scripts/adj_f2_drive_fechas.py` (capa Drive) y `scripts/adj_fase2_generar.py` (regeneración).

## 6. Recomendaciones (siguientes pasos)

1. **Fuente autoritaria pendiente: el archivo local de Windows.** El usuario conserva en su equipo los
   archivos originales con fecha de creación real («en mi archivo local sí tienen esa diferenciación;
   Windows me muestra la fecha de creación»). Cuando comparta un listado (p. ej. exportado con PowerShell:
   `Get-ChildItem -Recurse | Select-Object FullName, CreationTime | Export-Csv fechas.csv -NoTypeInformation` (UTF-8)),
   se importará como capa de datación definitiva, recalculando `anio_redaccion_final`.
2. **Variantes casi idénticas**: hay autos con el mismo contenido guardado varias veces (p. ej. la familia
   CHISAGUANO: AUTO-000013 / AUTO-000418 / AUTO-000419). El usuario ofreció indicar manualmente cuál
   versión es la más actual; quedará como pregunta puntual cuando lo solicite.
3. Las fechas de Drive no deben usarse jamás para ordenar por actualidad: usar `fecha_redaccion` / `anio_redaccion_final`.
