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

```text
100% |                                              * (100% - $15.86M)
 87% |                                       * (87% - $13.80M)
 67% |                                * (67% - $10.62M)
 45% |                         * (45% - $7.14M)
 25% |                  * (25% - $3.96M)
 10% |           * (10% - $1.59M)
  0% +----------------------------------------------------------------
       Mes 1      Mes 2      Mes 3      Mes 4      Mes 5      Mes 6
