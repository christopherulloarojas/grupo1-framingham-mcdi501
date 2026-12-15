# Factores de riesgo de enfermedad coronaria a 10 años (Framingham)

Proyecto grupal de la asignatura **MCDI501: Estadística Computacional para la Toma de Decisiones**
(Magíster en Ciencia de Datos e Inteligencia Artificial, Universidad Andrés Bello).

Docente: Jean Paul Maidana González.

- **Sumativa 1 (Fase 2):** análisis exploratorio e inferencial. Carpeta `S1/`.
- **Sumativa 2 (Fase 3):** validación, simulación y remuestreo de los resultados de la S1. Carpeta `S2/`.
- **Sumativa 3 (Fase 4):** imputación de faltantes, regresión logística y bootstrap del modelo, usando los resultados
  de la S1 y la S2. Carpeta `S3/`.

**Video de la presentación de la S3:** [ver en Microsoft Stream](https://uandresbelloedu-my.sharepoint.com/:v:/g/personal/b_cerdamella_uandresbello_edu/IQDs9O3cbMGAS5epQIlywNZnAThBzF_UvwQZVrg6t0p6xLI?e=8gysPm)

## Integrantes

| Integrante | Aporte en la Sumativa 1 | Aporte en la Sumativa 2 | Aporte en la Sumativa 3 |
|---|---|---|---|
| Christopher Ulloa | Estructura del repositorio, configuración y carga de datos, conclusiones e integración del informe | Simulación Monte Carlo (sección 4), README y pull request final | Impacto de la imputación (Parte 3), conclusiones integradas, exportación de resultados, informe final, README y pull request final |
| Brian Cerda | Preparación de datos: diccionario, faltantes, duplicados, inconsistencias, atípicos y reporte de calidad | Reorganización del repositorio en `S1/` y `S2/` y análisis de robustez (sección 5) | Configuración e insumos de la S1 y la S2 (sección 0) e imputación por regresión con comparación de estrategias (Parte 1) |
| Kattia Espinoza | Análisis exploratorio: estadística descriptiva, distribuciones, correlaciones y análisis bivariado | Configuración y bootstrap (secciones 0 y 1), reporte de resultados validados y conclusión (secciones 6 y 7) | Preparación de datos, ponderación de clases, elección de la presión por VIF y tres modelos logísticos (secciones 2.1 y 2.2) |
| Karla Martínez | Inferencia: estimación con intervalos de confianza y pruebas de hipótesis | Permutaciones y correlaciones (secciones 2 y 3) e informe técnico | Bootstrap del modelo final, diagnóstico de supuestos y desempeño predictivo (secciones 2.3 a 2.5) |

## Problema

Con información que se mide en un control de salud habitual, ¿qué factores se asocian al desarrollo de enfermedad
coronaria (CHD) en los próximos 10 años, de modo de decidir a quién priorizar en prevención?

## Dataset

*Logistic regression To predict heart disease* (Kaggle, 2019), basado en el estudio cardiovascular de Framingham:
4.238 personas y 16 variables. Las definiciones de las variables se contrastaron con la documentación oficial de la
base docente del NHLBI. El archivo está en `data/` y lo usan los cuadernos de las tres sumativas.

## Estructura del repositorio

```
├── data/
│   └── framingham.csv                      # conjunto de datos original (compartido por S1 y S2)
├── S1/
│   ├── Sumativa1_Framingham_Codigo.ipynb   # análisis exploratorio e inferencial
│   ├── figuras/                            # figuras de la S1
│   ├── tablas/                             # tablas de la S1 (la S2 lee sus resultados desde aquí)
│   └── informe/
│       └── Sumativa1_Grupo_Framingham.pdf  # informe técnico de la S1
├── S2/
│   ├── Sumativa2_Framingham_Codigo.ipynb   # bootstrap, permutación, Monte Carlo y robustez
│   ├── figuras/                            # figuras de la S2
│   ├── tablas/                             # tablas de la S2 (CSV)
│   ├── resultados/
│   │   ├── resultados_validados_S2.csv     # reporte de resultados validados para la S3
│   │   └── resultados_validados_S2.md      # el mismo reporte con recomendaciones, legible en GitHub
│   └── informe/
│       └── Sumativa2_Grupo_Framingham.pdf  # informe técnico de la S2 
├── S3/
│   ├── Sumativa3_Framingham_Codigo.ipynb   # imputación, regresión logística, bootstrap y diagnóstico
│   ├── figuras/                            # figuras de la S3
│   ├── tablas/                             # tablas de la S3 (CSV)
│   ├── resultados/
│   │   ├── resultados_S3.csv               # cifras principales del modelo final
│   │   └── resultados_S3.md
│   └── informe/
│       └── Sumativa3_Grupo_Framingham.pdf  # informe final integrado (S1, S2 y S3)
├── requirements.txt
└── README.md
```

## Cómo reproducir el análisis

```bash
python -m venv .venv
.venv\Scripts\activate          # en Windows; en macOS o Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Luego abrir el cuaderno dentro de su carpeta (`S1/`, `S2/` o `S3/`) y ejecutar todas las celdas con
*Kernel → Restart & Run All*. Cada cuaderno se ejecuta desde su propia carpeta: lee los datos desde `../data/` y
regenera sus carpetas de figuras y tablas.

La S2 usa las tablas que exporta la S1 (`S1/tablas/`), y la S3 usa las de la S1 y los resultados validados de la S2
(`S2/resultados/` y `S2/tablas/`). Todas ya vienen en el repositorio. Si se modifica una fase, hay que ejecutar las
siguientes en orden.

`requirements.txt` fija las versiones exactas con las que se ejecutaron los cuadernos, compatibles con Python 3.10 a
3.13. Los tres usan la semilla 42, por lo que cualquier ejecución entrega las mismas cifras. El cuaderno de la S1 tarda
unos segundos, el de la S2 menos de un minuto y el de la S3 unos tres minutos.

## Sumativa 1

### Contenido del notebook

- Registro de correcciones de la formativa
0. Configuración y carga de datos
1. Preparación y calidad de los datos
2. Análisis exploratorio de datos
3. Estimación de parámetros (intervalos de confianza al 95 %: t de Student para las medias y Wald para la proporción)
4. Pruebas de hipótesis (t de Welch y χ² de independencia)
5. Síntesis de resultados y conclusión general

### Principales resultados

- La proporción estimada de personas que desarrolla CHD en 10 años es 15,2 % (IC 95 %: 14,1 % a 16,3 %).
- Quienes desarrollan CHD tienen en promedio 13,3 mmHg más de presión sistólica (IC 95 %: 11,1 a 15,5 mmHg;
  t de Welch, p < 0,001; d = 0,62).
- La hipertensión más que duplica el riesgo de CHD (χ², p < 0,001; OR = 2,68).
- El efecto del tabaquismo aparece solo al ajustar por edad (OR ajustado = 1,47), porque la edad actúa como variable de confusión.

### Correcciones de la formativa

El notebook incorpora la retroalimentación del docente. Cada cambio está marcado como **Corrección formativa** y la
versión anterior del código quedó comentada para mantener la trazabilidad.

- Intervalos de las medias con la t de Student (antes, z = 1,96); el IC de la diferencia de medias usa la t de Welch.
- El 95 % se presenta como propiedad del procedimiento y no como probabilidad de un intervalo en particular.
- Interpretación de la curtosis en la Tabla 3.
- `requirements.txt` con versiones exactas.

## Sumativa 2

### Contenido del notebook

0. Configuración, datos y lectura de los resultados de la S1 desde `S1/tablas/`
1. Bootstrap (10.000 remuestras, intervalos percentil y BCa) de la edad, la presión sistólica, la glucosa, la
   proporción de CHD, la diferencia de 13,3 mmHg y su d de Cohen, comparados con los intervalos clásicos de la S1
2. Pruebas de permutación (10.000 permutaciones) de la presión sistólica según CHD (diferencia de medias y t de
   Welch), de la asociación entre hipertensión y CHD y del tabaco
3. Intervalos bootstrap de cinco correlaciones, comparación con Spearman y clasificación en robustas o inestables
4. Simulación Monte Carlo de poblaciones de 1.000 personas con los parámetros de la S1: corrida piloto, convergencia
   (pendiente log-log, Geweke y cinco semillas), escenarios por tamaño y prevención, modelo en dos niveles con la
   incertidumbre de los parámetros y diagrama de tornado
5. Robustez: estimadores robustos, winsorización y jackknife, valores atípicos, faltantes, confusión por edad
   (Mantel-Haenszel) y datos sintéticos de glucosa para medir la cobertura real de los intervalos
6. Reporte de resultados validados y recomendaciones para la Sumativa 3

### Indicaciones del docente en la devolución de la S1

- Validar con bootstrap la diferencia de 13,3 mmHg en la sistólica y su d de 0,62 (sección 1.2 del cuaderno).
- Usar una prueba de permutación para la asociación entre hipertensión y CHD (sección 2.2 del cuaderno).

### Principales resultados

- Los intervalos bootstrap coinciden con los clásicos en la edad, la presión sistólica, la proporción de CHD y la
  diferencia de presión. En la glucosa, por su asimetría, el BCa desplaza levemente el intervalo.
- La diferencia de presión se sostiene: BCa de 11,1 a 15,5 mmHg, y la d de Cohen va de 0,52 a 0,72.
- Las dos pruebas de la S1 se confirman por permutación (p < 0,0001 en ambas), y en el tabaco el valor p de
  permutación (0,211) coincide con el de la S1 (0,221).
- Las correlaciones de la edad y la presión sistólica con CHD son robustas; la de la glucosa depende de las personas
  diabéticas y la de la frecuencia cardíaca incluye el cero.
- En una población de 1.000 personas se esperan 152 casos de CHD en 10 años (95 % de las simulaciones entre 130 y 174).
  Sumar la incertidumbre de los parámetros apenas cambia esa banda, pero la ensancha 50 % en poblaciones de 5.000.
- Ajustado por edad, el OR de la hipertensión baja de 2,68 a 2,00, y sigue siendo claro.

El detalle de cada resultado, su estado (robusto o con cautela) y la recomendación para la S3 está en
`S2/resultados/resultados_validados_S2.csv` y en su versión legible `resultados_validados_S2.md`. El informe técnico
está en `S2/informe/` (7 páginas de cuerpo, más portada, índice y anexos).

## Sumativa 3

### Contenido del notebook

0. Configuración, datos y lectura de los insumos de la S1 (faltantes, matriz de correlaciones, atípicos) y de la S2
   (resultados validados y correlaciones estables)
1. Datos faltantes: resumen y mecanismo (MCAR o MAR) de cada variable, partición 70/30 estratificada antes de imputar,
   imputación por regresión con predictores de la matriz de la S1 priorizando las correlaciones robustas de la S2,
   verificación de supuestos y comparación de tres estrategias (eliminación, mediana y regresión)
2. Regresión logística: preparación (ponderación de clases, VIF de las presiones, atípicos, codificación y
   estandarización); tres modelos (M1 con las variables validadas, M2 *stepwise* según AIC con su trayectoria de AIC
   y BIC, y M3 reducido por BIC) comparados con AUC de prueba, validación cruzada de 5 particiones y bootstrap pareado;
   bootstrap de 10.000 réplicas de los coeficientes y OR del mejor modelo (percentil y BCa contra Wald); diagnóstico
   (VIF, Box-Tidwell, Cook, residuos de Pearson, residuos agrupados y Hosmer-Lemeshow); y desempeño con matrices de
   confusión en entrenamiento y prueba, efecto de la ponderación y priorización. Como en el ejemplo del curso, la
   inferencia usa el ajuste sin ponderar (máxima verosimilitud) y la clasificación usa el ajuste ponderado; una tabla
   compara los OR de ambos ajustes (en el modelo final cambian 4,5 % o menos)
3. Impacto de la imputación: el modelo final ajustado con las tres estrategias
4. Conclusiones integradas S1 → S2 → S3 y recomendaciones para la decisión
5. Exportación de resultados

### Devolución del docente en la S2 y cómo se aplicó

| Indicación | Aplicación |
|---|---|
| Partición 70/30 estratificada por CHD | Sección 1.2.1, antes de imputar |
| Revisar el VIF y quedarse con una presión | VIF de la sistólica 3,62 con las tres juntas; la sistólica queda como única presión continua (2.1.3) |
| Tratar los 388 faltantes de la glucosa | Regresión de log(glucosa) con diabetes, edad, sistólica, frecuencia cardíaca y sexo, comparada con eliminación y mediana (1.2, 1.3 y Parte 3) |
| Ponderar las clases (peso cercano a 3,3) | Pesos balanceados: 3,29 para los casos y 0,59 para los no casos, usados para clasificar (2.1.2 y 2.5) |
| Tres logísticas: validadas, stepwise AIC y reducida | M1: edad, sistólica e hipertensión; M2: stepwise AIC; M3: reducido por BIC (2.2) |
| Matriz de confusión, sensibilidad y AUC | Secciones 2.2 (con validación cruzada) y 2.5 |
| OR y bootstrap de los coeficientes del mejor modelo | Secciones 2.2 y 2.3 |

### Devolución del docente en la Formativa 2 y cómo se aplicó

| Indicación | Aplicación |
|---|---|
| Citar en el texto a Efron (1987), Efron y Tibshirani (1993), Harrell (2015) y Hosmer et al. (2013) | Citados donde se usan el BCa, el bootstrap, el optimismo de la AUC, los casos por variable y Hosmer-Lemeshow, en el notebook y en el informe |
| Justificar el peso de 3,29 y el VIF de 3,62 con el cálculo propio | Peso n / (2 · n_clase) = 2.966 / (2 · 451); VIF de la tabla de presiones (2.1.2 y 2.1.3) |
| Árboles y *gradient boosting* solo como trabajo futuro | Trabajo futuro dentro del curso: imputación múltiple, términos no lineales en la logística, sumar el HDL y los antecedentes familiares y recalibrar (sección 4) |
| Enlace del video en el informe y en el README | Sección 5 del informe y este README |

### Principales resultados

- La falta de glucosa depende del sexo y de la diabetes (MAR). La imputación por regresión conserva todas las filas y es
  la que mejor mantiene las correlaciones de la S1; la eliminación pierde el 14 % de las filas.
- La imputación encoge la dispersión de la glucosa imputada en 68 %, una limitación que declaramos.
- En M1 la hipertensión no aporta una vez incluida la sistólica (OR 1,27, IC 0,95 a 1,70, p = 0,11).
- Modelo final (M3, menor BIC entre 16.384 modelos y mínimo de la trayectoria del *stepwise*): edad, sexo, cigarrillos
  por día, presión sistólica y log(glucosa). OR de 2,03 por 10 años de edad, 1,51 para hombres, 1,20 por 10 mmHg, 1,28
  por 10 cigarrillos y 1,79 por duplicar la glucosa.
- AUC de prueba 0,701 (IC bootstrap 0,663 a 0,739) y de validación cruzada 0,735 ± 0,012; mejor que M1 e igual que M2
  con tres variables menos. La ponderación sube la sensibilidad de prueba de 5 % a 59 % sin cambiar la AUC. Priorizar
  al 20 % de mayor riesgo cubre el 38 % de los casos futuros, contra 34 % si se prioriza solo por edad o solo por
  presión sistólica.
- Los cinco OR son estables en el bootstrap (percentil y BCa coinciden con Wald); en M2 el colesterol y el
  medicamento para la presión resultan inestables.
- La estrategia de imputación no cambia las conclusiones: AUC de 0,705, 0,704 y 0,704 sobre el mismo grupo de prueba.

Las cifras principales están en `S3/resultados/resultados_S3.md`. El informe final integrado está en `S3/informe/`
(10 páginas de cuerpo con 9 figuras y la estructura del informe de ejemplo del curso, más portada, índice y anexos A a D con el
respaldo de cada decisión y el trabajo colaborativo en GitHub). El video de la presentación está en
[Microsoft Stream](https://uandresbelloedu-my.sharepoint.com/:v:/g/personal/b_cerdamella_uandresbello_edu/IQDs9O3cbMGAS5epQIlywNZnAThBzF_UvwQZVrg6t0p6xLI?e=8gysPm).

