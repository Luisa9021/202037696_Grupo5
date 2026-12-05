# Revisión de calidad: Ortografía, redacción y formato

- **Rol:** Revisora de Calidad
- **Responsable:** Valentina Jazmín Castro Soto
- **Archivo revisado:** `docs/article_final.md`

## 1. Respuestas de revisión general
- **Ortografía y tildes:** Se encontraron errores de escritura y falta de tildes en el archivo revisado, como *ya Distancia*, *articulo*, *algoritmica*, *metricas* y *Roldan*.
- **Formato Markdown y espacios:** Faltan espacios después de `#` y `##` en algunos encabezados (`#Sistema`, `##Resumen`, `##I. Introducción`, `##II. Metodología`, `##III. Resultados y Discusión`), además de faltar espacio tras `**Palabras clave:**`.
- **Coherencia de datos:** En la tabla de resultados figura `2931 ms` para el código optimizado con `time.perf_counter()`, mientras que en el resumen se indica `2,931 ms` (una reducción del 99,90 %, no un aumento).

## 2. Correcciones puntuales (Original -> Corrección)
| Sección | Texto original | Corrección | Motivo |
| :--- | :--- | :--- | :--- |
| Encabezado | `#Sistema integrado...` | `# Sistema integrado...` | Formato Markdown (espacio tras `#`) |
| Encabezado | `Universidad Nacional Abierta ya Distancia` | `Universidad Nacional Abierta y a Distancia` | Ortografía y separación |
| Resumen | `Este articulo presenta...` | `Este artículo presenta...` | Falta de tilde |
| Resumen | `**Palabras clave:**Python` | `**Palabras clave:** Python` | Falta de espacio |
| Títulos | `##Resumen` / `##I. Introducción` | `## Resumen` / `## I. Introducción` | Formato Markdown (espacio tras `##`) |
| Resultados (Tabla) | `2931 ms` | `2,931 ms` | Coherencia numérica (coma decimal) |
| Metodología | `Roldan Blay` | `Roldán Blay` | Falta de tilde |
