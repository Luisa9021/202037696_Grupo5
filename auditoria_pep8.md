# Auditoría PEP 8 — Grupo 5

- **Auditor:** Juan Carlos Herrera Pertuz
- **Repositorio:** `Luisa9021/202037696_Grupo5` (rama `principal`)
- **Alcance revisado:** `src/` y `pruebas/` (incluyendo lógica de control INA219[cite: 3, 6] y mapeo de registros SDM630[cite: 11, 15])
- **Estándar / Herramienta:** PEP 8 / `flake8`

## 1. Criterios evaluados bajo PEP 8 y `flake8`

- **Sangría y espacios (`E1xx`, `W191`, `W291`, `W292`, `W293`):** uso de 4 espacios por nivel de indentación, sin tabulaciones mezcladas ni espacios en blanco al final de línea.
- **Longitud de línea (`E501`):** líneas limitadas a un máximo de 79 caracteres.
- **Líneas en blanco (`E301`, `E302`, `E303`, `E305`):** separación adecuada entre funciones, clases y bloques principales.
- **Espaciado en operadores y expresiones (`E225`, `E231`, `E251`):** espacios consistentes alrededor de operadores y tras comas/dos puntos.
- **Importaciones y variables (`F401`, `F841`, `E402`):** ausencia de importaciones no utilizadas o variables asignadas sin uso.

## 2. Resumen de hallazgos y acciones

| Archivo / Módulo | Regla / Categoría | Observación de estilo / calidad | Acción recomendada / aplicada | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `src/` (módulos de control y datos) | `E501` / `E302` / `W292` | Revisión de longitud de línea, separación de bloques y salto de línea final | Ajustar líneas largas, espaciado y fin de archivo a PEP 8 | Revisado |
| `pruebas/` (scripts de prueba y validación) | `E302` / `F401` / `W291` | Verificación de estructura de funciones de prueba y limpieza de espacios/imports | Estandarizar formato según `flake8` | Revisado |

## 3. Ejecución y verificación con `flake8`

Para registrar la salida literal de tu entorno local o de CI, ejecuta:

```bash
flake8 src pruebas --statistics --show-source
