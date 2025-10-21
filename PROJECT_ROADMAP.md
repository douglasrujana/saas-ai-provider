# Hoja de Ruta Maestra del Proyecto: AI SaaS Provider

**Propósito:** Este documento es la fuente única de verdad para el desarrollo del proyecto. Define las fases, objetivos y tareas en un orden secuencial, especificando las dependencias entre ellas. Una tarea no puede comenzar hasta que sus dependencias estén marcadas como completadas.

---

## Fase 0: Fundamentos y Configuración

**Objetivo:** Establecer el andamiaje técnico y los procesos de calidad necesarios para un desarrollo rápido y seguro. Es la cimentación de la casa.

- [ ] **0.1.** Inicializar el repositorio de código. (`git init`)
- [ ] **0.2.** Inicializar el proyecto de Supabase. (`supabase init`) 
  - *Dependencia: 0.1*
- [ ] **0.3.** Inicializar el proyecto Frontend con Next.js. (`npx create-next-app@latest`) 
  - *Dependencia: 0.1*
- [ ] **0.4.** Crear la migración inicial de la Base de Datos (tablas `tenants`, `profiles`).
  - *Dependencia: 0.2*
- [ ] **0.5.** Configurar el framework de pruebas (Vitest/Jest) en el proyecto Next.js.
  - *Dependencia: 0.3*
- [ ] **0.6.** Configurar el pipeline básico de CI/CD (GitHub Actions) que ejecute linter y pruebas en cada push.
  - *Dependencia: 0.4, 0.5*
- [ ] **0.7.** Integrar un servicio de seguimiento de errores (Sentry).
  - *Dependencia: 0.3*

---

## Fase 1: MVP - Núcleo de Autenticación y Multi-Tenancy

**Objetivo:** Permitir que los usuarios se registren, inicien sesión y tengan un espacio de trabajo propio y seguro, completamente aislado de otros usuarios.

- [ ] **1.1.** Construir las páginas y componentes de UI para Registro, Inicio de Sesión y "Olvidé mi contraseña".
  - *Dependencia: 0.3*
- [ ] **1.2.** Implementar el `authService` (adaptador de autenticación) que encapsula la lógica de Supabase Auth.
  - *Dependencia: 1.1*
- [ ] **1.3.** Configurar un Trigger de Base de Datos en Supabase que cree automáticamente un `tenant` y un `profile` cuando un nuevo usuario se registra en `auth.users`.
  - *Dependencia: 0.4*
- [ ] **1.4.** Implementar las políticas de Row Level Security (RLS) para el aislamiento de tenants. La regla principal será `USING (tenant_id = auth.uid())`.
  - *Dependencia: 1.3*
- [ ] **1.5.** Crear la página principal del "Dashboard", protegida por autenticación.
  - *Dependencia: 1.2*

---

## Fase 2: MVP - Funcionalidad Principal del Producto

**Objetivo:** Entregar la propuesta de valor central de la aplicación: la capacidad de generar texto a partir de un prompt.

- [ ] **2.1.** Crear la Edge Function `generate-text` incluyendo validación de entradas con Zod.
  - *Dependencia: Fase 0 completada*
- [ ] **2.2.** Implementar el `llmAdapter` en `_shared/services` para abstraer la comunicación con el proveedor de LLM (OpenAI, Gemini, etc.).
  - *Dependencia: 2.1*
- [ ] **2.3.** Construir la UI principal del generador: un área de texto para el prompt, un botón de "Generar" y un área para mostrar el resultado.
  - *Dependencia: 1.5*
- [ ] **2.4.** Conectar la UI del generador con la Edge Function `generate-text` usando TanStack Query para gestionar el estado de la petición.
  - *Dependencia: 2.1, 2.3*
- [ ] **2.5.** Crear la tabla `generation_history` en la base de datos (vía migración) con su respectiva política RLS.
  - *Dependencia: 1.4*
- [ ] **2.6.** Modificar la Edge Function `generate-text` para que guarde cada generación exitosa en la tabla `generation_history`.
  - *Dependencia: 2.5, 2.4*
- [ ] **2.7.** Construir la UI para mostrar al usuario su historial de generaciones.
  - *Dependencia: 2.6*

---

## Fase 3: MVP - Billing y Suscripciones

**Objetivo:** Integrar un sistema de pago para que los usuarios puedan suscribirse a un plan y desbloquear el uso de la aplicación.

- [ ] **3.1.** Configurar los productos y planes en el proveedor de pagos (WooCommerce o Stripe).
- [ ] **3.2.** Crear la Edge Function `create-checkout-session` que se comunica con el proveedor de pagos para iniciar una compra.
  - *Dependencia: Fase 1 completada*
- [ ] **3.3.** Crear la Edge Function `webhook-listener` para recibir y procesar eventos del proveedor de pagos (ej. `checkout.session.completed`).
  - *Dependencia: 3.2*
- [ ] **3.4.** Añadir campos de suscripción (`plan`, `subscription_status`, `current_period_end`) a la tabla `tenants` vía migración.
  - *Dependencia: 1.3*
- [ ] **3.5.** Implementar la lógica en el `webhook-listener` para actualizar el estado de la suscripción del usuario en la base de datos.
  - *Dependencia: 3.3, 3.4*
- [ ] **3.6.** Construir la UI de la página de "Precios" y el portal de cliente para gestionar la suscripción.
  - *Dependencia: 1.5*
- [ ] **3.7.** Implementar la lógica de negocio que restrinja el uso de la funcionalidad principal (`generate-text`) a los usuarios con una suscripción activa.
  - *Dependencia: 3.5, 2.1*

---

## Fase 4: Post-MVP y Crecimiento

**Objetivo:** Añadir funcionalidades que mejoren la retención, la colaboración y la experiencia del usuario.

- [ ] **4.1.** Implementar un sistema de roles de usuario (ej. `admin`, `member`) dentro de un tenant.
- [ ] **4.2.** Construir la UI para que un `admin` de tenant pueda invitar y gestionar miembros de su equipo.
- [ ] **4.3.** Desarrollar un tour de onboarding para nuevos usuarios.
- [ ] **4.4.** Crear un sitio web de marketing para atraer nuevos clientes.
