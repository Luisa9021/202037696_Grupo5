# Sistema integrado de control y diccionarios de datos en Python para automatización industrial

Luisa Viviana Rueda Ayala (Cód. 1081802167), Juan Carlos Herrera Pertuz, Elkin Javier Díaz Pertuz y Valentina Jazmín Castro Soto

## Resumen

Este artículo presenta el diseño y la integración, bajo la metodología de Aprendizaje Basado en Retos (ABR), de un sistema en Python para el curso Lenguajes Interpretados (202037696) de la UNAD. Un menú principal articula tres módulos: control de bombeo hidroeléctrico, consulta segura de registros del sensor BME680 y filtrado de ruido térmico para transductores RTD PT100. El código se unificó bajo PEP 8 y se verificó con pruebas automáticas. La optimización del filtro, de complejidad O(N²) a O(N), redujo el tiempo de CPU de 2861,818 ms a 2,931 ms (99,90 %) con 10.000 lecturas, sin alterar los resultados.

**Palabras clave:** Python, PEP 8, GitHub, eficiencia algorítmica, automatización industrial.

## I. Introducción

La automatización industrial requiere software modular, mantenible y eficiente para supervisar variables de proceso, interpretar registros de sensores y procesar señales continuas sin cuellos de botella. En equipos con recursos de cómputo limitados, un algoritmo ineficiente consume procesador y energía y puede retrasar la respuesta de un lazo de control, y el código escrito por partes y sin una convención común es difícil de mantener. El reto fue consolidar tres piezas independientes en un sistema coherente, versionado y medible: el control de nivel de un tanque con bomba, la consulta de registros del BME680 mediante diccionarios y el filtrado de lecturas de un PT100, cuyo rango de medición va de −200 a 850 °C (International Electrotechnical Commission [IEC], 2022). El objetivo es evaluar su validez y eficiencia frente a PEP 8 (van Rossum et al., 2001) y a métricas de tiempo de CPU.

## II. Metodología

Se aplicó el ABR: cada tarea planteó un reto industrial que se resolvió, se midió y se documentó, y la Tarea 5 los consolida. El sistema se estructuró en Python 3.10 o superior, con un punto de entrada (`src/main.py`) que integra los módulos de control de bombeo, el diccionario del BME680 con consulta mediante `.get()` y límite de intentos, y el filtro PT100 con validación de rango y suma acumulada. El código se alojó en el repositorio público 202037696_Grupo5 de GitHub, con commits descriptivos de los integrantes del grupo, cuya trazabilidad consta en la gráfica de Contributors. Se normalizó el estilo con PEP 8: sangría de 4 espacios, `snake_case`, constantes con nombre, docstrings y líneas de máximo 79 caracteres. La validación funcional se hizo con pruebas automáticas con `unittest`, y el rendimiento se midió en Google Colab (Departamento de Ingeniería Eléctrica & Roldan Blay, 2021) con `time.perf_counter()` y `%timeit`, comparando la versión cuadrática original con la optimizada.

## III. Resultados y Discusión

Las pruebas verificaron el comportamiento de los módulos de bombeo y de consulta del BME680, la validación del rango del PT100 y la equivalencia numérica entre el filtro original y el optimizado. El rendimiento se midió con 10.000 lecturas:

| Método de medición | Código original | Código optimizado | Reducción |
|---|---|---|---|
| `time.perf_counter()` | 2861,818 ms | 2,931 ms | 99,90 % |
| `%timeit` (3 rondas) | 3,52 s ± 862 ms | 2,07 ms ± 357 µs | 99,94 % |

*Tabla 1. Tiempos de CPU del filtro PT100 antes y después de la optimización.*

El algoritmo original recalculaba la suma desde cero en cada lectura (unas 50 millones de sumas, O(N²)); el optimizado mantiene una suma acumulada y hace 10.000 sumas, O(N). El tiempo bajó unas 976 veces, frente a unas 5.000 veces menos sumas. Esa diferencia sugiere que, en la versión optimizada, domina el costo constante de cada vuelta (agregar a la lista y dividir). La dispersión del original (± 862 ms) refleja la variabilidad de Colab, un entorno compartido, por lo que las cifras absolutas deben repetirse en el hardware real antes de desplegar el filtro. En planta, esta eficiencia permite procesar cada lectura en tiempo real sin saturar el procesador, y la alerta de rango protege ante valores fuera de −200 a 850 °C (IEC, 2022).

## IV. Conclusiones

La integración modular consolidó tres módulos independientes en un repositorio único, versionado y verificable con pruebas automáticas. La normalización bajo PEP 8 (van Rossum et al., 2001) unificó el estilo y eliminó números sueltos y variables globales. La optimización redujo el tiempo de CPU de 2861,818 ms a 2,931 ms sin alterar los resultados, lo que indica que el cuello de botella estaba en el algoritmo y no en el hardware. Como limitaciones, los módulos corresponden a escenarios industriales distintos y las mediciones se hicieron en la nube, por lo que se recomienda validar en el equipo de planta.

## Reflexión DUA

Bajo el marco del Diseño Universal para el Aprendizaje (CAST, 2024), la arquitectura buscó ser accesible y flexible para operarios con distintas capacidades: los umbrales y límites son constantes con nombre y parámetros configurables en lugar de valores fijos, el menú numérico ofrece una única acción por opción, y cada estado (falla, nivel bajo, alerta de rango, intentos restantes) se comunica con mensajes claros en español.

## Referencias

Departamento de Ingeniería Eléctrica & Roldan Blay. (2021). *Google Colaboratory*. https://colab.research.google.com/

International Electrotechnical Commission. (2022). *Industrial platinum resistance thermometers and platinum temperature sensors* (IEC 60751). IEC.

Python Software Foundation. (s. f.). *PEP 8 – Style guide for Python code*. https://peps.python.org/pep-0008/

Python Software Foundation. (s. f.). *unittest — Unit testing framework*. https://docs.python.org/3/library/unittest.html

Universidad Nacional Abierta y a Distancia. (2026). *Guía de aprendizaje – Tarea 5: Proyecto en GitHub y Artículo de Sustentación (Curso Lenguajes Interpretados, código 202037696)*. UNAD.

van Rossum, G., Warsaw, B., & Coghlan, N. (2001). *PEP 8 – Style guide for Python code*. Python Software Foundation. https://peps.python.org/pep-0008/
