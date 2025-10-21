# Diseño del Esquema de la Base de Datos (Supabase)

Este documento define el esquema de la base de datos para el proyecto. Está basado en los principios definidos en `05_database_design_principles.md`.

## Leyenda

- **PK**: Primary Key (Clave Primaria)
- **FK**: Foreign Key (Clave Foránea)

---

## Tabla: `tenants`

Almacena la información de cada cliente (tenant) en nuestro sistema SaaS. Cada tenant tiene sus propios recursos aislados.

| Columna | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK, `default gen_random_uuid()` | Identificador único del tenant. |
| `created_at` | `timestamptz` | `not null`, `default now()` | Fecha de creación del tenant. |
| `name` | `text` | `not null` | Nombre del tenant (ej. "La Empresa de Juan"). |
| `plan_id` | `text` | | ID del plan de suscripción (ej. "free", "pro"). |

---

## Tabla: `profiles`

Extiende la tabla `auth.users` de Supabase para almacenar datos públicos y específicos de la aplicación para cada usuario.

| Columna | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK, FK -> `auth.users.id` | Identificador único del usuario. Coincide con el ID de `auth.users`. |
| `updated_at` | `timestamptz` | `default now()` | Fecha de la última actualización del perfil. |
| `full_name` | `text` | | Nombre completo del usuario. |
| `avatar_url` | `text` | | URL del avatar del usuario. |

---

## Tabla: `memberships`

Tabla pivote que asocia a los usuarios (`profiles`) con los tenants (`tenants`) y define su rol.

| Columna | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `bigint` | PK, `identity` | Identificador único de la membresía. |
| `user_id` | `uuid` | FK -> `profiles.id` | ID del usuario. |
| `tenant_id` | `uuid` | FK -> `tenants.id` | ID del tenant al que pertenece el usuario. |
| `role` | `text` | `not null` | Rol del usuario en el tenant (ej. "admin", "member"). |
| `created_at` | `timestamptz` | `default now()` | Fecha de creación de la membresía. |

*Constraint*: `UNIQUE(user_id, tenant_id)` para asegurar que un usuario solo puede tener un rol por tenant.

---

## Tabla: `products`

Almacena los productos, posiblemente sincronizados desde WooCommerce.

| Columna | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `bigint` | PK, `identity` | Identificador único del producto. |
| `tenant_id` | `uuid` | FK -> `tenants.id` | Tenant al que pertenece el producto. |
| `name` | `text` | `not null` | Nombre del producto. |
| `description` | `text` | | Descripción del producto. |
| `price` | `numeric` | `not null`, `default 0` | Precio del producto. |
| `sku` | `text` | | Stock Keeping Unit. |
| `woocommerce_id` | `bigint` | `unique` | ID del producto en WooCommerce para la sincronización. |
| `created_at` | `timestamptz` | `default now()` | Fecha de creación. |

---

## Tabla: `orders`

Almacena la información de los pedidos.

| Columna | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `bigint` | PK, `identity` | Identificador único del pedido. |
| `tenant_id` | `uuid` | FK -> `tenants.id` | Tenant al que pertenece el pedido. |
| `customer_id` | `uuid` | FK -> `profiles.id` | Cliente que realizó el pedido. |
| `total_amount` | `numeric` | `not null` | Monto total del pedido. |
| `status` | `text` | `not null`, `default 'pending'` | Estado del pedido (ej. 'pending', 'completed', 'cancelled'). |
| `woocommerce_order_id` | `bigint` | `unique` | ID del pedido en WooCommerce. |
| `created_at` | `timestamptz` | `default now()` | Fecha de creación. |
