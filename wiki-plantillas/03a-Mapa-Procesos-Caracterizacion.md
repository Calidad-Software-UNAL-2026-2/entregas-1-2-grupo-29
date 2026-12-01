# 1. Modelo de ciclo de vida seleccionado

Para el desarrollo de la Plataforma de Archivo Digital Paperless se selecciona un **modelo de ciclo de vida iterativo e incremental con enfoque ágil**.

El proyecto se desarrollará en incrementos durante un periodo estimado de seis meses, permitiendo construir y validar funcionalidades por etapas, recibir retroalimentación de los interesados y ajustar los requisitos cuando sea necesario.

Este modelo es adecuado porque Paperless contempla funcionalidades que pueden desarrollarse progresivamente, como la gestión de usuarios, digitalización de documentos, clasificación, búsqueda, seguridad, auditoría y respaldo de información.

---

# 2. Selección y tailoring de procesos

Los procesos se clasifican en estratégicos, de apoyo y clave/misionales, según su función dentro del proyecto.

Se seleccionan los procesos pertinentes al desarrollo, gestión y operación de Paperless.

## 2.1 Procesos estratégicos

### Proceso: Gestión y dirección del proyecto

- **Tipo:** Estratégico.
- **Justificación de la selección:** Permite establecer los objetivos, alcance, planificación y seguimiento del proyecto, asegurando que el desarrollo se mantenga alineado con las necesidades de la organización.
- **Entradas:** Modelo verbal, necesidades del negocio, necesidades de los interesados, alcance y restricciones del proyecto.
- **Actividades:** Definir objetivos, planificar iteraciones, asignar responsabilidades, revisar avances y tomar decisiones sobre cambios.
- **Salidas:** Plan de gestión del proyecto, cronograma, acuerdos de trabajo y reportes de seguimiento.
- **Recursos:** Equipo de desarrollo, GitHub Projects, GitHub Issues y documentación del proyecto.

### Proceso: Gestión de la calidad

- **Tipo:** Estratégico.
- **Justificación de la selección:** Asegura que el producto cumpla los requisitos funcionales y no funcionales definidos, incluyendo usabilidad, rendimiento, seguridad y disponibilidad.
- **Entradas:** Requisitos, criterios de aceptación, métricas de calidad y estándares aplicables.
- **Actividades:** Definir criterios de calidad, revisar entregables, monitorear métricas y proponer acciones de mejora.
- **Salidas:** Plan de calidad, resultados de revisiones, métricas e informes de calidad.
- **Recursos:** Equipo de calidad, herramientas de pruebas, documentación y repositorio GitHub.

## 2.2 Procesos de apoyo

### Proceso: Gestión de riesgos

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite identificar y controlar riesgos que puedan afectar el desarrollo, la seguridad, la disponibilidad o la recuperación de documentos.
- **Entradas:** Alcance, requisitos, planificación, restricciones y posibles amenazas del proyecto.
- **Actividades:** Identificar riesgos, analizar probabilidad e impacto, asignar responsables y definir respuestas y contingencias.
- **Salidas:** Registro de riesgos actualizado, planes de respuesta y acciones de mitigación.
- **Recursos:** Equipo del proyecto, matriz de riesgos y GitHub Issues.

### Proceso: Gestión de configuración

- **Tipo:** De apoyo.
- **Justificación de la selección:** Mantiene el control de versiones del código, documentos, requisitos y cambios realizados durante el proyecto.
- **Entradas:** Código fuente, documentos, requisitos, cambios aprobados y entregables.
- **Actividades:** Controlar versiones, gestionar ramas, revisar cambios, mantener trazabilidad y registrar versiones entregables.
- **Salidas:** Repositorio controlado, historial de cambios, versiones y líneas base.
- **Recursos:** Git, GitHub, repositorio del proyecto y equipo de desarrollo.

### Proceso: Gestión de infraestructura y herramientas

- **Tipo:** De apoyo.
- **Justificación de la selección:** Proporciona los entornos y herramientas necesarios para desarrollar, integrar, probar y desplegar la plataforma.
- **Entradas:** Necesidades técnicas, arquitectura propuesta y requisitos de infraestructura.
- **Actividades:** Configurar entornos, administrar herramientas, mantener flujos de integración y automatizar tareas de validación.
- **Salidas:** Entornos configurados, herramientas disponibles y workflows de automatización.
- **Recursos:** GitHub Actions, entorno de desarrollo, servidor o plataforma de despliegue y herramientas de pruebas.

### Proceso: Medición y seguimiento

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite evaluar el avance del proyecto y verificar el cumplimiento de objetivos de esfuerzo, cronograma y calidad.
- **Entradas:** Plan del proyecto, estimaciones, tareas, resultados de pruebas y métricas.
- **Actividades:** Recopilar datos, comparar resultados con lo planificado y reportar desviaciones.
- **Salidas:** Indicadores de avance, reportes de seguimiento y acciones correctivas.
- **Recursos:** GitHub Projects, registro de tareas, herramientas de análisis y equipo del proyecto.

