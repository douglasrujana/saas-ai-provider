# Variante de Arquitectura: Enfoque Lean con GCP (Presupuesto Cero)

## 1. Filosofía de esta Variante

Este documento presenta una arquitectura optimizada para los siguientes principios, derivados de nuestra conversación:

1.  **Validación de Mercado con Presupuesto Cero:** El objetivo principal es lanzar el MVP y validar la idea de negocio sin incurrir en costes de infraestructura, aprovechando al máximo la capa "Siempre Gratis" (Always Free) de Google Cloud Platform (GCP).
2.  **Velocidad y Enfoque (Lean Startup):** Minimizar la complejidad y la carga operativa (DevOps) para poder centrarnos en construir el producto y aprender del mercado.
3.  **Escalabilidad Futura:** Empezar con un modelo de bajo coste sin que nos limite tecnológicamente cuando el producto tenga éxito y la tracción aumente.

## 2. Arquitectura Propuesta: Monolito Modular en Cloud Run + FaaS

La arquitectura sigue el patrón híbrido, pero asignando cada componente a un servicio específico y gratuito de GCP.

| Componente de Arquitectura | Servicio GCP Correspondiente | Razón / Beneficio de la Capa Gratuita | 
| :--- | :--- | :--- |
| **Monolito Modular (FastAPI)** | **Cloud Run** | Permite desplegar contenedores que escalan a cero. Si no hay uso, no hay coste. | 
| **Funciones Serverless (FaaS)** | **Cloud Functions** | Millones de invocaciones gratuitas. Perfecto para las llamadas aisladas a la API de Gemini. | 
| **Base de Datos (PostgreSQL)** | **Cloud SQL (`f1-micro`)** | Instancia de bajo consumo ideal para un MVP, cuyo coste es mínimo o nulo con bajo uso. | 
| **API Gateway / Seguridad** | **API Gateway** | Millones de llamadas gratuitas para gestionar y proteger nuestros endpoints. | 
| **Gestor de Secretos** | **Secret Manager** | Almacenamiento seguro y gratuito para nuestra API Key de Gemini. | 
| **Registro de Contenedores** | **Artifact Registry** | Almacenamiento gratuito para las imágenes Docker de nuestra aplicación. | 

## 3. Diagrama de Arquitectura en GCP

```mermaid
graph TD
    subgraph "Internet"
        A[Usuario/Cliente]
    end

    subgraph "Google Cloud Platform (Capa Gratuita)"
        A -- HTTPS --> B(API Gateway);
        B -- /api/v1/... --> C[Cloud Run: FastAPI Monolito Modular];
        C -- Petición de generación --> F[Cloud Function: Llamada a Gemini];
        C -- Lee/Escribe datos de usuario --> D[(Cloud SQL: Base de Datos)];
        F -- Obtiene API Key --> G[(Secret Manager)];
    end
    
    subgraph "Servicios Externos"
        F -- Llama con API Key --> H[Google Gemini API];
    end
```

## 4. Análisis de Costes y Aclaración sobre Egress

Esta arquitectura está diseñada para ser gratuita durante la fase de validación:

*   **Scale-to-Zero:** Cloud Run y Cloud Functions son el corazón de la estrategia de coste cero. Si no hay peticiones, no hay instancias en ejecución, por lo que no hay coste.
*   **Coste de Egress:**
    1.  **Cloud Run -> Gemini API:** Es egress a internet, pero el tamaño de la petición (texto) es minúsculo, por lo que el coste es insignificante y cubierto por la capa gratuita.
    2.  **Gemini API -> Cloud Run:** Es **Ingress** para Cloud Run, y por lo tanto, **GRATIS**.
    3.  **Cloud Run -> Usuario Final:** Este es el egress principal a considerar. Sin embargo, la capa gratuita de Cloud Run incluye varios GB de egress al mes. Para un servicio que devuelve texto, este límite es extremadamente generoso y no será un problema durante mucho tiempo.

## 5. Conclusión

Esta variante arquitectónica usando los servicios "Always Free" de GCP es la opción recomendada para proceder con el MVP. Ofrece una combinación ideal de coste cero, bajo mantenimiento y una ruta de escalado clara, permitiéndonos enfocarnos en "aprender, hacer y vender".
