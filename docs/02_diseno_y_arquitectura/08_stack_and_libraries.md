# 08. Decisiones de Stack y Librerías Clave

Este documento formaliza las decisiones críticas sobre las tecnologías y librerías que formarán el núcleo de nuestro stack de desarrollo. Estas elecciones están optimizadas para la velocidad de desarrollo, la experiencia del desarrollador, la escalabilidad y la robustez del producto final.

## 1. Comunicación del Backend (Edge Functions)

### Decisión: RESTful con Tipado Compartido

Aunque tRPC ofrece una excelente experiencia de desarrollo, su implementación en un entorno serverless como Supabase Edge Functions introduce una complejidad innecesaria. Adoptaremos un enfoque más nativo y estándar.

- **Patrón:** API RESTful clásica. Cada función es un endpoint independiente que responde a métodos HTTP (`GET`, `POST`, etc.).
- **Seguridad de Tipos (Type Safety):** Para lograr una seguridad de tipos de extremo a extremo similar a la de tRPC, implementaremos un **directorio de tipos compartidos**.
  - **Ubicación:** `supabase/_shared/types/`
  - **Funcionamiento:**
    1.  Este directorio contendrá todas las definiciones de `interface` y `type` de TypeScript para las peticiones y respuestas de nuestras APIs.
    2.  Las Edge Functions importarán estos tipos para validar sus entradas y conformar sus salidas.
    3.  La aplicación Frontend importará exactamente los mismos tipos para construir las peticiones y consumir las respuestas.
  - **Ventaja:** El compilador de TypeScript nos avisará inmediatamente si hay una discrepancia entre lo que el frontend envía y lo que el backend espera (y viceversa), eliminando una clase entera de bugs en tiempo de ejecución.

## 2. Stack de Frontend

### Decisión: React con el framework Next.js

La aplicación principal será un dashboard interactivo y complejo. La elección del framework de frontend es crítica para la productividad y la calidad del producto.

- **Framework Principal:** **React**.
- **Meta-Framework:** **Next.js**.

**Justificación:**

1.  **Ecosistema y Productividad:** React posee el ecosistema más grande y maduro. Esto se traduce en una aceleración directa del desarrollo:
    - **Librerías de Componentes UI:** Podremos usar soluciones de clase mundial como **Shadcn/UI**, **Material UI (MUI)** o **Mantine** para construir una interfaz de usuario pulida y accesible rápidamente.
    - **Gestión de Datos de Servidor:** **TanStack Query (React Query)** será una librería clave. Simplificará drásticamente toda la lógica de fetching, cacheo, revalidación y mutación de datos contra nuestras Edge Functions y la API de Supabase.
    - **Gestión de Estado:** Para el estado global del cliente, usaremos soluciones ligeras y modernas como **Zustand** o **Jotai**.

2.  **Talento y Comunidad:** El pool de talento para React es el más grande, facilitando la contratación y la resolución de problemas a través del vasto conocimiento comunitario.

3.  **Robustez de Next.js:** Next.js nos proporciona de base un conjunto de optimizaciones y características de producción probadas en batalla: renderizado híbrido (SSR/SSG/ISR), optimización de imágenes, un sistema de enrutamiento basado en ficheros intuitivo y un rendimiento excelente.

### Alternativas Consideradas

- **SvelteKit:** Una opción técnicamente excelente, pero con un ecosistema más joven que podría ralentizar el desarrollo al requerir la construcción de más componentes desde cero.
- **HTMX/Alpine.js:** Considerados ideales para sitios con menos interactividad, como podría ser un futuro sitio de marketing, pero insuficientes para la complejidad de estado de la aplicación SaaS principal.

## 3. Integraciones Clave

- **Supabase Client:** La librería cliente de Supabase (`@supabase/supabase-js`) será el principal SDK en el frontend para interactuar con la autenticación y la base de datos (respetando siempre las políticas de RLS).
- **WooCommerce:** La comunicación con WooCommerce se realizará **exclusivamente desde las Edge Functions**. El frontend nunca tendrá acceso directo a la API de WooCommerce. Una Edge Function (`/functions/v1/sync-woocommerce-product`) actuará como un proxy seguro, manejando las claves de API de forma segura a través de Supabase Secrets.
