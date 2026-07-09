# Primeros Pasos

Cómo instalar y arrancar Kakebo en local.

## Requisitos previos

- **Java 21+** — `java -version`
- **Node.js 18+** — `node -v`
- **npm** — `npm -v`
- **SDKMAN** (opcional) — para que `dev.sh` active automáticamente la
  versión correcta de Java al arrancar
- **Docker o Podman** (opcional) — solo necesario para el perfil `prod`
  (PostgreSQL); el perfil `dev` usa H2 en memoria y no lo requiere

## La forma más rápida

Desde la raíz del repositorio:

```bash
# macOS/Linux
./dev.sh start

# Windows
dev.bat start
```

`dev.sh`/`dev.bat` comprueban si hace falta Docker/Podman y activan Java
21 con SDKMAN antes de iniciar el backend.

Cuando ambos servicios estén arriba:

- 🌐 Frontend: http://localhost:5173
- 🔗 Backend: http://localhost:9090
- 📚 Swagger: http://localhost:9090/swagger-ui.html

Otros comandos de `dev.sh`/`dev.bat`: `start-backend`, `start-frontend`,
`status`, `stop`, `restart`, `help`.

## Arranque manual (dos terminales)

```bash
# Terminal 1: Backend
cd kakebo-backend
./mvnw spring-boot:run -Dspring.profiles.active=dev

# Terminal 2: Frontend
cd kakebo-front
npm install --legacy-peer-deps
npm run dev
```

## Variables de entorno del frontend

Crear `kakebo-front/.env.local`:

```env
VITE_API_BASE_URL=http://localhost:9090
```

## Verificar que todo funciona

1. Abre http://localhost:5173.
2. Ve a **Gastos** o **Ingresos**.
3. Crea un movimiento de prueba (concepto, importe, fecha) y comprueba
   que aparece en la tabla.
4. Revisa http://localhost:9090/swagger-ui.html para ver la API expuesta.

## Problemas comunes

| Problema | Solución |
|---|---|
| Puerto 9090 en uso | `lsof -i :9090` → `kill -9 <PID>`, o cambia `server.port` en `application-dev.properties` |
| `dev.sh` no ejecuta en macOS | `chmod +x dev.sh` o `bash dev.sh start` |
| Error CORS en el frontend | Confirma que el backend corre en `9090`; en producción actualiza `@CrossOrigin` en los controladores |
| `Cannot find module` en el frontend | `rm -rf node_modules package-lock.json && npm install --legacy-peer-deps` |
| La base de datos se vacía al reiniciar | Es el comportamiento normal de H2 en `dev`; usa el perfil `prod` con PostgreSQL para persistencia |

Más detalle técnico de cada perfil en [[Backend-Entornos-Configuracion]].
