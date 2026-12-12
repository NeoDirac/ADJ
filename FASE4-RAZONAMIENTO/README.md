# FASE 4 — SISTEMA DE RAZONAMIENTO DE ADJ

**Versión 1.0 (2026-12-13).** Fase 4 del proyecto ADJ (Asistente Documental Judicial), Unidad Judicial de
la Familia, Mujer, Niñez y Adolescencia del cantón Ibarra (código de jurisdicción 10203), GitHub `NeoDirac/ADJ`.

Esta carpeta contiene el **procedimiento de razonamiento** que deberá ejecutar el futuro agente ADJ para
transformar los datos de un expediente nuevo en un borrador de auto resolutivo. No es una colección de
prompts ni una descripción teórica: cada documento define etapas, entradas, salidas, condiciones de avance
y de detención, y plantillas de trabajo verificables.

**Estado de las fases:** Fase 1, Fase 2 + F2.1, Fase 3 + F3-A y **Fase 4 (esta carpeta)** completas.
**Fase 5 (siguiente):** implementación del agente funcional que ejecutará este procedimiento.

## Qué NO es esta fase

- No es el agente funcional (Fase 5): no hay código, automatizaciones, interfaz ni scripts.
- No rehace Fase 3: reutiliza sus entregables como fuente de conocimiento y añade la capa **operacional**
  (cómo recorrer esa base de conocimiento paso a paso y con qué reglas de decisión).
- No modifica autos históricos ni sus metadatos.

## Mapa de la carpeta

| Archivo | Componente que resuelve | Contenido |
|---|---|---|
| `01_ARQUITECTURA_RAZONAMIENTO.md` | A | Flujo completo E0–E9: etapas, artefactos, compuertas de avance/detención, regla de la puerta única de datos. |
| `02_PROTOCOLO_CARACTERIZACION.md` | B | Cómo transformar los datos del usuario en ficha estructurada; estados de campo (CONFIRMADO/FALTANTE/ILEGIBLE/CONTRADICTORIO/NO APLICA); validaciones. |
| `03_PROTOCOLO_BUSQUEDA_PRECEDENTES.md` | C | Procedimiento de consulta del repositorio: familia → CSV de variables → combinaciones → matriz de precedentes → auto maestro; búsqueda por bloques. |
| `04_PROTOCOLO_COMPARACION_EQUIVALENCIA.md` | D | Regla determinista de niveles A/B/C/D, evidencias obligatorias por nivel, plantilla de justificación, errores de falsa equivalencia. |
| `05_PROTOCOLO_ADAPTACION_COMPOSICION.md` | E | Selección del maestro, operaciones por bloque (conservar/sustituir/modificar/eliminar/incorporar), plan de adaptación, reglas de composición intra-familia, vía nivel D. |
| `06_PROTOCOLO_REDACCION.md` | F | Procedimiento para convertir el plan en borrador: sustitución de variables, recálculo, fidelidad de datos, RESUMEN y Nota final, prohibiciones. |
| `07_PROTOCOLO_VERIFICACION.md` | G | Verificación posterior a la redacción: dos pasadas, checklist de 12 puntos, errores bloqueantes vs. advertencias, ciclo de corrección. |
| `08_SEPARACION_PRACTICA_NORMATIVA.md` | H | Mecanismo para separar práctica documental del despacho y norma vigente; etiquetado del origen de cada elemento; fundamentos a verificar. |
| `09_PROTOCOLO_ACTUALIZACION_CONTROLADA.md` | I | Estados del caso (recibido → borrador → revisado → consolidado → validado), registro de casos y propuestas de actualización de matrices. |
| `10_PRUEBAS_RAZONAMIENTO.md` | — | 25 pruebas sobre autos reales del corpus, con distinción explícita entre **verificadas (recuperación)** y **diseñadas**. |
| `REGISTRO_CASOS.md` | I | Plantilla iniciada del registro de casos para la actualización controlada. |

## Documentos de los que depende (y no repite)

Fuente de conocimiento (Fase 3 + F3-A, canónica):

- `FASE3-EVOLUCION/10_GUIA_REDACCION.md` — árbol de decisión por materia, esqueletos M1–A1, terminología, lista de verificación de redacción.
- `FASE3-EVOLUCION/CARACTERIZACION/11_CATALOGO_VARIABLES.md` — 52 variables por materia con marca textual y fuentes.
- `FASE3-EVOLUCION/CARACTERIZACION/12_MATRIZ_VARIANTES.md` — combinaciones observadas (y las hipotéticas, aparte).
- `FASE3-EVOLUCION/CARACTERIZACION/13_MAPA_EFECTOS.md` — qué modifica cada variable ([MODELO]/[ESTRUCTURA]/[BLOQUE]/[DATOS]/[FUNDAMENTO]).
- `FASE3-EVOLUCION/CARACTERIZACION/14_MATRIZ_PRECEDENTES.md` — maestro y respaldo por variante.
- `FASE3-EVOLUCION/CARACTERIZACION/15_CRITERIOS_COMPARACION.md` — factores determinantes vs. secundarios y niveles A–D.
- `FASE3-EVOLUCION/CARACTERIZACION/16_CASOS_SIN_EQUIVALENCIA.md` — abordajes por precedentes parciales.
- `FASE3-EVOLUCION/CARACTERIZACION/17_GUIA_CARACTERIZACION_EXPEDIENTES.md` — ficha de entrada por materia (campos obligatorios/condicionales).
- `FASE3-EVOLUCION/CARACTERIZACION/EVIDENCIA/*.csv` — variables por auto (6 familias) y `combinaciones_resumen.csv`.
- `FASE3-EVOLUCION/08_PATRONES_OBSOLETOS.md` — lo que no debe reproducirse.

Regla de esta fase: **Fase 3 dice qué** (conocimiento); **Fase 4 dice cómo se recorre y se decide** (procedimiento).
Cuando un protocolo de Fase 4 cite un criterio de Fase 3, prevalece el texto de Fase 3; Fase 4 solo añade la
forma operativa de aplicarlo.

## Recursos operativos para agente de IA (fuera de esta carpeta)

En la raíz del repositorio existe una capa operativa que convierte estos protocolos en instrucciones de
sesión para un agente de IA con acceso a GitHub (`PROMPT_MAESTRO_ADJ_ZAI.md`,
`PROTOCOLO_DE_TRABAJO_POR_EXPEDIENTE.md`, `PROTOCOLO_DE_INTERACCION_CON_EL_USUARIO.md`,
`PROTOCOLO_DE_ENTREGA.md`). Esa capa no sustituye estos protocolos: los invoca.

## Reglas innegociables heredadas (resumen)

1. Hecho observado ≠ inferencia; los valores ausentes quedan marcados, nunca se rellenan.
2. La matriz de variantes contiene solo combinaciones observadas; lo no observado se marca como tal.
3. Las prácticas del corpus no son fuente de derecho vigente (ver `08`).
4. Los autos históricos y sus metadatos jamás se modifican.
5. Toda cifra, nombre, fecha y monto del borrador proviene de datos confirmados por la usuaria o del
   texto del precedente; nada se inventa.

## Cómo usar la carpeta

1. Empezar por `01_ARQUITECTURA_RAZONAMIENTO.md` (flujo completo y artefactos).
2. Ejecutar un expediente con `02` → `03` → `04` → `05` → `06` → `07`, cerrando con `08` (advertencias
   normativas) y `09` (registro).
3. Validar la implementación del agente con `10_PRUEBAS_RAZONAMIENTO.md` antes de operar con expedientes reales.
