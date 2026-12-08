# Factores de riesgo de enfermedad coronaria a 10 años (Framingham)

Proyecto grupal de la asignatura **MCDI501: Estadística Computacional para la Toma de Decisiones**
(Magíster en Ciencia de Datos e Inteligencia Artificial, Universidad Andrés Bello).

Docente: Jean Paul Maidana González.

- **Sumativa 1 (Fase 2):** análisis exploratorio e inferencial. Carpeta `S1/`.
- **Sumativa 2 (Fase 3):** validación, simulación y remuestreo de los resultados de la S1. Carpeta `S2/`.

## Integrantes

| Integrante | Aporte en la Sumativa 1 | Aporte en la Sumativa 2 |
|---|---|---|
| Christopher Ulloa | Estructura del repositorio, configuración y carga de datos, conclusiones e integración del informe | Simulación Monte Carlo (sección 4), README y pull request final |
| Brian Cerda | Preparación de datos: diccionario, faltantes, duplicados, inconsistencias, atípicos y reporte de calidad | Reorganización del repositorio en `S1/` y `S2/` y análisis de robustez (sección 5) |
| Kattia Espinoza | Análisis exploratorio: estadística descriptiva, distribuciones, correlaciones y análisis bivariado | Configuración y bootstrap (secciones 0 y 1), reporte de resultados validados y conclusión (secciones 6 y 7) |
| Karla Martínez | Inferencia: estimación con intervalos de confianza y pruebas de hipótesis | Permutaciones y correlaciones (secciones 2 y 3) e informe técnico |

## Problema

Con información que se mide en un control de salud habitual, ¿qué factores se asocian al desarrollo de enfermedad
coronaria (CHD) en los próximos 10 años, de modo de decidir a quién priorizar en prevención?

## Dataset

*Logistic regression To predict heart disease* (Kaggle, 2019), basado en el estudio cardiovascular de Framingham:
4.238 personas y 16 variables. Las definiciones de las variables se contrastaron con la documentación oficial de la
base docente del NHLBI. El archivo está en `data/` y lo usan los cuadernos de ambas sumativas.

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

Luego abrir el cuaderno dentro de su carpeta (`S1/` o `S2/`) y ejecutar todas las celdas con
*Kernel → Restart & Run All*. Cada cuaderno se ejecuta desde su propia carpeta: lee los datos desde `../data/` y
regenera sus carpetas de figuras y tablas.

La S2 usa las tablas que exporta la S1 (`S1/tablas/`), que ya vienen en el repositorio. Si se modifica la S1, hay que
ejecutarla primero y luego la S2.

`requirements.txt` fija las versiones exactas con las que se ejecutaron los cuadernos, compatibles con Python 3.10 a
3.13. Ambos usan la semilla 42, por lo que cualquier ejecución entrega las mismas cifras. El cuaderno de la S1 tarda
unos segundos y el de la S2 tarda menos de un minuto.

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
