# PROJECT BLUEPRINT: AI E-commerce Co-pilot (MVP)

**Versión:** 1.0
**Fecha:** 2025-10-20
**Estado:** Aprobado para Desarrollo

## 1. Visión y Estrategia del Producto

*   **Visión:** Para los dueños de tiendas en Shopify y WooCommerce que luchan por competir, nuestro producto es un BaaS de IA que ofrece herramientas inteligentes y fáciles de integrar para optimizar su negocio.
*   **Misión:** Empoderar a los pequeños y medianos comerciantes con la misma inteligencia artificial que usan los líderes del mercado.
*   **Problema:** Falta de tiempo y recursos, dificultad para personalizar, complejidad técnica de la IA.
*   **Solución MVP:** Un servicio de IA accesible vía una App de Shopify/Plugin de WooCommerce, enfocado inicialmente en la generación automática de descripciones de producto.
*   **Mercado Objetivo:** Dueños de tiendas en Shopify/WooCommerce y agencias de desarrollo que les dan servicio.

## 2. Perfil de Usuario Clave

*   **Nombre:** Ana, la Emprendedora Ocupada.
*   **Rol:** Dueña de una tienda online en Shopify.
*   **Necesidad Clave:** Ahorrar tiempo en tareas repetitivas (como escribir descripciones) y acceder a herramientas avanzadas sin necesidad de conocimientos técnicos ni un gran presupuesto.

## 3. Ruta de Producto por Fases

*   **Fase 1 (MVP): El Gancho Rápido.**
    *   **Objetivo:** Validar la idea y la tecnología con un producto de valor instantáneo.
    *   **Servicio:** Generación Automática de Descripciones de Producto.
*   **Fase 2: La Interacción Inteligente.**
    *   **Objetivo:** Aumentar las ventas y el engagement en las tiendas de los clientes.
    *   **Servicios:** Búsqueda Inteligente, Motor de Recomendaciones Básico.
*   **Fase 3: La Optimización Proactiva.**
    *   **Objetivo:** Ofrecer insights de negocio estratégicos.
    *   **Servicios:** Segmentación de Clientes, Análisis de Sentimiento de Reseñas.

## 4. Arquitectura Tecnológica (Decisión Final)

*   **Plataforma:** **Supabase (Backend as a Service)**.
*   **Razón:** Máxima velocidad de desarrollo, coste cero para el MVP, y cero gestión de infraestructura (DevOps), permitiendo un enfoque total en el producto.
*   **Stack Técnico:**
    *   **Backend & Base de Datos:** Supabase (PostgreSQL, Auth, Auto-generated APIs).
    *   **Lógica de IA Custom:** **Supabase Edge Functions** (escritas en **TypeScript/Deno**).
    *   **Frontend:** React (para la App de Shopify).

### Diagrama de Arquitectura con Supabase

```mermaid
graph TD
    subgraph "Cliente"
        A[Frontend App Embebida en Shopify]
    end
    subgraph "Plataforma Supabase (BaaS)"
        A -- Petición de datos --> B{API Automática de Supabase};
        B -- Accede a la base de datos --> D[(Base de Datos PostgreSQL)];
        A -- Petición de generación --> C[Supabase Edge Function: generate-description];
        C -- Obtiene API Key --> E[Secretos del Proyecto];
    end
    subgraph "Servicios Externos"
        C -- Llama con API Key --> F[Google Gemini API];
    end
```

## 5. Plan de Desarrollo del MVP (Fase 1)

### 5.1. Requisitos (User Stories)

*   **Como** Ana, **quiero** instalar la app desde la Shopify App Store, **para** empezar a usarla inmediatamente.
*   **Como** Ana, **quiero** un botón "Generar Descripción con IA" en mi página de producto, **para** acceder a la función en mi flujo de trabajo.
*   **Como** Ana, **quiero** introducir palabras clave y un tono, **para** darle contexto a la IA.
*   **Como** Ana, **quiero** recibir 3 opciones de descripción, **para** poder elegir la que más me guste.

### 5.2. Artefactos Técnicos

#### Esquema de Base de Datos (SQL)

```sql
-- Tabla para almacenar datos adicionales del perfil de usuario
-- Se vincula al usuario de Supabase Auth a través de su ID.
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name TEXT,
  store_url TEXT
);

-- Tabla para registrar el uso de la funcionalidad de IA
CREATE TABLE public.usage_logs (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  tenant_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
  service_called TEXT NOT NULL, -- ej. 'generate-description'
  metadata JSONB -- Para guardar datos extra, como el input del usuario
);
```

#### Especificación de la Edge Function `generate-description`

*   **Endpoint:** `/functions/v1/generate-description`
*   **Método:** `POST`
*   **Autenticación:** Requiere token JWT de usuario de Supabase.
*   **Body (Request):** `{"productName": "string", "keywords": ["string"], "tone": "string"}`
*   **Response (Success):** `{"suggestions": ["string", "string", "string"]}`

## 6. Pasos de Implementación (Workflow)

1.  **Instalar Herramientas:** Instalar la CLI de Supabase (`npm i -g supabase`).
2.  **Inicializar Proyecto:** Ejecutar `supabase init` en la raíz del proyecto para crear la carpeta `supabase`.
3.  **Definir Esquema:** Crear un archivo `supabase/migrations/0001_initial_schema.sql` y pegar el código SQL de arriba.
4.  **Aplicar Esquema Localmente:** Ejecutar `supabase db reset` para levantar la base de datos local con estas tablas.
5.  **Crear Edge Function:** Ejecutar `supabase functions new generate-description`.
6.  **Desarrollar Lógica de la Función:** Escribir el código en TypeScript en el archivo recién creado para llamar a la API de Gemini.
7.  **Desarrollar Frontend:** Iniciar el proyecto de la App de Shopify (React) que consumirá esta Edge Function.
8.  **Probar End-to-End:** Probar el flujo completo de forma local.

---
**FIN DEL DOCUMENTO**
