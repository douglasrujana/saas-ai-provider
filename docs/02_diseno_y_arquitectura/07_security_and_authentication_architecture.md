# Plan de Arquitectura de Seguridad y Autenticación

## 1. Visión y Principios

Aunque delegamos gran parte de la infraestructura de seguridad a Supabase, nuestra responsabilidad es implementar y configurar correctamente sus herramientas, además de añadir nuestras propias capas de seguridad a nivel de aplicación.

Nuestros principios rectores son:

- **Defensa en Profundidad:** No depender de una única capa de seguridad. Combinaremos la seguridad a nivel de base de datos (RLS), a nivel de backend (Edge Functions) y a nivel de cliente.
- **Mínimo Privilegio:** Los usuarios y sistemas solo deben tener acceso a los recursos estrictamente necesarios para realizar sus funciones.
- **Seguridad por Defecto:** Nuestras políticas serán restrictivas por defecto y habilitaremos accesos de forma explícita.
- **Flexibilidad a Futuro:** Diseñaremos la autenticación de forma que podamos cambiar de proveedor en el futuro si es necesario (el concepto de "Adaptador").

## 2. Autenticación

### Proveedor Principal: Supabase Auth

Para el MVP y las fases iniciales, **Supabase Auth** será nuestro proveedor de identidad (IdP) principal. Nos ofrece un sistema robusto y bien integrado con el resto de su ecosistema (especialmente RLS).

- **Estrategias Soportadas:**
  - Email/Contraseña.
  - Proveedores OAuth (Google, GitHub, etc.).
- **Flujo de Autenticación:**
  1. El usuario se registra o inicia sesión a través de la UI de nuestra aplicación.
  2. La biblioteca cliente de Supabase se comunica de forma segura con Supabase Auth.
  3. Tras una autenticación exitosa, Supabase genera un **JSON Web Token (JWT)** que se almacena de forma segura en el cliente.
  4. Este JWT se enviará en la cabecera `Authorization` de cada petición a la API (Base de Datos y Edge Functions).

### El Adaptador de Autenticación

Para evitar un acoplamiento fuerte con Supabase, implementaremos un "Adaptador de Autenticación" en nuestro código.

- **Concepto:** Nuestra aplicación no llamará directamente a `supabase.auth.signIn()`. En su lugar, llamará a una función propia, por ejemplo, `authService.signIn()`.
- **Implementación:** El `authService` será el único módulo que interactúe directamente con la biblioteca de Supabase. Contendrá métodos como `getCurrentUser()`, `signIn()`, `signOut()`, etc.
- **Beneficio:** Si en el futuro decidimos migrar a Auth0, AWS Cognito, o una solución propia, solo tendremos que reescribir la lógica interna del `authService` sin necesidad de refactorizar cada componente de la aplicación que dependa de la autenticación.

## 3. Autorización

La autorización determina a qué datos puede acceder un usuario autenticado.

### Row Level Security (RLS)

RLS es la piedra angular de nuestra estrategia de autorización y multi-tenancy.

- **Política General:** La política por defecto en todas las tablas con datos de tenant será `DENY`.
- **Aislamiento de Tenants:** Crearemos políticas `ALLOW` específicas para cada operación (SELECT, INSERT, UPDATE, DELETE). La cláusula fundamental de estas políticas será siempre:
  ```sql
  USING (tenant_id = auth.uid()) -- O una función que extraiga el tenant_id del JWT
  ```
  Esto garantiza que un usuario del tenant A **nunca** pueda ver o modificar datos del tenant B a nivel de base de datos.

### Roles y Permisos Dentro de un Tenant

Para gestionar permisos más granulares (ej. `admin` vs. `miembro` dentro de un mismo tenant), usaremos metadatos en el JWT o una tabla de roles.

1. **Tabla de Roles:** Crearemos una tabla `user_roles` que vincule `user_id`, `tenant_id` y `role` (ej. 'admin', 'viewer').
2. **RLS con Roles:** Las políticas de RLS podrán hacer `JOIN` con esta tabla para verificar los permisos antes de permitir una operación.

## 4. Seguridad a Nivel de Aplicación (Edge Functions)

Nuestras Edge Functions actuarán como el backend y deben ser seguras.

- **Validación de JWT:** Cada Edge Function que requiera autenticación deberá, como primer paso, verificar la validez del JWT recibido.
- **Validación de Entradas:** NUNCA confiaremos en la entrada del cliente. Usaremos librerías como `zod` para validar el `body`, los parámetros y las cabeceras de cada solicitud. Esto previene ataques de inyección, XSS y corrupción de datos.
- **Gestión de Secretos:** Las claves de API (para OpenAI, Stripe, etc.) se gestionarán exclusivamente a través de Supabase Secrets. **Nunca** se hardcodearán en el código.
  ```bash
  supabase secrets set MY_API_KEY="valor_del_secreto"
  ```
- **Principio de Única Responsabilidad:** Cada función tendrá un propósito claro y limitado, reduciendo la superficie de ataque.

## 5. Seguridad de Infraestructura

Esta área es gestionada en gran medida por Supabase, lo cual es una ventaja clave.

- **SSL/TLS:** Todo el tráfico hacia y desde Supabase (API, base de datos, assets) es encriptado por defecto.
- **Protección DDoS y Firewall:** Supabase provee capas de protección a nivel de red.
- **Backups:** Configuraremos y gestionaremos la política de backups de la base de datos que ofrece Supabase.

## 6. Plan de Acción Inicial

1.  **Configurar Supabase Auth:** Habilitar los proveedores de autenticación (Email/Pass, Google).
2.  **Crear Tabla `tenants` y `profiles`:** Establecer la estructura básica de usuarios y tenants.
3.  **Implementar RLS en Tablas Críticas:** Crear las políticas de `DENY` por defecto y las políticas de aislamiento de tenant iniciales.
4.  **Desarrollar el `authService`:** Crear el adaptador de autenticación como un módulo centralizado.
5.  **Crear Plantilla de Edge Function Segura:** Definir un boilerplate para nuevas funciones que incluya la validación de JWT y de entradas con `zod`.
