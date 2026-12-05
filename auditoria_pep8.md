# Auditoría PEP 8 — Grupo 5

- **Auditor:** Juan Carlos Herrera Pertuz (@Juancher)
- **Repositorio:** `Luisa9021/202037696_Grupo5` (rama `main`)
- **Alcance revisado:** `src/`, `tests/` y `requirements.txt`
- **Estándar / herramienta:** PEP 8 / `flake8`

## 1. Criterios evaluados

- **Sangría (`E1xx`):** 4 espacios por nivel, sin tabulaciones.
- **Longitud de línea (`E501`):** máximo 79 caracteres.
- **Líneas en blanco (`E301`, `E302`, `E303`, `E305`):** dos líneas entre
  funciones o clases de nivel superior y antes del bloque principal.
- **Espacios en operadores y comas (`E225`, `E231`, `E251`).**
- **Importaciones y variables (`F401`, `F841`):** sin importaciones ni
  variables sin uso.
- **Nomenclatura:** variables y funciones en `snake_case`.
- **Consistencia ortográfica:** docstrings y comentarios con las mismas
  tildes que los mensajes que imprime el sistema.

## 2. Hallazgos y acciones

| Archivo | Regla | Hallazgo | Acción aplicada | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `tests/test_sistema.py` | `E117` | El cuerpo de `test_validar_rango_pt100` tenía 12 espacios en lugar de 8 (sobre-indentado) | Reindentado a 4 espacios por nivel | Corregido |
| `tests/test_sistema.py` | `E305` | Una sola línea en blanco antes de `if __name__ == "__main__":` | Se agregaron dos líneas en blanco | Corregido |
| `src/` (6 módulos `.py`), `tests/test_sistema.py` y `requirements.txt` | Ortografía | Docstrings y comentarios sin tildes ("hidroelectrico", "termico", "version", "medicion"), mientras los mensajes de salida sí las llevan | Se agregaron las tildes; los identificadores de código se mantienen sin tildes | Corregido |

El resto de los módulos (`main.py`, `bombeo.py`, `mapa_bme680.py`,
`benchmark.py`, `filtro_pt100.py`) no presentó infracciones de longitud de
línea, sangría ni nomenclatura.

## 3. Verificación

    pip install flake8
    flake8 src tests

Resultado después de las correcciones: sin salida (0 errores).

    python -m unittest discover -s tests -t .

Resultado: `Ran 9 tests ... OK`.
