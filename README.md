# Clasificador de Imágenes con Inteligencia Artificial

Proyecto de clasificación de imágenes entrenado para identificar tres categorías distintas (`hello`, `labubu` y `jiraiya`) y evaluar su capacidad de generalización ante nuevos ejemplos.

## Clases del Modelo

El modelo fue entrenado para reconocer las siguientes **3 clases**:
* `hello`
* `labubu`
* `jiraiya`

## Conjunto de Datos (Dataset)

Se utilizaron un total de **105 fotografías** distribuidas de la siguiente manera:

| Clase | Fotos de entrenamiento | Fotos adicionales de prueba | Total por clase |
| :--- | :---: | :---: | :---: |
| **hello** | 30 | 5 | 35 |
| **labubu** | 30 | 5 | 35 |
| **jiraiya** | 30 | 5 | 35 |
| **Total** | **90** | **15** | **105** |

* **Entrenamiento:** 30 imágenes por clase para enseñar al modelo a identificar cada categoría.
* **Prueba / Validación:** 5 imágenes adicionales por clase (no vistas previamente) para comprobar si la IA podía distinguirlas correctamente.

## Resultados y Exactitud Final

* **Exactitud final (Accuracy):** `[ESCRIBE AQUÍ TU PORCENTAJE, EJ: 93.3%]`

### Matriz de Confusión

A continuación se muestra el rendimiento del modelo en la clasificación de cada categoría:

![Matriz de Confusión](matriz_confusion.png)
