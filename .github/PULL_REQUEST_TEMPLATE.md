## Qué cambia y por qué

<!-- Una o dos frases. Enlaza el requisito o la actividad: Closes #NN -->

## Módulo y requisitos afectados

- Módulo: `[MOD-XX]`
- Requisitos: `[RF-XX]` / `[RNF-XX]`

## Lista de verificación

- [ ] **Contratos de interfaz:** el cambio respeta el contrato versionado en `docs/contracts/`, o el contrato se actualizó y lo revisó quien lo consume.
- [ ] **Migraciones SQL:** se ejecutan en orden sobre una base de datos de pruebas vacía y no dejan columnas obligatorias sin valor por defecto.
- [ ] **Datos de prueba:** se probó con el conjunto estándar (incluye un PDF de varias páginas y un fallo simulado del servicio OCR).
- [ ] **Pruebas:** hay pruebas unitarias y, si toca una interfaz, pruebas de contrato.
- [ ] **Seguridad:** si toca autenticación, roles o auditoría, se probó un intento de acceso no autorizado.
- [ ] **Revisión por pares:** la revisó una persona distinta de quien la escribió, con comentarios en este Pull Request.
- [ ] **Documentación:** se actualizó la wiki o el README si cambió el comportamiento o una decisión.
