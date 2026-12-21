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

## pima.csv — Pima Indians Diabetes

768 mujeres de ascendencia pima, de 21 años o más, con su estado diabético (criterio de la
OMS) a los cinco años del examen. **Los ceros imposibles se conservan a propósito**: en
`glucosa` (5), `presion_diastolica` (35), `pliegue_triceps` (227), `insulina` (374) e `imc` (11)
un cero significa «no se midió». Descubrirlo y decidir qué hacer es parte del curso.

| Columna | Original | Significado |
|---|---|---|
| embarazos | Pregnancies | número de embarazos |
| glucosa | Glucose | glucosa plasmática a 2 h en prueba oral de tolerancia (mg/dL) |
| presion_diastolica | BloodPressure | presión diastólica (mm Hg) |
| pliegue_triceps | SkinThickness | pliegue cutáneo del tríceps (mm) |
| insulina | Insulin | insulina sérica a 2 h (µU/mL) |
| imc | BMI | índice de masa corporal (kg/m²) |
| pedigri_diabetes | DiabetesPedigreeFunction | índice de antecedentes familiares de diabetes |
| edad | Age | años |
| diabetes | Outcome | 1 diabetes, 0 no |

* Fuente: National Institute of Diabetes and Digestive and Kidney Diseases (NIDDK); donada al
  UCI Machine Learning Repository por V. Sigillito (1990).
  * Copia tomada de Kaggle: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
  * También en OpenML, que es la fuente que el cuaderno intenta primero:
    https://www.openml.org/d/37
  * No confundir con *Diabetes prediction dataset* de Kaggle (100 000 registros, con HbA1c y
    tabaquismo): es otra base.
* Licencia: el archivo original no declara una licencia explícita; se distribuye aquí sólo con
  fines docentes y citando su origen.
* Cita: Smith, J. W., Everhart, J. E., Dickson, W. C., Knowler, W. C. y Johannes, R. S. (1988).
  Using the ADAP learning algorithm to forecast the onset of diabetes mellitus. *Proceedings of
  the Annual Symposium on Computer Application in Medical Care*, 261–265.
  https://pmc.ncbi.nlm.nih.gov/articles/PMC2245318/

## mitbih_latidos.csv.gz — Latidos de la MIT-BIH Arrhythmia Database

Una fila por latido anotado de 44 registros de 30 min (100 637 latidos, 43 pacientes), listos
para clasificar. pandas lo lee directamente: `pd.read_csv("mitbih_latidos.csv.gz")`.

Cómo se preparó (el programa está en el repositorio de fuentes del curso):

* Se excluyen los cuatro registros con marcapasos (102, 104, 107, 217).
* Derivación MLII, filtrada de 0.5 a 40 Hz (Butterworth de 2.º orden, ida y vuelta).
* Las anotaciones se agrupan en las cinco clases AAMI: **N** normales y bloqueos de rama
  (N, L, R, e, j), **S** supraventriculares (A, a, J, S), **V** ventriculares (V, E),
  **F** fusión (F) y **Q** desconocidos (f, Q). Hay N 90 035, V 7 006, S 2 779, F 802 y Q 15.
* Se descartan los latidos junto a un intervalo RR mayor de 10 s (huecos de anotación).

| Columna | Significado |
|---|---|
| registro | número de registro de la MIT-BIH |
| paciente | sujeto; los registros 201 y 202 son de la misma persona y comparten `paciente` = 201 |
| muestra | posición del latido en el registro (muestras a 360 Hz) |
| simbolo | anotación original de la MIT-BIH |
| clase | clase AAMI: N, S, V, F, Q |
| rr_previo, rr_siguiente | intervalos RR anterior y siguiente (s) |
| rr_local | promedio de los 10 RR anteriores (s) |
| rr_relativo | rr_previo / rr_local; un latido prematuro da valores menores que 1 |
| amp_max, amp_min | máximo y mínimo en ±60 ms alrededor de la anotación (mV) |
| ancho_qrs_ms | ancho de la región que supera la mitad del pico absoluto (ms) |
| area_qrs | área del valor absoluto en ±60 ms (mV·s) |
| pendiente_max | pendiente absoluta máxima en ±60 ms (mV/s) |
| corr_plantilla | correlación con el latido mediano **del mismo registro** |

Ojo: cada paciente aporta cientos o miles de latidos, y `corr_plantilla` depende del propio
registro. Validar mezclando latidos de un mismo paciente entre entrenamiento y prueba da
resultados demasiado optimistas; ése es el tema de la práctica 3.

* Fuente: PhysioNet, https://physionet.org/content/mitdb/1.0.0/
* Licencia: Open Data Commons Attribution License v1.0 (ODC-By 1.0)
* Citas: Moody, G. B. y Mark, R. G. (2001). The impact of the MIT-BIH Arrhythmia Database.
  *IEEE Engineering in Medicine and Biology Magazine*, 20(3), 45–50.
  Moody, G. B. y Mark, R. G. (2005). *MIT-BIH Arrhythmia Database* (versión 1.0.0). PhysioNet.
  https://doi.org/10.13026/C2F305.
  Goldberger, A. L. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*,
  101(23), e215–e220.
