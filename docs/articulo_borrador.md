# Sistema Integrado de Control y Diccionarios de Datos en Python para Automatizacion Industrial

## Resumen
Este trabajo presenta el diseno e implementacion de un sistema integrado en Python desarrollado bajo la metodologia de Aprendizaje Basado en Retos (ABR) para el curso Lenguajes Interpretados (202037696) de la UNAD. El sistema articula un menu principal con modulos de control de bombeo hidroelectrico, consulta segura de registros del sensor BME680 y optimizacion del filtrado de ruido termico para transductores RTD PT100, reduciendo la complejidad algoritmica del filtro de O(N^2) a O(N) con una disminucion del 99,90 %% en el tiempo de ejecucion para 10.000 lecturas.

## Introduccion
La automatizacion industrial requiere software modular, mantenible y eficiente para supervisar variables de proceso, interpretar mapas de registros de sensores y procesar senales continuas sin cuellos de botella computacionales. En entornos academicos y operativos, los lenguajes interpretados como Python facilitan la integracion rapida de logica de control y estructuras de datos, pero exigen buenas practicas de diseno algoritmico y control de calidad para evitar degradaciones de rendimiento al escalar el volumen de datos.

## Metodologia
El proyecto se estructuro de forma modular en Python (3.10 o superior) con un punto de entrada en src/main.py que integra tres componentes principales:
- Control de bombeo (src/control/bombeo.py): simula la logica de operacion y detencion de ciclos segun niveles y condiciones de sensor.
- Diccionario de datos BME680 (src/datos/mapa_bme680.py): centraliza los registros del sensor y gestiona consultas seguras e interactivas con control de intentos.
- Optimizacion de filtro PT100 (src/optimizacion/filtro_pt100.py y benchmark.py): valida el rango operativo del PT100 (-200,0 C a 850,0 C) y calcula el promedio movil acumulado mediante suma acumulada en lugar de recalcular sumas repetitivas.

La validacion funcional se realizo mediante pruebas unitarias con unittest, y el rendimiento se evaluo en Google Colab sobre 10.000 lecturas comparando el enfoque cuadratico original frente a la version optimizada mediante time.perf_counter() y %%timeit.

## Resultados y Discusion
Las pruebas automatizadas verificaron el comportamiento esperado de los modulos de bombeo, consulta de registros del BME680, equivalencia numerica del filtro PT100 y validacion de rango de temperatura. En el escenario de 10.000 lecturas del transductor PT100, pasar de complejidad O(N^2) (aproximadamente 50 millones de sumas) a O(N) (10.000 sumas) redujo el tiempo medido con time.perf_counter() de 2861,818 ms a 2,931 ms (99,90 %% menos) y con %%timeit logro una reduccion del 99,94 %%. Estos resultados confirman que la seleccion de estructuras y acumuladores adecuados impacta directamente la eficiencia sin alterar los resultados funcionales.

## Conclusiones
La integracion modular en Python permitio consolidar herramientas de control, consulta de registros y procesamiento de senales en una arquitectura clara y verificable mediante pruebas unitarias. La optimizacion algoritmica del filtro PT100 demostro mejoras sustanciales en tiempo de CPU y numero de operaciones, sentando una base solida para futuras ampliaciones de adquisicion de datos y supervision industrial.

## Parrafo DUA
Desde el Diseno Universal para el Aprendizaje (DUA), este recurso ofrece multiples formas de representacion al combinar codigo comentado, diagramas de flujo conceptuales y metricas tabuladas de rendimiento. Favorece la implicacion mediante retos practicos y experimentacion directa con benchmarks reales sobre datos de sensores. Asimismo, admite diversas formas de accion y expresion al permitir explorar la logica modulo por modulo, ejecutar pruebas automatizadas y documentar hallazgos con criterios claros de estilo y calidad.
