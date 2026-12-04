# Paso 6.4 — Presupuesto y Curva S

## Reservas

Tomando como base el esfuerzo estimado mediante Análisis de Puntos de Función (**72,08 PF ajustados = 576,64 horas** a una productividad de 8 horas/PF) y una tarifa de referencia de **$25.000 COP/hora** (calculada a partir del promedio salarial del sector TI en Colombia para desarrolladores junior/intermedios, incluyendo factor prestacional y costos operativos), el costo directo de ejecución de **Paperless** es de **$14.416.000 COP**. Sobre esta base se establecen las siguientes reservas:

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **$1.441.600 COP** (10% del costo base) | Destinada a cubrir los riesgos identificados en el Registro de Riesgos (Paso 5), como fallos en la integración del servicio OCR (`RSG-03`), ajustes técnicos en el módulo de copias de seguridad y restauración (`RSG-05`) o retrabajo derivado de defectos detectados durante las pruebas no funcionales (`RSG-06`). Con esta reserva se conforma el Presupuesto Base (**BAC = $15.857.600 COP**). |
| Reserva de gestión | **$792.880 COP** (5% sobre el BAC) | Monto adicional contemplado para afrontar situaciones imprevistas no identificadas en la planificación inicial o cambios mayores aprobados mediante control de cambios. No forma parte de la línea base de costos y su uso requiere autorización formal, elevando el **Presupuesto Total del Proyecto a $16.650.480 COP**. |

---

## Curva S

La Curva S representa la distribución acumulada del **Presupuesto Base (BAC = $15.857.600 COP)** a lo largo de los seis meses de ejecución de Paperless. Refleja un inicio progresivo durante la planificación y el diseño (Meses 1 y 2), la mayor concentración de esfuerzo y costo durante los tres incrementos de construcción (Meses 3, 4 y 5) y una estabilización en el cierre y verificación integral (Mes 6):

| Periodo | Fase / Hito asociado | Horas planeadas | Costo planeado del periodo (COP) | Costo planeado acumulado (COP) | Porcentaje acumulado |
|---|---|---|---|---|---|
| **Mes 1** (Dic 2026) | Planificación y Línea Base (`H1`) | 57,66 h | $1.585.760 | $1.585.760 | 10,0% |
| **Mes 2** (Ene 2027) | Arquitectura y Diseño (`H2`) | 86,50 h | $2.378.640 | $3.964.400 | 25,0% |
| **Mes 3** (Feb 2027) | Incremento 1: Usuarios y Carga (`H3`) | 115,33 h | $3.171.520 | $7.135.920 | 45,0% |
| **Mes 4** (Mar 2027) | Incremento 2: OCR, Metadatos y Búsqueda (`H4`) | 126,86 h | $3.488.672 | $10.624.592 | 67,0% |
| **Mes 5** (Abr 2027) | Incremento 3: Auditoría y Backups (`H5`) | 115,33 h | $3.171.520 | $13.796.112 | 87,0% |
| **Mes 6** (May–Jun 2027) | Verificación Integral y Entrega (`H6`) | 74,96 h | $2.061.488 | $15.857.600 | 100,0% |
| **Total (BAC)** | **Proyecto Paperless completo** | **576,64 h** | **$15.857.600** | **$15.857.600** | **100,0%** |

## Resumen y conclusión del trabajo práctico en GitHub Projects

En el GitHub Project del equipo (**PMP — grupo-29**) se estructuró y centralizó la planificación operativa de la **Plataforma de Archivo Digital Paperless** mediante la vista **Roadmap**, articulando seis hitos mensuales (**Milestones** `H1` a `H6`) y los módulos funcionales del sistema (`[MOD-00]` a `[MOD-06]`) dentro del horizonte de ejecución de seis meses (diciembre de 2026 a junio de 2027).

* **Cronograma e hitos (enfoque iterativo e incremental):** El calendario organiza el proyecto en seis fases secuenciales con entregas verificables:
  * **H1 (Mes 1):** Planificación y aprobación de la línea base de requisitos.
  * **H2 (Mes 2):** Diseño arquitectónico, esquema de base de datos SQL y controles de seguridad.
  * **H3 (Mes 3 — Incremento 1):** Gestión de usuarios/permisos (`MOD-01`) y carga/digitalización de documentos (`MOD-02`).
  * **H4 (Mes 4 — Incremento 2):** Integración con motor OCR, clasificación y metadatos (`MOD-03`), y búsqueda avanzada (`MOD-04`).
  * **H5 (Mes 5 — Incremento 3):** Auditoría y reportes administrativos (`MOD-05`), más copias de seguridad y restauración verificada (`MOD-06`).
  * **H6 (Mes 6):** Pruebas integrales y no funcionales (tiempos de respuesta < 2 s, disponibilidad del 99,9%, MTBF ≥ 1.000 h, usabilidad SUS ≥ 80 y restauración ≥ 99%), documentación final y entrega.
* **Análisis PERT y Ruta Crítica:** Mediante la evaluación probabilística de tiempos ($t_e = (O + 4M + P)/6$), se determinó una duración total esperada de **24 semanas (6 meses)**. La **ruta crítica** está conformada por la secuencia `Planificación (2 sem.) → Requisitos (2 sem.) → Diseño (4 sem.) → Incremento 1 (4 sem.) → Incremento 2 (4 sem.) → Incremento 3 (4 sem.) → Verificación y Entrega (4 sem.)`, sin holgura disponible, mientras que la elaboración paralela de manuales técnicos y de usuario cuenta con una holgura de 3 semanas.
* **Conclusión:** La integración entre las estimaciones de esfuerzo (FPA: `72,08 PF` / `576,64 horas` y Planning Poker: `61 puntos`), el presupuesto con reservas (`$16.650.480 COP` totales distribuidos en la Curva S) y la trazabilidad visual en GitHub Projects permite al equipo monitorear desviaciones de tiempo y costo en cada iteración, garantizando el cumplimiento del alcance aprobado.
