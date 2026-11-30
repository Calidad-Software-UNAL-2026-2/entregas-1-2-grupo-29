# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

## Desarrollo del tailoring

El equipo del proyecto Paperless realizará la estimación de esfuerzos, la planificación del cronograma y la elaboración del presupuesto mediante un ejercicio de *tailoring* de los procesos correspondientes de la norma ISO/IEC/IEEE 12207:2017 y de los objetivos y prácticas específicas y genéricas del modelo CMMI relacionados con la planificación y gestión del proyecto.

Para este ejercicio se tomarán como referencia las actividades relacionadas con la estimación de recursos, esfuerzo, duración y costos, así como la definición y seguimiento de las actividades necesarias para cumplir con los objetivos y entregables establecidos para Paperless. Estos elementos serán evaluados y adaptados teniendo en cuenta el alcance del proyecto, el modelo de ciclo de vida iterativo e incremental, la disponibilidad de los integrantes del equipo y el periodo académico de seis meses.

El ejercicio de *tailoring* permitirá determinar qué actividades y prácticas se aplicarán completamente, cuáles se adaptarán parcialmente y cuáles no serán aplicables al contexto del proyecto, justificando cada decisión según las necesidades y capacidades del equipo.

Para estimar el esfuerzo de desarrollo se utilizarán dos técnicas complementarias:

- **Análisis de Puntos de Función (FPA):** permitirá estimar el tamaño funcional del sistema a partir de sus funcionalidades y componentes, proporcionando una base para calcular el esfuerzo requerido para su desarrollo.
- **Planning Poker:** permitirá realizar estimaciones colaborativas del esfuerzo o complejidad de las actividades de desarrollo, aprovechando el conocimiento y la experiencia de los integrantes del equipo para llegar a estimaciones consensuadas.

Los resultados de ambas técnicas se documentarán en una hoja de cálculo externa y se presentarán mediante una tabla resumen, con el fin de comparar las estimaciones obtenidas y utilizarlas como referencia para la planificación del proyecto.

Por otra parte, el cronograma se organizará en el GitHub Project del equipo, en la vista **«Roadmap»**, donde se registrarán las actividades, los hitos, sus duraciones y dependencias. También se utilizará el análisis PERT para estimar la duración de las actividades y determinar la ruta crítica, identificando aquellas cuya demora podría afectar la fecha de finalización del proyecto.

Finalmente, el presupuesto y la curva S se documentarán en la página **`06b-Presupuesto-Curva-S`**, relacionando los costos estimados con la distribución del esfuerzo y el avance previsto durante el desarrollo.

Con este enfoque, el equipo busca establecer estimaciones justificadas, organizar adecuadamente el trabajo y realizar seguimiento al esfuerzo, los tiempos y los costos necesarios para completar la plataforma Paperless dentro del alcance y periodo definidos.

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 72,08 puntos de función ajustados | Se obtuvieron 68 puntos no ajustados, un VAF de 1,06 y un esfuerzo estimado de 576,64 horas, utilizando una productividad de 8 horas/PF. |
| Planning Poker | 61 puntos de historia | Resultado de la estimación colaborativa de 12 elementos de trabajo, con tres estimaciones individuales y un valor de consenso por elemento. |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->c:\Users\JAIME\Desktop\Estimacion_Paperless_FPA_PlanningPoker.xlsx

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
