# Diagnóstico Automatizado I (IB039)

**Universidad Iberoamericana Ciudad de México · Ingeniería Biomédica · Primavera 2027**
Profesores: Oscar Yáñez Suárez y Erik René Bojorges Valdez

Materiales del curso: aprendizaje automático para el diagnóstico asistido por computadora,
con bases de datos clínicas reales.

**[Guía del curso (PDF)](guia/guia_diagnostico_automatizado.pdf)**: calendario de las 48
sesiones, prácticas, proyectos y criterios de evaluación.

## Cómo usar los materiales

* **Presentaciones**: se abren en el navegador. Flechas o espacio para avanzar,
  **F** pantalla completa; para imprimir, Ctrl+P.
* **Cuadernos**: se ejecutan en **Google Colab** con el botón *Abrir en Colab* de la primera
  celda. Guarda una copia en tu Drive (*Archivo → Guardar una copia en Drive*) antes de
  trabajar.
* **Prácticas**: enunciado en PDF y cuaderno inicial. Los reportes se escriben con la
  [plantilla LaTeX](practicas/plantilla_reporte.zip) (súbela tal cual a Overleaf).

## Materiales por semana

<details>
<summary><b>Semana 1</b> — Bienvenida — el diagnóstico como problema de datos · Python para datos clínicos · Práctica 1</summary>

| Sesión | Tema | Materiales |
|---|---|---|
| 1 | Bienvenida — el diagnóstico como problema de datos | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem01_s1.html) · [cuaderno](cuadernos/c01_primer_contacto_alumno.ipynb) |
| 2 | Python para datos clínicos | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem01_s2.html) · [cuaderno](cuadernos/c02_python_datos_clinicos_alumno.ipynb) |
| 3 | Práctica 1 · Mirando los datos | [enunciado PDF](practicas/p01_mirando_los_datos.pdf) · [cuaderno inicial](practicas/p01_mirando_los_datos_alumno.ipynb) |

</details>

<details>
<summary><b>Semana 2</b> — Teorema de Bayes en diagnóstico · Decidir con costos y estimar con datos · Práctica 2</summary>

| Sesión | Tema | Materiales |
|---|---|---|
| 1 | Teorema de Bayes en diagnóstico | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem02_s1.html) · [cuaderno](cuadernos/c03_bayes_diagnostico_alumno.ipynb) |
| 2 | Decidir con costos y estimar con datos | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem02_s2.html) · [cuaderno](cuadernos/c04_costos_verosimilitud_naive_bayes_alumno.ipynb) |
| 3 | Práctica 2 · Un clasificador bayesiano desde cero | [enunciado PDF](practicas/p02_naive_bayes_desde_cero.pdf) · [cuaderno inicial](practicas/p02_naive_bayes_desde_cero_alumno.ipynb) |

</details>

<details>
<summary><b>Semana 3</b> — Bases de datos públicas para diagnóstico · ¿Qué tan bien funciona? Estrategias de validación · Práctica 3</summary>

| Sesión | Tema | Materiales |
|---|---|---|
| 1 | Bases de datos públicas para diagnóstico | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem03_s1.html) · [cuaderno](cuadernos/c05_bases_publicas_alumno.ipynb) |
| 2 | ¿Qué tan bien funciona? Estrategias de validación | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem03_s2.html) · [cuaderno](cuadernos/c06_estrategias_validacion_alumno.ipynb) |
| 3 | Práctica 3 · Particionar sin hacer trampa | [enunciado PDF](practicas/p03_particionar_sin_trampa.pdf) · [cuaderno inicial](practicas/p03_particionar_sin_trampa_alumno.ipynb) |

</details>

<details open>
<summary><b>Semana 4</b> — Matriz de confusión e índices de desempeño · La curva ROC · Práctica 4</summary>

| Sesión | Tema | Materiales |
|---|---|---|
| 1 | Matriz de confusión e índices de desempeño | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem04_s1.html) · [cuaderno](cuadernos/c07_matriz_confusion_alumno.ipynb) |
| 2 | La curva ROC | [presentación](https://oscarys.github.io/diagnostico-automatizado/presentaciones/sem04_s2.html) · [cuaderno](cuadernos/c08_curva_roc_alumno.ipynb) |
| 3 | Práctica 4 · Evaluar el clasificador propio | [enunciado PDF](practicas/p04_evaluar_clasificador.pdf) · [cuaderno inicial](practicas/p04_evaluar_clasificador_alumno.ipynb) |

</details>

## Proyectos

* **[Proyecto 1 · Diagnóstico interpretable](proyectos/proyecto1_diagnostico_interpretable.pdf)** — semanas 4 a 8, 10 % de la calificación final

Todos los archivos están también en las carpetas [`presentaciones/`](presentaciones/),
[`cuadernos/`](cuadernos/), [`practicas/`](practicas/) y [`proyectos/`](proyectos/).

## Datos

Los cuadernos descargan cada base de datos de su fuente original; si no hay conexión usan
la copia de [`datos/`](datos/). La excepción son los latidos de la MIT-BIH, que se leen ya
procesados de `datos/`. Fuentes, licencias y forma de citar en
[`datos/LEEME.md`](datos/LEEME.md).

## Licencia

El código y los materiales se distribuyen bajo GPL-3.0-or-later. Las bases de datos
conservan la licencia de su fuente original.
