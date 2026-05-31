MLOps Pipeline Design - Entrega 3

## Case challenge

#### **Problem definition**

#### Contexto 

Dados los avances tecnológicos, en el campo de la medicina la cantidad de información que existe de los pacientes es abundante. Sin embargo, para algunas enfermedades no tan comunes, llamadas huérfanas, los datos que existen escasean.

#### Pregunta

¿Cómo apoyar con herramientas de AI el diagnóstico oportuno de enfermedades en pacientes, de manera escalable y confiable, tanto para enfermedades comunes como huerfanas? 

#### Objetivo

Construir un modelo de clasificación que a partir de los síntomas reportados, sea capaz de ubicar al paciente en una de las cinco categorías de salud descritas: 


| Categoría           | 
|---------------------|
| `NO ENFERMO`        |
| `ENFERMEDAD LEVE`   |
| `ENFERMEDAD AGUDA`  | 
| `ENFERMEDAD CRÓNICA`| 
| `ENFERMEDAD TERMINAL`| 

#### Tarea de clasificación - Descripción de estrategia

Se propone implementar un modelo clasificador con LightGBM o XGBoost, ya que en el estado del arte, son los modelos con mejor desempeño historico en datos clinicos tabulares, además de tener buen desempeño con datos desbalanceados. 

También son necesarias estrategias para abordar el problema del desbalance tales como el sobremuestreo sintético con SMOTE de casos de enfermedades huerfanas, al igual de un preprocesamiento con feature engineering en donde se de tratamiento a cada sintoma de acuerdo a su naturaleza, numerica en escala como lo es la temperatura corporal como lo es la binaria, en caso de presencia o ausencia de una. 


#### Diseño del pipeline

Para garantizar la mantenibilidad y escalabilidad del sistema, se propone implementar un pipeline que cubra las etapas de carga, preprocesamiento, entrenamiento, validación y despliegue del modelo de clasificación. 

![Diagrama Pipeline](imgs/DiagramaPipeline.drawio.png)

---

#### **Parte 1: Machine Learning Pipeline Design**

De acuerdo a los requerimientos y los pasos necesitados para el problema de clasificación, se propone el siguiente diagrama: 


Se explican a continuación las secciones del diagrama. 

##### **Offline Training**

Para la etapa inicial de entrenamiento offline, los experimentos e implementaciones de los modelos se desarrollarán en Python mediante notebooks de Jupyter o archivos .py utilizando librerías como pandas y scikit-learn. 

El control de versiones se gestionará con Git bajo una estrategia de *feature branching*, compuesta por una rama **main** para los cambios aprobados en producción, una rama **develop** para el despliegue en ambiente de pruebas (UAT) y ramas individuales para cada funcionalidad desarrollada. 

Adicionalmente, se configurarán flujos de integración continua mediante GitHub Actions para ejecutar validaciones automáticas sobre commits y pull requests dirigidos a las ramas develop y main, garantizando la calidad del software entregado. 

##### **Data input**

El proceso de ingesta involucra dos fuentes principales de datos: historias clínicas y resultados de examenes, al igual que fuentes externas como bases de datos de enfermedades huérfanas. Dado que todos los datos mencionados son de diferente naturaleza, algunos son binarios, otros numéricos y otros en texto libre, se utilizan dos capas de almacenamiento: un Data Lake en **Google Cloud Storage (GCS)** para archivos crudos como notas clínicas en texto libre, y un **Data Warehouse en BigQuery** para datos estructurados como síntomas numéricos y datos demográficos. Previo a este almacenamiento, por leyes de protección de datos, se aplica un proceso de anonimización a los datos que expongan información sensible de los pacientes. 

##### **Model Iterations**

En el primer paso del proceso de iteración del modelo, se propone la preparación y exploración de los datos, identificando campos faltantes, inconsistencia de tipos y desbalances esperados por los registros de las enfermedades huerfanas. Los datos se procesan de acuerdo a su naturaleza: para texto libre se utilizán técnicas de NLP como embeddings clínicos, mientras que los valores numéricos y binarios se normalizan y codifican respectivamente. Esto por medio de un notebook de jupyter y librerías como pandas o sklearn. 

