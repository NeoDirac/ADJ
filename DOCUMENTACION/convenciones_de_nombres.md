# Convenciones de nombres

- **Archivos de autos:** `AUTO-NNNNNN.md` con numeración secuencial de 6 dígitos, independiente
  del número de proceso (un expediente puede contener varios autos; un `document_id` no se
  reutiliza jamás).
- **Expedientes:** carpeta con el número de proceso tal como aparece en el documento
  (p. ej. `10203-2025-01604`, `04951-2014-1118`, `11203-2017-00103`).
- **Metadatos:** JSON en snake_case; los campos de Drive conservan el prefijo `drive_`
  (`drive_id`, `drive_path`, `drive_url`, `drive_modified`, `drive_md5`, `drive_size`).
- **Fechas:** las fechas de Drive en ISO (aaaa-mm-dd); las fechas de emisión extraídas del
  contenido se conservan en su forma textual original (p. ej. «12 de agosto de 2025»).
- **Partes:** lista `parties` con objetos `{rol, nombre}`; rol en minúscula
  (`actora`, `demandado`, `beneficiaria`…), nombre en mayúsculas tal como consta en el auto.
- **Estados:** inglés técnico constante (`pending`, `converted_unverified`, `partial`,
  `failed`, `verified`) para facilitar el filtrado programático.
