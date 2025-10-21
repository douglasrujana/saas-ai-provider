# Principios de Diseño de la Base de Datos

**Versión:** 1.0
**Fecha:** 2025-10-20

## 1. Resumen

Este documento describe los criterios y la estrategia para el diseño de la base de datos de la plataforma. El objetivo es asegurar un modelo de datos seguro, escalable, mantenible y de alto rendimiento.

## 2. Criterios de Diseño

1.  **Normalización (3NF):** Se minimizará la redundancia de datos para garantizar la consistencia y la integridad, almacenando cada pieza de información en un único lugar.
2.  **Integridad Referencial:** Se usarán llaves foráneas (`Foreign Keys`) para mantener relaciones válidas entre las tablas, previniendo datos huérfanos.
3.  **Rendimiento:** Se crearán índices en las columnas usadas para búsquedas frecuentes y se utilizarán los tipos de datos más eficientes para cada caso (`TIMESTAMPTZ`, `UUID`, `JSONB`, etc.).
4.  **Seguridad:** La Seguridad a Nivel de Fila (RLS) será el pilar de nuestra estrategia de seguridad, garantizando el aislamiento de datos a nivel de base de datos.
5.  **Extensibilidad:** El esquema se diseñará de forma modular para facilitar la adición de nuevas funcionalidades sin requerir refactorizaciones masivas.

## 3. Estrategia Multi-Tenancy

Se ha decidido adoptar un enfoque **Multi-Tenant** desde el inicio, utilizando un modelo de **Base de Datos Compartida y Esquema Compartido**.

*   **Definición de Tenant:** Para el MVP, un `tenant` es un `usuario` individual. El diseño prevé que en el futuro un `tenant` pueda ser una entidad más compleja, como un "Equipo" o "Workspace".
*   **Implementación:**
    *   Todas las tablas que contienen datos específicos de un tenant incluirán una columna discriminadora `tenant_id`.
    *   Esta columna `tenant_id` será una llave foránea que referenciará el `id` del usuario en la tabla `auth.users` de Supabase.
    *   La separación y el aislamiento de los datos de cada tenant se garantizarán de forma estricta mediante el uso de políticas de **Seguridad a Nivel de Fila (RLS)**.
