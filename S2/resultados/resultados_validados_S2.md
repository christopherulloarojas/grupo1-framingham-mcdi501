# Resultados validados de la Sumativa 2 (entrada para la Sumativa 3)

Proyecto: factores de riesgo de enfermedad coronaria a 10 años (Framingham). Generado por `S2/Sumativa2_Framingham_Codigo.ipynb` con semilla 42 y 10.000 repeticiones por método.

## Resultados de la Sumativa 1 y su validación

| n | Categoría | Resultado de la S1 | Valor en la S1 | Validación en la S2 | Estado | Recomendación para la S3 |
|---|---|---|---|---|---|---|
| 1 | Parámetro | Edad media | 49,58 años [49,33; 49,84] | Percentil y BCa coinciden (BCa [49,33; 49,85]); z0 y a ≈ 0 | Robusto | Usar como predictor principal |
| 2 | Parámetro | Presión sistólica media | 132,35 mmHg [131,69; 133,02] | Percentil y BCa coinciden (BCa [131,69; 133,02]) | Robusto | Usar como predictor; no incluir junto a la diastólica (r = 0,78) |
| 3 | Parámetro | Proporción de CHD | 15,2 % [14,1 %; 16,3 %] | Bootstrap coincide; Monte Carlo reproduce 15,19 % | Robusto | Clases desbalanceadas: usar sensibilidad, AUC y umbral ajustado |
| 4 | Parámetro | Glucosa media | 81,97 mg/dL [81,21; 82,72] | BCa se desplaza (z0 = 0,032); media sensible a extremos (mediana 78); IC t válido con n = 3.850 | Cautela | Usar mediana o log(glucosa); modelar diabetes como variable propia |
| 5 | Parámetro | Mediana de la glucosa | 78 mg/dL | IC percentil [77; 78]; BCa no aplicable (mediana discreta) | Robusto | Usarla para describir el valor típico de la glucosa |
| 6 | Prueba | Diferencia de presión sistólica (Prueba 1) | 13,3 mmHg [11,11; 15,46]; d = 0,62 | Bootstrap BCa [11,15; 15,48]; d BCa [0,52; 0,72]; permutación (diferencia y t de Welch) p < 0,0001; sin atípicos 9,7 mmHg (d = 0,52) | Robusto | Reportar magnitud con y sin atípicos |
| 7 | Prueba | Hipertensión y CHD (Prueba 2) | χ² = 132,6; OR = 2,68 | Permutación p < 0,0001; OR ajustado por edad 2,00 [1,67; 2,39], homogéneo entre tramos | Robusto (magnitud ajustada) | Incluir junto con la edad para controlar la confusión |
| 8 | Prueba | Tabaco y CHD | OR crudo 1,11 (no significativo) | Permutación p = 0,211 (S1: 0,221); OR ajustado por edad 1,47 [1,23; 1,75] | Cautela | Evaluar el tabaco solo en un modelo que incluya la edad |
| 9 | Correlación | Edad y CHD; presión sistólica y CHD | r = 0,23 y 0,22 | IC bootstrap estrechos, lejos de cero, CV < 0,1; Spearman similar (0,22 y 0,19) | Robusto | Predictores prioritarios |
| 10 | Correlación | Presión sistólica y diastólica | r = 0,78 | IC [0,77; 0,80]; colinealidad estable | Robusto | Elegir una de las dos presiones |
| 11 | Correlación | Glucosa y CHD | r = 0,13 | Spearman 0,05 (menos de la mitad del Pearson); CV bootstrap 0,18; baja a 0,04 sin diabéticos | Cautela | No usar la glucosa continua sin transformar |
| 12 | Correlación | Frecuencia cardíaca y CHD | r = 0,02 (no significativa) | IC [−0,01; 0,05] incluye el cero | Sin asociación (confirmado) | Puede omitirse del modelo |
| 13 | Escenario | Casos por 1.000 personas | Tasa 15,2 % | Monte Carlo: 152 casos, IC 95 % de 130 a 174; P(> 170) = 5,2 %; con incertidumbre de parámetros, 128 a 177 | Robusto | Usar como línea base para evaluar el modelo |
| 14 | Escenario | Prevención: hipertensión de 31,1 % a 20 % | — | 15 casos evitados por 1.000 (8 a 23); tornado: de 12,5 a 18,0 según la meta y el riesgo en hipertensos | Cautela (límite superior) | Recalcular con el riesgo ajustado por edad del modelo |
| 15 | Datos faltantes | Glucosa con 9,2 % de faltantes (casos completos) | — | Imputar cambia la media en menos de 0,4 mg/dL | Robusto | Imputar dentro del modelo y comparar con casos completos |
| 16 | Observación influyente | Glucosa de 394 mg/dL (persona diabética) | — | Mayor influencia en la media de glucosa (jackknife) | Revisar | Mantener (valor clínicamente posible), pero modelar con log(glucosa) |
| 17 | Observación influyente | 126 personas con presión sistólica > 184,5 mmHg | — | Explican cerca de un cuarto de la diferencia de 13,3 mmHg | Revisar | Mantener y evaluar el modelo con y sin ellas |

## Recomendaciones metodológicas para la Sumativa 3

1. Predictores prioritarios: edad, presión sistólica e hipertensión, robustos en todas las validaciones. Usar solo una de las dos presiones para evitar multicolinealidad.
2. Confusión: incluir siempre la edad. Los efectos crudos de la hipertensión (sobreestimado) y del tabaco (subestimado) cambian al ajustar por edad.
3. Glucosa: no usarla continua sin transformar. Preferir el diagnóstico de diabetes o el logaritmo de la glucosa, y describirla con la mediana.
4. Valores extremos: mantenerlos, porque son clínicamente posibles, pero evaluar el modelo con y sin las 126 presiones extremas.
5. Desbalance de clases (15,2 %): evaluar con sensibilidad, AUC y un umbral de clasificación ajustado, no solo con exactitud.
6. Faltantes: imputar la glucosa dentro del modelo y comparar con casos completos (en la S2 la media cambió menos de 0,4 mg/dL).
7. Línea base: 152 casos por 1.000 personas (130 a 174) para evaluar cuántos casos identifica el modelo.
8. Escenarios de prevención: recalcularlos con el riesgo ajustado por edad y, en poblaciones grandes, con el modelo en dos niveles.