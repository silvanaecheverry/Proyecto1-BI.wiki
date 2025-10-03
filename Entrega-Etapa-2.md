# Descripción del modelo analítico
## Selección del modelo ETAPA 1 
En la Etapa 1 se evaluaron distintos algoritmos de clasificación para resolver el problema planteado en la analítica de textos. Tras el proceso de comparación, el modelo seleccionado fue Logistic Regression, debido a los siguientes motivos principales:
1. Consistencia entre clases
La matriz de confusión de Logistic Regression mostró una mejor distribución de los aciertos entre las diferentes clases, evidenciando menor sesgo hacia una clase específica en comparación con otros algoritmos.
2. Excelente capacidad de discriminación (ROC-AUC = 0.99)
El área bajo la curva ROC alcanzó un valor de 0.99, lo que indica una alta capacidad del modelo para diferenciar correctamente entre las clases, incluso en escenarios con datos desbalanceados.
3. Interpretabilidad: Logistic Regression permite interpretar la importancia relativa de cada característica (en este caso, palabras o tokens) en la clasificación, lo que aporta valor adicional al negocio al ofrecer explicabilidad en la toma de decisiones. Este nivel de interpretabilidad no se logra de forma tan directa en algoritmos como Naive Bayes.
4. Rendimiento cuantitativo
- Accuracy: 0.96
- F1-Score: 0.95
- ROC-AUC global: 0.99
Estos resultados evidencian que Logistic Regression logra un equilibrio entre precisión y recall, maximizando la capacidad de clasificación de manera robusta.
5. Visualización de resultados
- La matriz de confusión reflejó un bajo nivel de errores de clasificación.
- Las curvas ROC por clase muestran valores cercanos a 1 en todas las categorías (AUC ≈ 0.997–0.999), confirmando la confiabilidad del modelo en cada una de las clases.
En conclusión, Logistic Regression fue seleccionado como el mejor algoritmo de la Etapa 1 por su alto rendimiento, robustez, baja tendencia al sesgo y facilidad de interpretación, características que lo convierten en la mejor opción para ser reentrenado en la Etapa 2 con datos aumentados.

## Comparación de resultados datos etapa 1 y datos etapa 2 
# 📊 Comparación de Resultados – Logistic Regression

| Métrica        | Etapa 1 – Datos viejos (485 test) | Etapa 2 – Datos nuevos (20 test) |
|----------------|-----------------------------------|----------------------------------|
| **Accuracy**   | 0.961                             | 0.900                            |
| **F1-macro**   | 0.956                             | 0.856                            |
| **ROC-AUC**    | 0.997–0.999 por clase (macro ≈0.99) | 0.703 – 1.000 por clase (macro ≈0.91) |
| **Precisión**  | 0.960 (macro)                     | 0.939 (macro)                    |
| **Recall**     | 0.953 (macro)                     | 0.833 (macro)                    |
| **Soporte**    | 485                               | 20                               |

---

## 📌 Análisis

### 🔹 Etapa 1 (datos viejos)
- El modelo logra un **alto rendimiento** con F1-macro de **0.956** y Accuracy de **0.961**.  
- La **matriz de confusión** muestra muy pocos errores en las clases 1, 3 y 4.  
- Las curvas ROC están prácticamente perfectas (**AUC ≈ 1.0** en todas las clases).  
- **Conclusión:** el modelo está muy bien ajustado a los datos viejos, pero esto también indica posible **sobreajuste (overfitting)**, ya que en entrenamiento las métricas fueron perfectas (AUC = 1.0).

---

### 🔹 Etapa 2 (datos nuevos)
- La Accuracy cae a **0.90** y el F1-macro a **0.856**.  
- El recall de la clase **1** (solo 4 ejemplos) fue bajo (0.5), lo que afecta el promedio macro.  
- La clase **3** fue clasificada perfectamente (**precisión y recall = 1.0**).  
- La clase **4** tuvo un rendimiento alto (**recall = 1.0, precisión = 0.818**).  
- El **ROC-AUC** refleja variabilidad: Clase 1 con **0.703**, Clase 3 con **1.0** y Clase 4 con **0.929**.  
- **Conclusión:** el modelo mantiene buen desempeño, pero se observa mayor **variabilidad** debido al tamaño pequeño del conjunto de test (20 ejemplos).

---

## 📝 Reflexión
- Logistic Regression **generaliza bien**, aunque en datos nuevos las métricas bajan como es esperado.  
- La caída de métricas está asociada a la **escasez de ejemplos en las clases minoritarias** (especialmente clase 1).  
- Esto justifica la **aumentación de datos** en la Etapa 2: al generar ejemplos adicionales de las clases con menos representación, se espera mejorar el **recall** y la **robustez del modelo**.  



# Pipeline y Automatización 

# Aplicación web o móvil 

# Estrategia de Reentranamiento 

# Despligue e integración 

