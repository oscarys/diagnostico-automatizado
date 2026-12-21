# Bases de datos del curso

Copias de respaldo en CSV. Cada cuaderno intenta primero la fuente original.

## wisconsin.csv — Breast Cancer Wisconsin (Diagnostic)

569 biopsias por aspiración con aguja fina; 30 rasgos de los núcleos celulares y el
diagnóstico (`M` maligno, `B` benigno). Los nombres de columna están en español:

* `<rasgo>_prom`: promedio sobre los núcleos de la imagen
* `<rasgo>_ee`: error estándar
* `<rasgo>_peor`: media de los tres valores más grandes

con rasgo ∈ radio, textura, perimetro, area, suavidad, compacidad, concavidad,
puntos_concavos, simetria, dimension_fractal.

* Fuente: UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/17
* Licencia: Creative Commons Attribution 4.0 International (CC BY 4.0)
* Cita: Wolberg, W., Mangasarian, O., Street, N. y Street, W. (1993). *Breast Cancer
  Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository.
  https://doi.org/10.24432/C5DW2B
