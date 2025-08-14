# Challenge Foro Hub - API REST

Este proyecto es una implementación de un foro desarrollado con Java y Spring Boot, donde los usuarios pueden crear tópicos para plantear dudas o sugerencias, y responder a los mismos dentro de una comunidad.


## Características principales

1. **Gestión de tópicos:**
   - Crear, listar, buscar tópico por id, actualizar y eliminar tópicos.
   - Buscar tópicos por palabras clave en el título o contenido.

2. **Gestión de respuestas:**
   - Asociar respuestas a un tópico específico.
   - Seleccionar respuestas como soluciones al tópico.
   - Actualizar el estado del tópico a "Cerrado" cuando tiene al menos una respuesta marcada como solución (pueden seleccionarse más de una).

3. **Autenticación y autorización:**
   - Comprobación de la contraseña hasheada del usuario, almacenada en la DB.
   - Uso de JWT (JSON Web Tokens) para asegurar el acceso a los endpoints.

5. **Documentación interactiva:**
   - Endpoint para probar la API con Swagger: `/swagger-ui.html`.

6. **Persistencia de datos:**
   - Uso de PostgreSQL como base de datos.
   - Migraciones gestionadas con Flyway.

## Tecnologías utilizadas

- **Lenguaje:** Java 17.
- **Frameworks:** Spring Boot 3, Spring Data JPA, Spring Security, Spring Validation.
- **Base de datos:** PostgreSQL.
- **Herramientas adicionales:**
  - Flyway: para control de versiones de la base de datos.
  - Lombok: para reducir el boilerplate de código.
  - BCrypt: para hashear contraseñas de forma segura.
  - springdoc-openapi: para la generación automática de la documentación de la API.

## Endpoints principales

### Tópicos
- **Listar tópicos:** `GET /topicos`
- **Buscar tópico por id** `GET / topicos/{id}`
- **Buscar tópicos por palabras clave:** `POST /topicos/busqueda`
- **Crear un tópico:** `POST /topicos`
- **Actualizar un tópico:** `PUT /topicos/{id}`
- **Eliminar un tópico:** `DELETE /topicos/{id}`

### Respuestas
- **Listar respuestas de un tópico:** `GET /topicos/{topicoId}/respuestas`
- **Crear una respuesta:** `POST /topicos/{topicoId}/respuestas`
- **Marcar una respuesta como solución:** `PUT /topicos/{topicoId}/respuestas/{respuestaId}/solucion`
- **Eliminar una respuesta:** `DELETE /topicos/{topicoId}/respuestas/{respuestaId}`

### Autenticación
- **Generar token JWT:** `POST /auth`


