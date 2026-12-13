# Paperless — Plataforma de Archivo Digital (Grupo 29)

Repositorio de las **Entregas 1 y 2** de Calidad de Software (Universidad Nacional de Colombia, sede Medellín), que se califican juntas. Contiene la planificación (PMP y contrato) y el plan de calidad de **Paperless**, una plataforma web para digitalizar, clasificar, buscar y custodiar los documentos de una organización que hoy los guarda en papel.

> El contrato y los datos de la organización cliente son ficticios; se usan solo para este ejercicio.

## Dónde está cada cosa

| Contenido | Dónde |
|---|---|
| Documentación narrativa (Pasos 1 a 8 y plan de calidad de la Entrega 2) | **Wiki** del repositorio. Empieza en la página `Home` |
| Módulos, requisitos funcionales y no funcionales, riesgos, actividades del cronograma, características y medidas de calidad | **Issues** (con los formularios de `.github/ISSUE_TEMPLATE`) |
| Vistas de seguimiento: *Registro de Requisitos*, *Registro de Riesgos*, *Roadmap* y *Plan de Medición* | **GitHub Project** del equipo |
| Hitos del cronograma (H1 a H6) | **Milestones** |
| Mapa de procesos generado | `docs/mapa-procesos.md` (lo produce el workflow `mapa-procesos-flujo-unico.yml`) |
| Contratos de interfaz entre módulos | `docs/contracts/` (ver su README) |

## Convención de issues

| Prefijo | Tipo | Label |
|---|---|---|
| `[MOD-XX]` | Módulo del sistema | `tipo:modulo` |
| `[RF-XX]` | Requisito funcional | `tipo:funcional` |
| `[RNF-XX]` | Requisito no funcional | `tipo:no-funcional` |
| `[RSG-XX]` | Riesgo | `riesgo` |
| `[ACT-XX]` | Actividad de cronograma | `actividad` (y `ruta-critica` si la holgura es 0) |
| `[CAR-XX]` | Característica de calidad de producto | `tipo:caracteristica-calidad` |
| `[MED-XX]` | Medida de calidad de producto | `tipo:medida-producto` y `origen:rnf` u `origen:implicita` |

Los requisitos se asocian a su módulo, y las medidas a su característica, como sub-issues.

## Módulos y cronograma

Seis módulos: gestión de usuarios y permisos, digitalización y carga, clasificación y organización, búsqueda y consulta, auditoría y reportes, y copias de seguridad y recuperación. El proyecto dura 24 semanas (120 días hábiles) con un ciclo de vida iterativo e incremental: planificación y requisitos (`H1`), arquitectura y diseño (`H2`), tres incrementos (`H3`, `H4`, `H5`) y verificación integral con entrega (`H6`).

## Flujo de trabajo

- Los cambios a la documentación se hacen en la wiki y los cambios al repositorio en commits con mensajes que digan qué cambió y por qué.
- Cualquier modificación a las líneas base de requisitos, alcance o cronograma se evalúa y se registra antes de aplicarse (ver el PMP en la wiki).
- Cuando exista código, todo Pull Request usa la plantilla de `.github/PULL_REQUEST_TEMPLATE.md`.

## Estructura

```
.github/
  workflows/        # mapa de procesos (flujo único) y plantilla de ejemplo paralelo
  ISSUE_TEMPLATE/   # formularios de issues
  PULL_REQUEST_TEMPLATE.md
docs/
  mapa-procesos.md  # generado por el workflow
  contracts/        # contratos de interfaz versionados
  ejemplo-iot/      # salida de ejemplo del equipo docente (referencia)
wiki-plantillas/    # material del equipo docente
scripts/            # material del equipo docente
```
