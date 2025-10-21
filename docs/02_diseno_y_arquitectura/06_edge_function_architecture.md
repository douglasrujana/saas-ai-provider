# Arquitectura y Organización de Edge Functions

## 1. Metáfora Principal: La Biblioteca Digital

Para organizar nuestras Edge Functions de Supabase, adoptaremos la metáfora de una **biblioteca digital**. En una biblioteca, los libros se organizan por temas, autores y colecciones para facilitar su descubrimiento y uso. De manera similar, nuestras funciones (nuestros "libros") se organizarán de forma lógica para promover la claridad, la reutilización y la mantenibilidad.

El objetivo es evitar un único directorio `functions/` monolítico y caótico. En su lugar, crearemos una estructura que refleje la lógica de nuestro negocio.

## 2. El Sistema de Clasificación: Organización por Área de Negocio

Rechazamos organizar las funciones por "caso de uso" o "algoritmo" como criterio principal, ya que puede ser demasiado granular y llevar a la duplicación. En su lugar, nuestro principal sistema de clasificación será por **Área de Negocio (Business Domain)**.

Esta estrategia alinea directamente el código con el valor que aporta al negocio, haciendo la arquitectura más intuitiva para los desarrolladores actuales y futuros.

### Estructura de Carpetas Propuesta

```
supabase/
└── functions/
    ├── _shared/
    │   ├── middleware/
    │   │   ├── auth.ts
    │   │   └── validation.ts
    │   ├── services/
    │   │   ├── llmAdapter.ts
    │   │   └── supabaseAdmin.ts
    │   └── types/
    │       └── index.ts
    |
    ├── marketing/
    │   ├── landing-page-contact/
    │   │   └── index.ts
    │   └── newsletter-signup/
    │       └── index.ts
    |
    ├── core-product/
    │   ├── generate-text-from-prompt/
    │   │   └── index.ts
    │   ├── get-user-history/
    │   │   └── index.ts
    │   └── manage-subscription/
    │       └── index.ts
    |
    └── operations/
        ├── process-nightly-billing/
        │   └── index.ts
        └── health-check/
            └── index.ts
```

### Justificación de la Estructura

1.  **`_shared/` (La Sala de Referencia):**
    - **Propósito:** Contiene código común, reutilizable por múltiples funciones. Es el equivalente a los libros de referencia, diccionarios o manuales técnicos de la biblioteca.
    - **`middleware/`:** Lógica que se ejecuta antes de la lógica principal de la función (ej. `auth.ts` para verificar el JWT, `validation.ts` para validar la entrada).
    - **`services/`:** Clientes o adaptadores para servicios externos (ej. `llmAdapter.ts` para hablar con OpenAI/Gemini, `supabaseAdmin.ts` para operaciones con privilegios).
    - **`types/`:** Definiciones de tipos de TypeScript (ej. `interface RequestBody`) para garantizar la consistencia.

2.  **`marketing/` (La Sección de Marketing):**
    - **Propósito:** Agrupa todas las funciones relacionadas con la adquisición de clientes y la comunicación pública.
    - **Ejemplos:** `landing-page-contact` (procesa el formulario de contacto), `newsletter-signup`.

3.  **`core-product/` (La Colección Principal):**
    - **Propósito:** Contiene la lógica central de nuestra aplicación SaaS. Son los "best-sellers" y el motivo principal por el que los usuarios visitan nuestra biblioteca.
    - **Ejemplos:** `generate-text-from-prompt` (el corazón de la IA), `get-user-history`, `manage-subscription` (interactúa con Stripe).

4.  **`operations/` (El Archivo y Mantenimiento):**
    - **Propósito:** Funciones internas, tareas programadas (cron jobs) y utilidades para mantener el sistema funcionando.
    - **Ejemplos:** `process-nightly-billing`, `health-check`.

## 3. El "Libro": Anatomía de una Función Individual

Cada función individual (ej. `generate-text-from-prompt/`) es un "libro" autocontenido.

- **`index.ts`:** Es el punto de entrada de la función. Su responsabilidad es clara: orquestar la llamada. Importa el middleware necesario de `_shared/`, llama a los servicios que necesita y ejecuta su lógica específica.
- **Archivos Adicionales:** Si una función se vuelve muy compleja, puede tener archivos adicionales dentro de su propia carpeta (ej. `helpers.ts`), pero esto debería ser la excepción, no la regla.

## 4. Ventajas de esta Arquitectura

- **Escalabilidad:** Añadir una nueva funcionalidad es tan simple como crear una nueva carpeta en el área de negocio correspondiente.
- **Claridad:** Es fácil para un desarrollador encontrar el código relevante para una funcionalidad específica.
- **Mantenibilidad:** El código compartido en `_shared/` reduce la duplicación. Un cambio en la lógica de autenticación solo se realiza en un lugar.
- **Propiedad del Código:** Facilita la asignación de la propiedad del código a equipos específicos a medida que la organización crece (ej. el equipo de producto es dueño de `core-product/`).