# Backend · Referencia Visual

## Arquitectura de perfiles

```
application.properties (Base)
    │
    ├─── [DEV]  ──→ application-dev.properties
    │                H2 in-memory · DDL create-drop · Logging DEBUG
    │
    └─── [PROD] ──→ application-prod.properties
                     PostgreSQL · DDL validate (Flyway) · Logging WARN
```

## Ciclo de vida: desarrollo a producción

```
DESARROLLO LOCAL
  make start (perfil dev) → H2 in-memory → Swagger → pruebas manuales
        │ git push
        ▼
CI / PIPELINE
  1. Checkout
  2. make test    → JUnit + tests de integración
  3. make build   → JAR
  4. make lint    → SonarQube / calidad
        │
        ▼
DESPLIEGUE
  perfil prod → PostgreSQL con Flyway → persistencia real
```

## Opciones de lanzamiento

```
                KAKEBO BACKEND
                      │
        ┌─────────────┼─────────────┐
        │             │             │
    Scripts        Makefile      Docker
   (dev.sh/bat)   (make start)  (docker-compose)
        │             │             │
      H2 dev      H2 o PG      PG + app completa
```

## Cuándo usar cada perfil

```
¿Nuevo en el proyecto?
   │
   sí → ./dev.sh start (perfil dev, H2, sin Docker)
   │
   no → ¿necesitas datos persistentes / probar como producción?
           │
           sí → docker-compose up -d postgres
                + ./mvnw spring-boot:run -Dspring.profiles.active=prod
           no → sigue en dev
```

Ver [[Backend-Entornos-Configuracion]] para el detalle de configuración
de cada perfil.
