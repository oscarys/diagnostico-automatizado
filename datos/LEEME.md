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

## cleveland.csv — Heart Disease (Cleveland)

303 pacientes enviados a angiografía coronaria. Se conservan los **códigos numéricos** de UCI
(convertirlos en etiquetas es parte del cuaderno 02); los faltantes (`?` en el original) son
celdas vacías.

| Columna | Original | Significado |
|---|---|---|
| edad | age | años |
| sexo | sex | 1 hombre, 0 mujer |
| tipo_dolor | cp | 1 angina típica, 2 angina atípica, 3 dolor no anginoso, 4 asintomático |
| presion_reposo | trestbps | presión arterial en reposo (mm Hg) |
| colesterol | chol | colesterol sérico (mg/dL) |
| glucosa_alta | fbs | glucosa en ayunas > 120 mg/dL (1 sí, 0 no) |
| ecg_reposo | restecg | 0 normal, 1 anormalidad ST-T, 2 hipertrofia ventricular izquierda |
| fc_max | thalach | frecuencia cardiaca máxima alcanzada |
| angina_ejercicio | exang | angina inducida por ejercicio (1 sí, 0 no) |
| depresion_st | oldpeak | depresión del ST inducida por ejercicio respecto al reposo |
| pendiente_st | slope | pendiente del ST en el pico de ejercicio: 1 ascendente, 2 plana, 3 descendente |
| vasos_coloreados | ca | vasos principales coloreados por fluoroscopia (0–3) |
| talio | thal | 3 normal, 6 defecto fijo, 7 defecto reversible |
| diagnostico_num | num | 0 sin enfermedad; 1–4 con enfermedad |
| enfermedad | — | 1 si diagnostico_num > 0 |

* Fuente: UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/45
* Licencia: Creative Commons Attribution 4.0 International (CC BY 4.0)
* Cita: Janosi, A., Steinbrunn, W., Pfisterer, M. y Detrano, R. (1989). *Heart Disease*
  [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X