## 2.3 Procesos clave / misionales

### Proceso: Análisis y gestión de requisitos

- **Tipo:** Clave.
- **Justificación de la selección:** Permite identificar y documentar las necesidades de los interesados y definir los requisitos que guiarán el desarrollo de Paperless.
- **Entradas:** Modelo verbal, necesidades del negocio, necesidades de los interesados y restricciones.
- **Actividades:** Identificar actores, elicitar necesidades, definir requisitos funcionales y no funcionales, establecer criterios de aceptación y gestionar cambios.
- **Salidas:** Registro de requisitos, criterios de aceptación y requisitos priorizados.
- **Recursos:** Equipo de análisis, GitHub Issues, GitHub Project y documentación del proyecto.

### Proceso: Diseño y arquitectura del sistema

- **Tipo:** Clave.
- **Justificación de la selección:** Define la estructura de la plataforma y la interacción entre sus componentes, considerando seguridad, rendimiento, disponibilidad y mantenibilidad.
- **Entradas:** Requisitos aprobados, restricciones técnicas y necesidades de calidad.
- **Actividades:** Diseñar componentes, definir interfaces, modelar datos y establecer decisiones arquitectónicas.
- **Salidas:** Diseño del sistema, arquitectura, modelos de datos y especificaciones de interfaces.
- **Recursos:** Equipo de desarrollo, herramientas de diagramación y documentación técnica.

### Proceso: Implementación del software

- **Tipo:** Clave.
- **Justificación de la selección:** Transforma los requisitos y diseños en funcionalidades ejecutables de la plataforma.
- **Entradas:** Requisitos, diseños, arquitectura y tareas de desarrollo.
- **Actividades:** Codificar funcionalidades, realizar revisiones de código, integrar componentes y mantener el código fuente.
- **Salidas:** Código fuente, componentes implementados y versiones de desarrollo.
- **Recursos:** Equipo de desarrollo, lenguaje y frameworks seleccionados, Git y GitHub.

### Proceso: Integración y pruebas

- **Tipo:** Clave.
- **Justificación de la selección:** Verifica que los componentes funcionen correctamente de manera individual y conjunta, y que el sistema cumpla los requisitos definidos.
- **Entradas:** Componentes implementados, requisitos, diseños y criterios de aceptación.
- **Actividades:** Integrar componentes, ejecutar pruebas funcionales y no funcionales, registrar defectos y validar correcciones.
- **Salidas:** Resultados de pruebas, defectos registrados, componentes integrados y versión validada.
- **Recursos:** Equipo de desarrollo y pruebas, herramientas de testing y GitHub Actions.

### Proceso: Despliegue y transición

- **Tipo:** Clave.
- **Justificación de la selección:** Permite entregar la plataforma en un entorno de uso y facilitar su adopción por parte de los usuarios.
- **Entradas:** Versión validada, documentación, configuración y plan de despliegue.
- **Actividades:** Preparar el entorno, desplegar la solución, verificar su funcionamiento y orientar a los usuarios.
- **Salidas:** Sistema desplegado, documentación de usuario y registro de entrega.
- **Recursos:** Equipo técnico, infraestructura de despliegue y usuarios representantes.

### Proceso: Operación, mantenimiento y recuperación

- **Tipo:** Clave.
- **Justificación de la selección:** Permite mantener la plataforma operativa, corregir fallos y recuperar documentos ante incidentes, incluyendo la funcionalidad adicional de copias de seguridad del Paso 1.
- **Entradas:** Sistema desplegado, reportes de incidentes, respaldos y solicitudes de mantenimiento.
- **Actividades:** Monitorear el sistema, corregir errores, realizar respaldos, verificar su integridad y restaurar documentos cuando sea necesario.
- **Salidas:** Sistema actualizado, incidentes resueltos, respaldos verificados y registros de recuperación.
- **Recursos:** Administrador del sistema, equipo de TI, infraestructura de almacenamiento y herramientas de respaldo.

### 2.4 Relación entre los procesos definidos y el mapa generado

El mapa de procesos generado mediante el workflow `mapa-procesos-flujo-unico.yml` representa la secuencia principal del ciclo de desarrollo de Paperless, compuesta por los procesos de Requisitos, Diseño, Implementación y Testing.

Los procesos de Despliegue y transición, así como Operación, mantenimiento y recuperación, también forman parte de los procesos clave seleccionados para el proyecto, pero se documentan de manera independiente y no están representados en la secuencia automatizada del workflow.

Esta separación permite mantener una representación clara del flujo principal de desarrollo sin excluir las actividades necesarias para la entrega, operación y mantenimiento de la plataforma.

Debido al modelo iterativo e incremental seleccionado, los resultados de las pruebas y la retroalimentación obtenida en cada incremento sirven como entrada para ajustar los requisitos y planificar las siguientes iteraciones.