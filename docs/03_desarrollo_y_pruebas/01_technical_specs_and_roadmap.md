# Hoja de Ruta Técnica y Especificaciones

Este documento detalla la hoja de ruta para el desarrollo del proyecto, estructurada en objetivos, fases y tareas.

## Leyenda

- `[ ]` Tarea pendiente
- `[x]` Tarea completada
- `(depende de: #ID)` La tarea no puede comenzar hasta que la tarea con el ID referenciado esté completa.

---

## Fase 1: Configuración del Entorno y Cimientos

| ID | Tarea | Estado | Dependencias | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **1.1** | **Configuración del Entorno de Desarrollo** | | | |
| 1.1.1 | Inicializar el monorepo con `pnpm-workspace.yaml`. | `[ ]` | | Usaremos pnpm workspaces para gestionar los paquetes. |
| 1.1.2 | Configurar herramientas de linting y formato (ESLint, Prettier). | `[ ]` | | Asegura un estilo de código consistente. |
| 1.1.3 | Configurar TypeScript base para todo el proyecto. | `[ ]` | | `tsconfig.base.json` en la raíz. |
| **1.2** | **Definición de la Arquitectura (Supabase)** | | | |
| 1.2.1 | Diseñar el esquema de la base de datos en Supabase. | `[ ]` | | Basado en `05_database_design_principles.md`. |
| 1.2.2 | Implementar el esquema inicial usando migraciones de Supabase. | `[ ]` | `(depende de: 1.2.1)` | |
| 1.2.3 | Configurar políticas de Row Level Security (RLS). | `[ ]` | `(depende de: 1.2.2)` | Crítico para la seguridad. |

---

## Fase 2: Backend y Lógica de Negocio (Edge Functions)

| ID | Tarea | Estado | Dependencias | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **2.1** | **API de Comunicación Interna** | | | |
| 2.1.1 | Decidir entre tRPC y RESTful para la comunicación Edge Function <-> Frontend. | `[ ]` | | Analizar pros y contras para nuestro caso de uso. |
| 2.1.2 | Implementar un "Hola Mundo" de Edge Function con TypeScript. | `[ ]` | `(depende de: 1.1.1)` | Para validar el setup de Supabase. |
| 2.1.3 | Configurar la autenticación de usuarios (Supabase Auth). | `[ ]` | `(depende de: 1.2.3)` | |
| **2.2** | **Integración con WooCommerce** | | | |
| 2.2.1 | Investigar y diseñar la estrategia de integración con WooCommerce. | `[ ]` | | API REST, Webhooks, o un plugin a medida. |
| 2.2.2 | Crear Edge Function para sincronizar datos desde WooCommerce. | `[ ]` | `(depende de: 2.1.2, 2.2.1)` | Clientes, Productos, Pedidos. |

---

## Fase 3: Frontend y Experiencia de Usuario

| ID | Tarea | Estado | Dependencias | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **3.1** | **Selección y Configuración del Framework** | | | |
| 3.1.1 | Decisión final del framework frontend (React/Next.js vs SvelteKit vs otros). | `[ ]` | | Basado en `08_stack_and_libraries.md` y la decisión de API (2.1.1). |
| 3.1.2 | Inicializar la aplicación frontend dentro del monorepo. | `[ ]` | `(depende de: 1.1.1, 3.1.1)` | `pnpm create ...` |
| **3.2** | **Desarrollo de Componentes de UI** | | | |
| 3.2.1 | Implementar sistema de diseño (ej. TailwindCSS, Shadcn/UI). | `[ ]` | `(depende de: 3.1.2)` | |
| 3.2.2 | Desarrollar componentes de autenticación (Login, Signup, Perfil). | `[ ]` | `(depende de: 2.1.3, 3.2.1)` | |
