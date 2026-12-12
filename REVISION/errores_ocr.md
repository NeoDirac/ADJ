# Errores de OCR

Los documentos PDF escaneados se procesan con OCR (tesseract, spa) solo cuando no tienen capa de texto.

En esta entrega hay **419** autos convertidos. Los únicos dos PDF del corpus convertidos hasta ahora
(`AUTO-000384` — *Salinas 28 de octubre de 2022.pdf* y `AUTO-000397` — *auto de pago mandamiento de
ejecución en ALIMENTOS ABSOLUCION DE CONSULTA.pdf*) contienen capa de texto nativa, por lo que **no
requirieron OCR**.

No se registran errores de OCR que afecten el sentido del texto en los documentos convertidos hasta ahora.
Los documentos restantes se convierten por lotes; si alguno requiere OCR, quedará marcado en el propio
Markdown con la nota `> [!OCR]` y se anotará aquí.
