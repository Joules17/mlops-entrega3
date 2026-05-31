**CHANGELOG**
v2.0.0 — 2025 — Entrega 3 (versión actual)

#### Added

- Quinta categoría de clasificación: ENFERMEDAD TERMINAL, ausente en la entrega 1.
- Estrategia concreta para manejo de desbalance de clases con SMOTE, antes solo mencionado conceptualmente.
- Feature engineering explícito: tratamiento diferenciado por tipo de dato (numérico, binario, texto libre).
- Técnicas de NLP con embeddings clínicos para procesamiento de texto libre, no contemplado en la entrega 1.
- MLflow para registro y comparación de experimentos, antes no existía tracking de experimentos.
- Separación explícita entre Data Lake (GCS) y Data Warehouse (BigQuery) como dos capas de almacenamiento diferenciadas.
- Google Container Registry (GCR) para gestión de imágenes Docker.
- Google Kubernetes Engine (GKE) para orquestación y escalado horizontal del servicio.
- Streamlit como interfaz visual para el médico usuario final.
- Estrategia de feature branching con ramas main, develop e individuales por funcionalidad.
- GitHub Actions para integración continua sobre commits y pull requests.
- Model Monitoring con detección de data drift, degradación del modelo y alertas automáticas al equipo de ML.
- Rombo de decisión formal con criterio de calidad mínimo antes de pasar a producción.
- Implementación local para el médico con Docker Compose (dos contenedores: FastAPI + Streamlit).
- Almacenamiento de resultados de clasificación en BigQuery para trazabilidad y análisis posterior.
- Respuesta enriquecida del modelo: clasificación + probabilidad por cada una de las cinco clases.

#### Changed 

- El criterio de clasificación pasó de una heurística de sumatoria (sumatoria < 10 → NO ENFERMO, etc.) a un modelo de ML supervisado basado en LightGBM y XGBoost que aprende patrones de co-ocurrencia de síntomas.
- El almacenamiento pasó de un concepto genérico de "Data Lake o Data Warehouse" a una arquitectura concreta con GCS + BigQuery en GCP.
- El despliegue pasó de un único docker run local a un pipeline completo con GCR + GKE + FastAPI en la nube, con opción local vía Docker Compose.
- El monitoreo pasó de "logging con envío de alertas" a un bloque concreto con detección de data drift y degradación del modelo.
- La métrica de evaluación principal pasó de ser implícita a ser explícitamente F1-macro, justificada por el desbalance de clases.
- La respuesta del endpoint pasó de {"clasificacion": "ENFERMEDAD AGUDA"} a incluir probabilidades por clase.
- El control de versiones pasó de un Git genérico a una estrategia de branching definida con flujos de CI/CD.

#### Removed

- Heurística de sumatoria como mecanismo de clasificación principal.
- Clasificación en cuatro categorías — reemplazada por cinco categorías incluyendo TERMINAL.
- Endpoints /redoc y documentación ReDoc — se mantiene solo Swagger en /docs.


**v1.0.0 — 2024 — Entrega 1 (baseline)**

- Definición del problema y objetivo de clasificación en cuatro categorías.
- Pipeline conceptual: diseño → desarrollo → producción.
- API REST con FastAPI y endpoint /predecir funcional.
- Clasificación basada en sumatoria de síntomas como heurística.
- Despliegue con Docker básico (docker build + docker run).
- Mención de Feature Store, Data Lake y Data Warehouse de forma conceptual.
- Monitoreo mencionado conceptualmente con logging y alertas.
- Sin modelo de ML real — solo regla heurística.
- Sin tracking de experimentos.
- Sin manejo concreto del desbalance de clases.
- Sin interfaz para el médico.
- Sin criterio formal de calidad para producción.
- Sin estrategia de branching ni CI/CD.
- Sin monitoreo de drift del modelo.