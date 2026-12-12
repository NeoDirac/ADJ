# Metodología de conversión

## Fuente y fidelidad

1. **Enumeración:** recorrido recursivo de la carpeta `Resoluciones` de Google Drive
   (todas las carpetas y subcarpetas, ~890 documentos).
2. **Inventario:** cada documento recibe `document_id` secuencial y se registran nombre
   original, ruta de Drive, enlace, id, formato, tamaño, hash MD5 y fecha de modificación.
3. **Descarga:** el original se obtiene byte a byte (sin exportación/recompresión).
4. **Conversión:**
   - `.docx` → extracción de párrafos y tablas en orden documental (python-docx). Los títulos
     con estilo de encabezado se marcan como encabezados Markdown; las tablas se convierten a
     tablas Markdown; el texto no se reformula, corrige ni resume.
   - `.doc` → conversión vía LibreOffice a texto (respeta el contenido).
   - `.pdf` → capa de texto con `pdftotext -layout`; si el PDF es escaneado (sin capa de
     texto), se aplica OCR con tesseract y se marca en el archivo resultante con la nota
     «[OCR] Texto obtenido mediante OCR (documento escaneado)».
5. **Metadatos del contenido:** se extraen por expresiones regulares del texto real:
   fecha de emisión (forma «12 de agosto de 2025»), unidad judicial, jueza/juez (Dra./Dr.),
   partes (actora/demandado/beneficiarios), número de proceso, normativa citada
   (artículos/numerales) y presencia de audiencia. Los datos no identificables quedan como
   `null`; **nunca se completa por inferencia**.

## Control de calidad por documento

- El archivo Markdown debe existir y no estar truncado (longitud mínima controlada).
- Números de proceso y nombres coinciden con el original (tomados del nombre de archivo y
  verificados en el contenido al extraer).
- La fecha de emisión se distingue de la fecha de modificación de Drive en campos separados.
- Los enlaces al original se generan desde el `drive_id` real.
- Errores evidentes del original se conservan tal cual (no se corrigen).

## Limitaciones registradas

- La verificación integral (`verified`) es humana; esta entrega marca los convertidos como
  `converted_unverified`.
- La conversión se ejecuta por lotes; ver `REVISION/progreso.md` para el estado exacto.
