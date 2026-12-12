# Resumen estadístico de la extracción (Fase 2)

- Autos analizados: 1099
- Fecha de redacción explícita en el texto: 379 (34%)
- Año estimado por carpeta de entrega («entregados AAAA»): 415
- Sin fecha ni estimación posible: 305
- Materia confirmada desde el texto: 1092 (99%)
- Tipo de resolución determinado: 1001 (91%)
- Unidad judicial identificada: 1082 (98%)
- Partes procesales identificadas: 565 (51%)
- Fundamentos citados localizados: 1093

Regla de la fase: solo se registran valores observables; los ausentes quedan null y nunca se infieren.
El nombre del juez casi nunca consta (los autos se redactan en primera persona); por eso `juez_texto` permanece null salvo mención literal.
En la Fase 1 el campo `judge` había capturado por error nombres de juristas citados en la doctrina (p. ej. «Dr. Juan Larrea Holguín»); en la Fase 2 ese campo se ignora.

## Capa de fechas de Drive y datación final (F2.1, 2026-12-13)
- Documentos con fecha de modificación de Drive (snapshot Fase 1): 1099
- En evento de copia masiva del 2025-03-07: 542
- En lote de copia del 2026-02-09: 31
- Fecha de creación de Drive: 2026-12-11 (preparación del árbol «Resoluciones»; muestra de 4 carpetas y 109 archivos) — sin valor de datación.
- Año de redacción final por fuente: {'sin_datar': 191, 'texto_literal': 379, 'regla_apertura_usuario': 282, 'carpeta_entrega': 247}
- Validación con los autos de fecha literal: la regla del usuario (año de apertura) acierta en 86-94%; la carpeta de entrega coincide con el año de redacción en 61%; la fecha de modificación de Drive es posterior a la redacción (mediana +143 días) y no se usa como fecha.