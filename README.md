# Diagnóstico Automatizado I (IB039)

**Universidad Iberoamericana Ciudad de México · Ingeniería Biomédica · Primavera 2027**
Profesores: Oscar Yáñez Suárez y Erik René Bojorges Valdez

Materiales del curso: aprendizaje automático para el diagnóstico asistido por computadora,
con bases de datos clínicas reales.

## Guía del curso

[guia/guia_diagnostico_automatizado.pdf](guia/guia_diagnostico_automatizado.pdf): calendario
de las 48 sesiones, prácticas, proyectos y criterios de evaluación.

## Cuadernos

Todos los cuadernos se ejecutan en **Google Colab**: abre el cuaderno en
[`cuadernos/`](cuadernos/) y usa el botón *Abrir en Colab* de la primera celda. Guarda una
copia en tu Drive (*Archivo → Guardar una copia en Drive*) antes de trabajar.

| Semana · sesión | Cuaderno |
|---|---|
| 1 · 1 | [Primer contacto: Colab y un primer clasificador](cuadernos/c01_primer_contacto_alumno.ipynb) |
| 1 · 2 | [Python para datos clínicos](cuadernos/c02_python_datos_clinicos_alumno.ipynb) |
| 2 · 1 | [Teorema de Bayes en diagnóstico](cuadernos/c03_bayes_diagnostico_alumno.ipynb) |
| 2 · 2 | [Costos, máxima verosimilitud y Naïve Bayes](cuadernos/c04_costos_verosimilitud_naive_bayes_alumno.ipynb) |
| 3 · 1 | [Bases de datos públicas para diagnóstico](cuadernos/c05_bases_publicas_alumno.ipynb) |
| 3 · 2 | [Estrategias de validación](cuadernos/c06_estrategias_validacion_alumno.ipynb) |

## Presentaciones

| Semana · sesión | Presentación |
|---|---|
| 1 · 1 | [Diagnóstico Automatizado I: bienvenida](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem01_s1.html) |
| 1 · 2 | [Python para datos clínicos](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem01_s2.html) |
| 2 · 1 | [Teorema de Bayes en diagnóstico](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem02_s1.html) |
| 2 · 2 | [Decidir con costos y estimar con datos](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem02_s2.html) |
| 3 · 1 | [Bases de datos públicas para diagnóstico](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem03_s1.html) |
| 3 · 2 | [¿Qué tan bien funciona? Estrategias de validación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem03_s2.html) |

Teclas: flechas o espacio para avanzar, **F** pantalla completa. Para imprimir, Ctrl+P.

## Prácticas de laboratorio

Cada práctica tiene un enunciado en PDF y un cuaderno inicial para Colab. Los reportes se
escriben con la [plantilla LaTeX](practicas/plantilla_reporte.zip) (súbela tal cual a Overleaf).

| Práctica | Enunciado | Cuaderno inicial |
|---|---|---|
| 1 · Mirando los datos | [PDF](practicas/p01_mirando_los_datos.pdf) | [cuaderno](practicas/p01_mirando_los_datos_alumno.ipynb) |
| 2 · Un clasificador bayesiano desde cero | [PDF](practicas/p02_naive_bayes_desde_cero.pdf) | [cuaderno](practicas/p02_naive_bayes_desde_cero_alumno.ipynb) |
| 3 · Particionar sin hacer trampa | [PDF](practicas/p03_particionar_sin_trampa.pdf) | [cuaderno](practicas/p03_particionar_sin_trampa_alumno.ipynb) |

## Datos

Los cuadernos descargan cada base de datos de su fuente original; si no hay conexión usan
la copia de [`datos/`](datos/). La excepción son los latidos de la MIT-BIH, que se leen ya
procesados de `datos/`. Fuentes, licencias y forma de citar en
[`datos/LEEME.md`](datos/LEEME.md).

## Licencia

El código y los materiales se distribuyen bajo GPL-3.0-or-later. Las bases de datos
conservan la licencia de su fuente original.
