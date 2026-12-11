# Resultados principales de la Sumativa 3

Generado por `S3/Sumativa3_Framingham_Codigo.ipynb` con semilla 42 y 10.000 remuestras bootstrap.

| n | bloque | resultado | valor |
|---|---|---|---|
| 1 | Imputación | Valores imputados por regresión (entrenamiento + prueba) | 487 |
| 2 | Imputación | R² de prueba del modelo de log(glucosa) | 0.243 |
| 3 | Imputación | Filas de entrenamiento con eliminación / con imputación | 2,539 / 2,966 |
| 4 | Preparación | Presión continua elegida por VIF y AIC | presion_sistolica |
| 5 | Modelo | Modelo final | M3 (reducido BIC): edad, sexo_masculino, cigarrillos_dia, presion_sistolica, log_glucosa |
| 6 | Modelo | AUC de prueba (IC bootstrap 95 %) | 0.701 [0.663; 0.739] |
| 7 | Modelo | AUC por validación cruzada de 5 particiones (entrenamiento) | 0.735 ± 0.012 |
| 8 | Modelo | AUC corregida por optimismo | 0.735 |
| 9 | Preparación | Peso de los casos / de los no casos | 3.29 / 0.59 |
| 10 | Modelo | Exactitud / sensibilidad / especificidad de prueba (ponderado, umbral 0,5) | 0.662 / 0.591 / 0.675 |
| 11 | Modelo | Sensibilidad de prueba sin ponderar (umbral 0,5) | 0.047 |
| 12 | Decisión | Casos capturados al priorizar el 20 % de mayor riesgo | 37.8 % |
| 13 | Bootstrap | Parámetros estables / inestables | 6 / 0 |
| 14 | Diagnóstico | VIF máximo del modelo final | 1.23 |
| 15 | Diagnóstico | Hosmer-Lemeshow en prueba (valor p) | 0.462 |
| 16 | Impacto | AUC de prueba común A / B / C | 0.705 / 0.704 / 0.704 |
