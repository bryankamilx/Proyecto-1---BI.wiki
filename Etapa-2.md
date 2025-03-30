# Desarrollo de la Aplicación y Justificación  

La aplicación junto con una descripción más detallada de todo lo que se comenta acá, se encuentra disponible en el siguiente [enlace](https://github.com/bryankamilx/Proyecto1_etapa2/tree/main).

## Descripción del usuario y conexión con el proceso de negocio  

La aplicación está diseñada para usuarios con dificultad en la veracidad de una noticia falsa en política. La aplicación facilita la interacción con un modelo analítico basado en datos textuales, permitiendo a los usuarios obtener predicciones junto con sus probabilidades asociadas.  

### Importancia de la Aplicación  
Para este usuario, la existencia de la aplicación es crucial, ya que ayuda a descifrar si una noticia en política es falsa o verdadera. Además, la posibilidad de reentrenar el modelo según la semántica seleccionada por expertos en análisis de datos permite mejorar continuamente su desempeño y adaptabilidad a nuevos escenarios.  

## Desarrollo de la Aplicación  

Se desarrolló una aplicación web/móvil utilizando  Vite React, TypeScript y FastAPI, que permite:  

1. **Ingresar texto:** El usuario introduce el texto que desea analizar.  
2. **Obtener predicciones:** La aplicación genera una predicción basada en el modelo analítico y muestra la probabilidad asociada.  
3. **Reentrenar el modelo:** Para usuarios expertos, se permite cargar un nuevo conjunto de datos en formato CSV, seleccionar columnas de entrada y salida, y ejecutar un reentrenamiento del modelo.  
4. **Visualizar resultados:** Se presenta una tabla con los datos procesados y métricas del nuevo modelo tras el reentrenamiento.  

## Recursos Informáticos  

Para entrenar, ejecutar y desplegar el modelo analítico, se requieren los siguientes recursos:  

- **Entrenamiento:** CPU local.
- **Ejecución:** API FastAPI en GitHub, cualquiera puede correrlo en su computadora local.    
- **Despliegue:** Frontend con React en GitHub, cualquiera puede correrlo en su computadora local.

## Integración con la Organización  

La aplicación se pondrá a disposición del usuario final a través de acceso web. Si la organización ya cuenta con un flujo de trabajo basado en análisis de texto, este se integrará en futuras iteraciones.  

## Riesgos para el Usuario Final  

- **Sesgos en los datos:** Si el modelo se entrena con datos sesgados, puede generar predicciones erróneas.  
- **Errores en la interpretación de probabilidades:** El usuario debe comprender que la probabilidad no garantiza la certeza de la predicción.  
- **Riesgo de sobreajuste:** Un reentrenamiento con datos insuficientes podría degradar la calidad del modelo.  

# Resultados  

Se ha generado un video demostrativo que presenta:  

1. **Interacción con la aplicación:** Explicación del flujo de trabajo y funcionalidad principal.  
2. **Casos de uso:** Dos acciones que el usuario puede realizar con la predicción obtenida.   

El video se encuentra disponible en el siguiente [enlace](https://youtu.be/B4UHE49DSLs).

# Trabajo en Equipo  

Más información en el documento disponible en el siguiente [enlace](https://github.com/bryankamilx/Proyecto1_etapa2/tree/main).