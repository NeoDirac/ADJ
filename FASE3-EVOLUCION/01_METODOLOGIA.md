# 01 — Metodología de la Fase 3

## 1. Insumos

- **Corpus ADJ-CORPUS** (Fase 1–2): 1099 autos resolutivos en Markdown con frontmatter; inventario de 26 columnas
  (materia confirmada, tipo de resolución, fundamentos citados, capa de fechas F2.1). Tres expedientes de fuentes borradas
  (AUTO-000657, AUTO-000673, AUTO-000760) quedan fuera del análisis de texto.
- **`fechas.csv`** (aportado por la usuaria): 1.282 filas con `FullName` y `CreationTime` del archivo local de Windows
  (`E:\SEBAS RESOLUCIONES\...`). Emparejamiento por nombre de archivo normalizado (sin acentos, sin signos): **970 autos
  emparejados (88 %)**.
- **Aclaración clave de la usuaria:** los documentos fueron **recuperados de un respaldo en marzo de 2025**; por eso una
  gran cantidad de archivos locales muestra creación `07/03/2025 07:28–07:29 a. m.` — esa fecha es la restauración, no la
  redacción. En el corpus: **449 autos** con creación local 2025-03-07 (recuperados; redacción anterior a esa fecha) y
  **521 con creación genuina** (2025-04 a 2026-12), siempre posterior o contemporánea a la redacción, no igual a ella
  (mediana texto→creación: +137 días; ver validación).

## 2. Jerarquía de datación F3 (con filtros lógicos)

1. **texto_literal** (329): fecha literal del propio auto extraída en Fase 2, aceptada solo si su año ≥ año de apertura del
   expediente (no se puede redactar antes de abrir el expediente; el filtro descartó ~50 fechas que eran de actos previos).
2. **regla_apertura_usuario** (296): expediente abierto en 2024–2026 ⇒ redactado ese año (regla de la usuaria, validada
   86–94 % en F2.1).
3. **creacion_local_cordada** (111): creación local genuina **corroborada** por carpeta de sesión del mismo año
   (carpetas de Drive con fecha en el nombre: `2601`, `0307`, `1507`, `0109`, `1112`, `2026/0902`, `07052025`, etc.).
4. **creacion_local_sola** (25): creación genuina sin carpeta que la corrobore, respetando apertura.
5. **carpeta_entrega** (149+18): año de la carpeta «entregados AAAA» (año de entrega, 61 % de coincidencia).
6. **sin_datar** (171): sin señal trazable. **No se inventa.**

Resultado: **928/1099 autos datados (84 %)**. Bins de análisis: pre-2023, 2023, 2024, 2025-H1, 2025-X (año conocido,
semestre no), 2025-H2, 2026. La trazabilidad completa está en `EVIDENCIA/fechado_fase3.csv`
(documento, año, fuente, confianza, creación local, evento de recuperación).

**Limitaciones declaradas:**
- La creación local genuina es un **límite superior** de la redacción (el archivo puede copiarse meses después de dictado);
  solo se usa como año cuando corroborada o como último recurso.
- La regla de apertura falla para incidentes en expedientes viejos redactados después (p. ej. un incidente de 2023 sobre
  expediente 2015): esos casos quedan datados por carpeta/creación.
- Algunas «fechas de texto» de la Fase 2 son de actos previos citados (p. ej. circular CNJ 24-04-2018 en modelos de
  extinción); el filtro de apertura las neutraliza cuando contradicen al expediente.

## 3. Extracción de rasgos (por auto, sobre el texto completo)

- **Terminología:** expresiones contadas por expresiones regulares (ver `EVIDENCIA/01_terminologia.csv`): «menores de edad»,
  «hijos menores», «niños, niñas y adolescentes», «niñas, niños y adolescentes», «NNA», «hij@s», «de X años de edad», etc.
- **Estructura:** separador de VISTOS («:» vs «.-»), separador tras el primer numeral de considerando, títulos presentes
  (COMPETENCIA, VALIDEZ PROCESAL, SANEAMIENTO, LA ACCIÓN Y LAS EXCEPCIONES…), número de considerandos, palabras,
  cierre (con/sin tilde), RESUMEN DE FÁCIL COMPRESIÓN, Nota (¿menciona «Sentencias»?, ¿CNJ 06-2023?, ¿Satje?).
- **Fundamentación:** normas citadas (innumerados, Ley Reformatoria, COGEP —nombre completo y sigla—, CNA y sus variantes de
  nombre, CPC, Código Civil), sentencias (012-17-SIN-CC, 048-13-SCN/SCS-CC, 044-17-SIS-CC), CNJ 06-2023 y 04-2018,
  MIESS-2023-008, doctrina (Vodanovic, Larrea, Parra, Capitant, Albán, Simón, Martínez, García Cavero), doctrina de
  aperturas («reintegrada a mis funciones», «asumo la competencia», «avoco conocimiento»).

## 4. Criterios de clasificación

- **Obsoleto:** práctica recurrente en 2023–2024 (≥30 % de la familia) que cae a 0–5 % en 2025-H2/2026.
- **Persistente:** se mantiene en ≥50 % de la familia durante todo el periodo (p. ej. «innumerados» en alimentos).
- **Actual/consolidado:** ≥70 % de los autos de esa familia en 2025-H2–2026, con tendencia estable o creciente.
- **Recurrente vs. aislada:** recurrente = ≥3 autos y ≥20 % de la celda familia×periodo; aislada = 1–2 autos
  (se reporta como variación no consolidada, p. ej. el typo «REUSMEN»).
- **Comparación de equivalentes:** todos los rasgos se reportan por **familia** (materia confirmada Fase 2: alimentos,
  incumplimiento, extinción, rebaja, incremento, divorcio, visitas, archivo, curador/tutor, etc.) y no solo a nivel global,
  porque la mezcla de materias por periodo genera efectos de composición (ver hallazgo 10 del resumen ejecutivo).

## 5. Marcas de naturaleza de cada conclusión

- `[REDACCIÓN]` — hábito de plantilla del despacho; puede cambiar sin cambio legal.
- `[NORMATIVA]` — cambio objetivo de fuente de derecho (p. ej. vigencia del COGEP frente al CPC).
- `[MIXTO]` — práctica de cita ligada a una norma vigente, cuya forma de citar es hábito del despacho.

**Regla de la Fase 3 (heredada de las fases anteriores):** solo se registran valores observados; los ausentes quedan vacíos
y nunca se infieren. Ninguna conclusión de redacción debe leerse como regla legal.
