# Arquitectura de Alto Nivel - AI E-commerce Co-pilot

Este documento describe la arquitectura técnica para el MVP. El diseño busca ser simple, escalable y seguro, utilizando tecnologías modernas y servicios gestionados para acelerar el desarrollo.

## 1. Componentes Principales

1.  **Shopify App Frontend:** Una aplicación embebida en el panel de administrador de Shopify. Será construida con **React** y la librería **Shopify Polaris** para una integración visual nativa. Se encargará de capturar la entrada del usuario y mostrar los resultados.

2.  **API Backend (Nuestro Servicio):** El cerebro de la operación. Una API RESTful desarrollada en **Python con FastAPI** (o Node.js con Express). Se encargará de:
    *   Autenticar las peticiones desde la App de Shopify.
    *   Gestionar la lógica de usuarios y suscripciones.
    *   Validar cuotas de uso.
    *   Orquestar las llamadas a la API de IA externa (Prompt Engineering).
    *   Almacenar datos en nuestra base de datos.

3.  **Base de Datos:** Una base de datos **PostgreSQL** (gestionada, ej: Amazon RDS o similar) para almacenar información de usuarios, tiendas, suscripciones y logs de uso.

4.  **Servicio de IA Externo:** Utilizaremos la **API de Google Gemini (versión gratuita)** para la generación de texto. Esta es una decisión estratégica para validar el mercado con costos mínimos. Abstraeremos la comunicación con esta API a través de nuestro backend para poder cambiar de proveedor en el futuro si es necesario.

## 2. Diagrama de Flujo de Datos (MVP)

Este diagrama ilustra el flujo de una petición para generar una descripción de producto.

```mermaid
graph TD
    subgraph "Panel de Shopify"
        A[Admin de la Tienda] -- 1. Abre la App --> B(Frontend App Embebida);
    end

    subgraph "Nuestra Infraestructura (BaaS)"
        B -- 2. Petición API (HTTPS) con datos del producto --> C{API Backend};
        C -- 3. Valida usuario y cuota --> D[(Base de Datos PostgreSQL)];
        C -- 4. Construye el prompt y llama a la IA --> E[Google Gemini API];
        E -- 5. Devuelve texto generado --> C;
        C -- 6. Registra el uso --> D;
        C -- 7. Devuelve las descripciones al frontend --> B;
    end

    B -- 8. Muestra las opciones --> A;
```

## 3. Descripción del Flujo

1.  **Inicio:** El usuario (Ana) está en la página de un producto en su panel de Shopify y hace clic en nuestro botón "Generar Descripción con IA".
2.  **Petición Frontend:** Nuestra App de Shopify (Frontend) envía una petición segura (HTTPS/JWT) a nuestro **API Backend**. La petición contiene el nombre del producto, las palabras clave y el tono de voz seleccionado.
3.  **Validación:** El Backend recibe la petición, autentica al usuario y verifica en la **Base de Datos** si tiene cuota de uso disponible.
4.  **Llamada a la IA:** El Backend construye un prompt optimizado (esta es parte de nuestra "magia") y se lo envía a la **API de Google Gemini**.
5.  **Respuesta de la IA:** Gemini procesa el prompt y devuelve una o más variantes de la descripción del producto.
6.  **Registro:** El Backend guarda un registro de la transacción en la **Base de Datos** (para analíticas y control de cuota).
7.  **Respuesta al Frontend:** El Backend envía las descripciones generadas de vuelta a la App de Shopify.
8.  **Visualización:** El Frontend muestra las opciones al usuario de forma clara, con botones para copiar el texto.

Este diseño separa claramente las responsabilidades, lo que facilita el desarrollo, las pruebas y el escalado futuro.
