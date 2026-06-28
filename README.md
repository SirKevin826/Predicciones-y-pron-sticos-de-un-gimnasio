# Predicciones-y-pronósticos-de-un-gimnasio

En este proyecto, se analizó la correlación de los clientes de un gimnasio ficticio, que ha desarrollado una estrategia de interacción con los clientes basada en datos analíticos, debido a que este enfrenta una pérdida de clientes, para eso se ha calculado la pérdida en función de las personas que no renuevan sus contratos y/o que eliminan sus cuentas, es por ello que se ha digitalizado varios de los perfiles de los clientes.

Los indicadores de perdida varían de un campo a otro. Si un usuario compra en una tienda en línea con poca frecuencia y regularmente, no se puede decir que ha huido. Pero si durante dos semanas no ha abierto un canal que se actualiza a diario, es posible que dicho usuario se haya aburrido y los haya abandonado.

En base a esto, este proyecto se hizo con el propósito de analizar los datos del gimnasio y elaborar una estrategia de retención de clientes.

## Archivos

Este proyecto contiene un archivo CSV que contienen los datos sobre la cancelación de un mes en concreto e información del mes que lo precedía. El dataset incluye los siguientes campos:

* 'Churn' — la cancelación para el mes en cuestión

Campos de dataset:

* Datos del usuario del mes anterior
* 'gender'.
* 'Near_Location' — si el usuario vive o trabaja en el vecindario donde se encuentra el gimnasio.
* 'Partner' — si el usuario trabaja en una compañía asociada-
* Promo_friends — si el usuario originalmente se inscribió mediante una oferta “trae a un amigo".
* 'Phone' — si el usuario aportó el número de teléfono.
* 'Age'.
* 'Lifetime' — el tiempo (en meses) desde que el usuario llegó por primera vez al gimnasio.

Datos del registro de visitas y compras y datos sobre el estado actual de la membresía:
* 'Contract_period' — 1 mes, 3 meses, 6 meses o 1 año.
* 'Month_to_end_contract' — los meses que faltan hasta que expire el contrato.
* 'Group_visits' — si el usuario participa en sesiones grupales.
* 'Avg_class_frequency_total' — frecuencia media de visitas por semana a lo largo de la vida del cliente.
* 'Avg_class_frequency_current_month' — frecuencia media de visitas por semana durante el mes en curso.
* 'Avg_additional_charges_total' — cantidad total de dinero gastado en otros servicios del gimnasio: cafetería, productos deportivos, cosméticos, masajes, etc.

## Metodologías

Además de descargar los datos, se llevó a cabo el análisis exploratorio de datos (EDA), en la cual se estudió los valores promedio y la desviación estándar, el trazo de histograma de barras para identificar a los que se quedaron y los que se fueron, y la creación de una matriz de correlación para la medición de las dos variables estudiadas y que tán fuertemente están relacionadas.

Se creó un modelo de clasificación binaria para clientes con la característica objetivo es la marcha del usuario en el mes siguiente, usando regresión logística y bosque aleatorio.

Y se creó también clúster de usuarios con datos estandarizados, matrices de distancias, modelos de clustering entrenados con el algoritmo k-means, así como el cálculo de la tasa de cancelación de cada clúster.

## Hallazgos y recomendaciones

Durante el desarrollo del proyecto, se encontraron algunos datos interesantes

* Los que se quedaron son mayores en promedio, estuvieron más tiempo e iban más seguido
* Los cliente más jóvenes tienden a cancelar más, mientras que los de mediana edad son más fieles
* De acuerdo con los modelos, el modelo Random Forest ha mostrado resultados más precisos, ya que detectó más clientes en riesgo, y menos errores costosos
* En la estructura de clústeres, hay un grupo de cliente fieles que tienen contratos largos, con alta frecuencia y más tiempo en el gimnasio
* Los clientes con contratos largos casi nunca se van, por que pagan 164.23 por 10 meses, mientras que los de contratos cortos tienen tasas de abandono altísimas debido a que pagan 141.43 por 2 meses
* El gimnasio pierde muchos clientes, el 30% de los clientes tiene el 57% de probabilidad de irse

Para recomendaciones para una proyección con éxito:

* Se puede implementar ofertas de contratos más largos con descuentos
* Crear programas de seguimiento personalizado
* Clases de introducción gratuitas
* Contacto proactivo cuando baja la asistencia