Posterior a este procesamiento, se realiza feature engineering para extraer las variables relevantes como el número de síntomas reportados, intensidad o escala de los mismos, y combinaciones de síntomas que históricamente ocurren en cada diagnóstico del paciente. Dado el desbalance esperado en el registro de enfermedades huerfanas, se aplica SMOTE para generar ejemplos sintéticos de las clases minoritarias. 

Una vez las features estén definidas, se entrenan y optimizan modelos de clasificación basados en árboles, especificamente XGBoost y LightGBM, ya que han sido soluciones ampliamente adoptadas para problemas de datos tabulares clínicos. Se realizan multiples iteraciones variando hipérparametros y conjutnos de features, registrando y comparando cada experimento con MLFlow para facilitar la selección del mejor modelo. 

##### **Model Selection and evaluation**

Con los experimentos registrados en MLFlow, se comparan los modelos entrenados evaluando sobre métricas relevantes para el problema de clasificación, principalmente F1-macro debido al desbalance de clases esperado, complementado con ROC AUC y la matríz de confusión por cada categoría de salud. 

Una vez seleccionado el mejor modelo de acuerdo a estos criterios, se evalua formalmente sobre un conjunto de pruebas reservado, estableciendo las métricas finales de producción. Si el modelo no cumple con los umbrales mínimos definidos, se regresa a la etapa de iteración para ajustar hiperparametros o features. 

Finalmente, los resultados y métricas de desempeño de exportan a los dashboards de visualización usando matplotlib para las graficas, y MLFLow, permitiendo que la decisión del modelo esté fundamentada y pueda ser presentada al equipo, estas visualizaciones incluyen curvas ROC por clase, matrices de confusion y comparativas entre modelos evaluados. 

Todo este proceso de iteración y evaluación es llevado a cabo en la rama develop del repositorio, garantizando que ningún cambio llegue a producción sin haber sido validado previamente, y garantizando que cumpla el umbral minimo del criterio de aceptacion acordado para llevar a producción. 

##### **Clasificaciones en producción**

A diferencia de otros sistemas que procesan millones de registros en batch, este pipeline está diseñado para la clasificación en tiempo real a demanda del médico. El modelo seleccionado del anterior paso, se serializa usando **pickle** y se registra en **MLFlow**, posteriormente se lleva a una imagen de Docker que se publica en **Google Container Registry (GCR)**. Esta imagen es desplegada como un servicio en **Google Kubernetes Engine GKE**, donde los pods gestionan automaticamente la disponibilidad y escalado del servicio de clasificación expuesto mediante **Fast Api**. 

Una vez en producción, el flujo de clasificación se activa por petición directa del médico y sigue tres pasos: 

Primero, el médico ingresa los síntomas del paciente a traves de una interfaz construida en **Streamlit**, en donde encontrará un campo para texto libre para el caso de historias clínicas, al igual que un formulario para diligenciar con informacion demografica y registro de sintomas. 

Luego, Streamlit realiza la llamada al backend de **FastApi** el cual está disponibilizado dentro de uno varios pods en **GKE**, el número de pods varía dependiendo de la demanda del negocio, teniendo así una escalabilidad horizontal. Este servicio retorna la clasificación de salud junto con la probabilidad para cada una de las cinco clases. 

Por último, el resultado de la clasificación se almacena en Big Query para trazabilidad y análisis posterior, permitiendo al equipo de ML monitorear el comportamiento del modelo en producción a lo largo del tiempo. 


#### **Parte 2: Implementación del sistema clasificador en local**

Para la versión local del sistema de clasificación empaquetada, se utilizará Docker compose con dos contenedores: 

- **Contenedor del modelo:** FastAPI con el modelo serializado cargado en memoria, listo para recibir solicitudes de clasificación. 

- **Contenedor de interfaz:** Streamlit como interfaz visual, donde el médico ingresará los sintomas y visualizará el resultado. 


Se debe tener en cuenta que el modelo ya está entrenado y serializado previamente, por lo que el médico no deberá entrenar localmente. 

#### Cómo ejecutarlo

1. Clonar el repositorio  
git clone https://github.com/Joules17/mlops-entrega3

2. Levantar los contenedores   
docker-compose up

3. Abrir la interfaz del médico  
http://localhost:8501  → Streamlit (interfaz de síntomas)
