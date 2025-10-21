# Variante de Arquitectura (Plan B): Supabase como Backend (BaaS)

## 1. Filosofía de esta Variante

Esta arquitectura representa un cambio de enfoque: en lugar de construir nuestro propio backend sobre la infraestructura de la nube (IaaS/PaaS), utilizamos una plataforma de Backend como Servicio (BaaS). El objetivo es **maximizar la velocidad de desarrollo y minimizar la gestión de infraestructura**.

Es ideal si la prioridad es lanzar un MVP lo más rápido posible, con un equipo pequeño y sin querer lidiar con la complejidad de AWS o GCP.

## 2. ¿Cómo Cambia la Arquitectura con Supabase?

Supabase no es solo una base de datos, es un conjunto de herramientas que **reemplaza la necesidad de nuestro backend de FastAPI/Cloud Run**.

*   **El Monolito Modular Desaparece:** No necesitamos construir, contenedorizar ni desplegar nuestra propia aplicación de servidor. Supabase nos da la base de datos, la API y la autenticación de forma automática.
*   **La Lógica de Negocio se Mueve a Funciones Serverless:** Nuestra lógica específica, como llamar a la API de Gemini, se implementa como una **Supabase Edge Function** (que usa Deno/TypeScript).

### Mapeo de Componentes a Servicios de Supabase

| Componente de Arquitectura | Servicio Supabase Correspondiente | Razón / Beneficio | 
| :--- | :--- | :--- |
| **Backend (API + Lógica de Usuario)** | **Supabase Auth + Auto-Generated APIs** | Supabase crea automáticamente una API RESTful sobre tu base de datos. La gestión de usuarios ya viene resuelta. | 
| **Base de Datos (PostgreSQL)** | **Supabase DB** | Una base de datos PostgreSQL completa y gestionada, incluida en la plataforma. | 
| **Lógica de IA (FaaS)** | **Supabase Edge Functions** | Aquí es donde escribimos nuestro código para llamar a Gemini. Son funciones serverless, similares a Lambda/Cloud Functions. | 
| **Gestor de Secretos** | **Supabase Project Environment Variables** | Podemos almacenar de forma segura nuestra API Key de Gemini como un secreto en el dashboard del proyecto. | 

## 3. Diagrama de Arquitectura con Supabase

El diagrama se simplifica drásticamente:

```mermaid
graph TD
    subgraph "Cliente"
        A[Frontend App Embebida en Shopify]
    end

    subgraph "Plataforma Supabase (BaaS)"
        A -- Petición de datos (ej. perfil) --> B{API Automática de Supabase};
        B -- Accede a la base de datos --> D[(Base de Datos PostgreSQL)];
        A -- Petición de generación de descripción --> C[Supabase Edge Function];
        C -- Obtiene API Key --> E[Secretos del Proyecto];
    end
    
    subgraph "Servicios Externos"
        C -- Llama con API Key --> F[Google Gemini API];
    end
```

## 4. Análisis de Ventajas y Desventajas

### Ventajas

*   **Velocidad de Desarrollo Extrema:** Es la ruta más rápida al MVP. Te ahorras semanas de desarrollo de backend (autenticación, APIs CRUD, etc.).
*   **Cero DevOps:** No hay contenedores, ni redes virtuales, ni balanceadores de carga que gestionar. Supabase se encarga de todo.
*   **Coste Cero para Empezar:** La capa gratuita es muy generosa y perfecta para validar una idea.
*   **Menos Código que Mantener:** Al eliminar todo el backend, la base de código se reduce drásticamente.

### Desventajas

*   **Menos Control (Vendor Lock-in):** Estás atado a la plataforma de Supabase. Migrar a tu propia infraestructura en el futuro requeriría un esfuerzo considerable.
*   **Limitaciones de la Plataforma:** Si necesitas una lógica de negocio muy compleja y específica que no encaja bien en funciones serverless, podrías encontrar limitaciones.
*   **Cambio de Lenguaje:** Las Edge Functions de Supabase usan **TypeScript/JavaScript (Deno)**. No podríamos usar Python para nuestra lógica de IA.

## 5. Conclusión

Supabase es una opción **excelente y muy pragmática** para una startup que quiere moverse a la máxima velocidad. Es ideal para construir el MVP, validar el mercado y conseguir los primeros usuarios. El "coste" de esta velocidad es una menor flexibilidad y un mayor acoplamiento a la plataforma a largo plazo.
