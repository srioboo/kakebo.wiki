# Backend · Entornos y Configuración

## Perfiles disponibles

| Perfil | Base de datos | DDL | Uso |
|---|---|---|---|
| `dev` | H2 en memoria | `create-drop`/`update` (auto-crea tablas) | Desarrollo local, sin Docker |
| `prod` | PostgreSQL (puerto `52010` vía Docker) | `validate` + migraciones Flyway | Producción / datos persistentes |

## Arrancar cada perfil

```bash
# Desarrollo (recomendado para trabajar en local)
./mvnw spring-boot:run -Dspring.profiles.active=dev

# Producción
./mvnw spring-boot:run -Dspring.profiles.active=prod
# o, vía Make:
make start
```

Acceso en `dev`:
- API: http://localhost:9090
- Swagger: http://localhost:9090/swagger-ui.html
- H2 Console: http://localhost:9090/h2-console (usuario `sa`, sin contraseña)

## PostgreSQL para el perfil `prod`

```bash
docker-compose up -d postgres
```

Config relevante (`application-prod.properties`): `ddl-auto=validate`
(el esquema lo gestiona Flyway, Hibernate no crea tablas), pool HikariCP,
logging reducido a `WARN`, apagado ordenado (`graceful shutdown`).

## Migraciones Flyway

Viven en `src/main/resources/db/migration/`, nomenclatura
`V{n}__{descripcion}.sql`, numeración secuencial sin huecos. Solo se
ejecutan en el perfil `prod`; en `dev` Hibernate crea el esquema
automáticamente y Flyway está desactivado.

## Problemas comunes

| Error | Causa / solución |
|---|---|
| `Port 9090 already in use` | `lsof -i :9090` → `kill -9 <PID>`, o cambia `server.port` |
| `Connection refused` (PostgreSQL) | Levanta `docker-compose up -d postgres` y espera al healthcheck |
| `H2 Database not found` | Falta la dependencia H2 en `pom.xml`; `./mvnw clean install` |
| Versión de Java incorrecta | El proyecto requiere Java 21+; revisa `java -version` |

Ver [[Backend-Arquitectura]] para las reglas de negocio de las entidades
y [[Backend-Testing]] para el perfil de test.
