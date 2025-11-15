Inventario – Instrucciones de Ejecución

Este repositorio contiene el backend de un sistema de gestión de inventario desarrollado con Java 21 y Spring Boot 3.

Estructura relevante:

- `inventario/inventario-backend`: proyecto Spring Boot (Maven) del backend.

Requisitos

- Java JDK 21
- Maven (opcional; el proyecto incluye `mvnw`/`mvnw.cmd`)
- Docker y Docker Compose (para levantar PostgreSQL)

Puesta en marcha rápida

1) Abrir una terminal en la raíz del repo.

2) Ir al backend:

- Windows: `cd inventario\inventario-backend`
- Linux/macOS: `cd inventario/inventario-backend`

3) Levantar PostgreSQL con Docker:

- `docker compose up -d`
- Alternativa antigua: `docker-compose up -d`

Esto inicia un contenedor con PostgreSQL (puerto host `5432`).

4) Ejecutar la aplicación:

- Windows (PowerShell): `./mvnw.cmd spring-boot:run`
- Linux/macOS: `./mvnw spring-boot:run`

La API quedará disponible en `http://localhost:8080`.

5) Documentación de la API (Swagger):

- UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

Configuración de base de datos

Por defecto, `docker compose` crea una BD PostgreSQL con:

- Base: `inventario_db`
- Usuario: `postgres`
- Password: `postgres`

La aplicación permite sobreescribir la conexión por variables de entorno:

- `DB_URL` (JDBC), ejemplo: `jdbc:postgresql://localhost:5432/inventario_db`
- `DB_USERNAME`
- `DB_PASSWORD`

Ejemplos

- Windows (PowerShell):
- `$env:DB_URL = "jdbc:postgresql://localhost:5432/inventario_db"`
- `$env:DB_USERNAME = "postgres"`
- `$env:DB_PASSWORD = "postgres"`
- `./mvnw.cmd spring-boot:run`

- Linux/macOS:
- `export DB_URL=jdbc:postgresql://localhost:5432/inventario_db`
- `export DB_USERNAME=postgres`
- `export DB_PASSWORD=postgres`
- `./mvnw spring-boot:run`

Nota: si cambias el puerto o credenciales de PostgreSQL en `docker-compose.yml`, ajusta estas variables acorde.

Ejecutar pruebas

- Windows: `./mvnw.cmd test`
- Linux/macOS: `./mvnw test`

Construir JAR ejecutable

1) Compilar y empaquetar:

- Windows: `./mvnw.cmd clean package -DskipTests`
- Linux/macOS: `./mvnw clean package -DskipTests`

2) Ejecutar el JAR:

- Windows: `java -jar target\inventario-backend-0.0.1-SNAPSHOT.jar`
- Linux/macOS: `java -jar target/inventario-backend-0.0.1-SNAPSHOT.jar`

Solución de problemas

- Puerto 5432 ocupado: detén servicios que usen PostgreSQL o cambia el mapeo de puertos en `docker-compose.yml`.
- Credenciales/BD no coinciden: valida que `application.yml` y las variables de entorno apunten a la misma base y usuario.
- Docker antiguo: usa `docker-compose` en lugar de `docker compose`.

Directorios clave

- `inventario/inventario-backend/docker-compose.yml`: definición de la BD PostgreSQL.
- `inventario/inventario-backend/src/main/resources/application.yml`: configuración de la app (puerto, Swagger, datasource, etc.).
