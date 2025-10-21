# Variante de Arquitectura: Enfoque Lean con AWS (Free Tier 12 Meses)

## 1. Filosofía de esta Variante

Esta arquitectura está diseñada para aprovechar al máximo los dos meses restantes de la capa gratuita de 12 meses de AWS. El objetivo es tener un entorno de producción robusto con coste cero durante este periodo de validación intensiva. Se priorizan servicios con capas "Siempre Gratis" (Always Free) para una transición más suave pasados los 12 meses.

## 2. Arquitectura Propuesta: Contenedor en App Runner + FaaS

El patrón arquitectónico es consistente, pero se implementa con el ecosistema de servicios de AWS.

| Componente de Arquitectura | Servicio AWS Correspondiente | Razón / Beneficio de la Capa Gratuita | 
| :--- | :--- | :--- |
| **Monolito Modular (FastAPI)** | **AWS App Runner** | Competidor de Cloud Run. Despliega contenedores fácilmente. La capa gratuita de 12 meses cubre las horas de vCPU y memoria. Escala automáticamente, incluyendo a cero (configurable). | 
| **Funciones Serverless (FaaS)** | **AWS Lambda** | El servicio FaaS por excelencia. Tiene una capa "Siempre Gratis" de 1 millón de invocaciones/mes, por lo que su coste seguirá siendo cero después de los 12 meses. | 
| **Base de Datos (PostgreSQL)** | **Amazon RDS** | La capa gratuita de 12 meses incluye 750 horas/mes de una instancia `db.t2.micro` (o similar). Perfecto para nuestra base de datos relacional durante la validación. | 
| **API Gateway / Seguridad** | **Amazon API Gateway** | Ofrece 1 millón de llamadas de API HTTP al mes en su capa "Siempre Gratis". Ideal para exponer y proteger nuestros servicios de forma segura. | 
| **Gestor de Secretos** | **AWS Systems Manager (SSM) Parameter Store** | **Opción clave para coste cero.** A diferencia de AWS Secrets Manager (que puede tener un coste mínimo), el Parameter Store es **gratis** para parámetros estándar, ideal para guardar nuestra API Key de Gemini de forma segura. | 
| **Registro de Contenedores** | **Amazon ECR** | Ofrece una capa "Siempre Gratis" para el almacenamiento de imágenes Docker en repositorios privados. | 

## 3. Diagrama de Arquitectura en AWS

```mermaid
graph TD
    subgraph "Internet"
        A[Usuario/Cliente]
    end

    subgraph "Amazon Web Services (AWS Free Tier)"
        A -- HTTPS --> B(Amazon API Gateway);
        B -- /api/v1/... --> C[AWS App Runner: FastAPI Monolito Modular];
        C -- Petición de generación --> F[AWS Lambda: Llamada a Gemini];
        C -- Lee/Escribe datos de usuario --> D[(Amazon RDS: Base de Datos)];
        F -- Obtiene API Key --> G[(SSM Parameter Store)];
    end
    
    subgraph "Servicios Externos"
        F -- Llama con API Key --> H[Google Gemini API];
    end
```

## 4. Análisis de Costes y Estrategia "Post-12 Meses"

*   **Durante los 2 meses restantes:** Con esta configuración, el coste será CERO. App Runner y RDS están cubiertos por la capa de 12 meses, mientras que Lambda, API Gateway, ECR y SSM Parameter Store están cubiertos por la capa "Siempre Gratis".
*   **¡ALERTA! El "Acantilado" de los 12 meses:** Al finalizar tu periodo de 12 meses, App Runner y, sobre todo, RDS, empezarán a generar costes aunque tengan poco uso. 
*   **Plan de Mitigación Post-12 Meses:**
    1.  **Base de Datos (El más crítico):** Migrar la base de datos de RDS a una solución con capa gratuita permanente. Opciones: A) Usar **Amazon DynamoDB** (NoSQL de AWS, con capa siempre gratis), o B) Usar un proveedor externo como **Supabase** o **Neon** que ofrecen PostgreSQL gestionado con una generosa capa gratuita.
    2.  **Computo:** AWS App Runner tiene una capa gratuita continua, pero es menos generosa que la de los 12 meses. Para bajo tráfico, el coste seguirá siendo muy bajo o nulo.

## 5. Conclusión

Esta arquitectura es extremadamente potente y una excelente opción para los próximos dos meses. Nos permite validar el producto en un entorno líder en la industria sin coste alguno. Sin embargo, requiere tener un plan claro para la migración de la base de datos en 2 meses para evitar una factura inesperada.
