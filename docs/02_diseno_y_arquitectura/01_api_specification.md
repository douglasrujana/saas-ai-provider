# Especificación de API (OpenAPI 3.0)

Este documento define el contrato de nuestra API RESTful para el MVP. Usar esta especificación nos permite tener una única fuente de verdad para los endpoints, sus parámetros y sus respuestas.

---

```yaml
openapi: 3.0.0
info:
  title: "AI E-commerce Co-pilot API"
  version: "v1.0.0"
  description: "API para proveer servicios de IA a plataformas de e-commerce."

servers:
  - url: "https://api.aieco-pilot.com/v1"
    description: "Servidor de Producción"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []

paths:
  /generate/description:
    post:
      summary: "Genera descripciones de producto"
      description: "Recibe información de un producto y devuelve varias opciones de descripción generadas por IA."
      tags:
        - Generation

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                productName:
                  type: string
                  description: "El nombre del producto."
                  example: "Collar de Plata Luna Creciente"
                keywords:
                  type: array
                  items:
                    type: string
                  description: "Lista de palabras clave que describen el producto."
                  example: ["plata 925", "hecho a mano", "minimalista"]
                tone:
                  type: string
                  enum: ["Profesional", "Amistoso", "Lujoso"]
                  default: "Amistoso"
                  description: "El tono de voz deseado para la descripción."
              required:
                - productName
                - keywords

      responses:
        "200":
          description: "Operación exitosa. Devuelve las descripciones generadas."
          content:
            application/json:
              schema:
                type: object
                properties:
                  suggestions:
                    type: array
                    items:
                      type: string
                    example: 
                      - "Descubre la elegancia celestial con nuestro collar de plata..."
                      - "Hecho a mano con amor, este collar de plata 925 captura..."

        "400":
          description: "Petición inválida. Faltan parámetros o tienen un formato incorrecto."

        "401":
          description: "No autorizado. El token JWT es inválido o ha expirado."

        "402":
          description: "Pago requerido. El usuario ha excedido su cuota de generaciones."

        "500":
          description: "Error interno del servidor."
```
