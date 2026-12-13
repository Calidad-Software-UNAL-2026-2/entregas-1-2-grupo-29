# Contratos de interfaz

Esta carpeta guarda los contratos de interfaz entre los módulos de Paperless (por ejemplo, el contrato JSON/OpenAPI del servicio OCR, el esquema del modelo relacional SQL y la matriz de roles y permisos).

## Reglas

1. **Versionado:** cada contrato es un archivo de texto en esta carpeta y cambia solo mediante Pull Request.
2. **Congelamiento:** al cerrar el diseño (`H2`) los contratos se congelan; además, se congelan al menos 48 horas antes de ensamblar los módulos que los usan.
3. **Cambios posteriores:** exigen la revisión de quien produce el contrato y de quien lo consume, y deben citar el requisito afectado en el mensaje del commit.
4. **Pruebas:** los contratos se verifican en cada Pull Request (ver `.github/PULL_REQUEST_TEMPLATE.md`).

Esta regla forma parte de la gestión de la configuración del PMP (cláusula 8.4, en la wiki).

> Todavía no hay contratos publicados: se agregarán durante la actividad `[ACT-03]` (diseño arquitectónico).
