# Factores de riesgo de enfermedad coronaria a 10 años (Framingham)

Proyecto grupal de la asignatura **MCDI501: Estadística Computacional para la Toma de Decisiones**
(Magíster en Ciencia de Datos e Inteligencia Artificial, Universidad Andrés Bello).

Docente: Jean Paul Maidana González.

- **Sumativa 1 (Fase 2):** análisis exploratorio e inferencial. Carpeta `S1/`.
- **Sumativa 2 (Fase 3):** validación, simulación y remuestreo de los resultados de la S1. Carpeta `S2/` (en desarrollo).

## Integrantes

| Integrante | Aporte en la Sumativa 1 |
|---|---|
| Christopher Ulloa | Estructura del repositorio, configuración y carga de datos, conclusiones e integración del informe |
| Brian Cerda | Preparación de datos: diccionario, faltantes, duplicados, inconsistencias, atípicos y reporte de calidad |
| Kattia Espinoza | Análisis exploratorio: estadística descriptiva, distribuciones, correlaciones y análisis bivariado |
| Karla Martínez | Inferencia: estimación con intervalos de confianza y pruebas de hipótesis |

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
├── S2/                                     # Sumativa 2 (en desarrollo)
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
3.13. Los cuadernos usan la semilla 42, por lo que cualquier ejecución entrega las mismas cifras.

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
