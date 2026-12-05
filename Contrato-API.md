# Contrato API

El contrato canónico entre `kakebo-backend` y `kakebo-front` **vive en el
repositorio, no en esta wiki**, porque debe evolucionar en el mismo Pull
Request que el código que lo implementa:

**→ [`docs/api-contract.md`](https://github.com/srioboo/kakebo/blob/main/docs/api-contract.md)**

Esta página es solo un resumen de referencia rápida; ante cualquier
diferencia, el archivo del repo manda.

## Resumen de endpoints

Base: `http://localhost:9090`

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/expenses` | Lista de gastos del periodo (año/mes) → `200` |
| `GET` | `/expenses/{id}` | Un gasto, como `ExpenseDTO` → `200` |
| `POST` | `/expenses` | Crear gasto → `201 Created` |
| `PUT` | `/expenses/{id}` | Actualizar gasto (parche parcial) → `200` / `404` |
| `DELETE` | `/expenses/{id}` | Borrar gasto → `204` |
| `GET` | `/incomes` | Lista de ingresos del periodo (año/mes) → `200` |
| `GET` | `/incomes/{id}` | Un ingreso, como entidad → `200` |
| `POST` | `/incomes` | Crear ingreso → `201 Created` |
| `PUT` | `/incomes/{id}` | Actualizar ingreso (parche parcial) → `200` / `404` |
| `DELETE` | `/incomes/{id}` | Borrar ingreso → `204` |

## Reglas clave

- **Ownership**: el backend es la fuente de verdad de las formas y rutas.
  Cualquier cambio se documenta primero en `docs/api-contract.md`.
- **Actualizaciones parciales**: `PUT` solo aplica los campos no nulos
  del payload.
- **`POST` devuelve `201 Created`** tanto en `/expenses` como en
  `/incomes` (antes devolvía `200 OK` por error).
- **Asimetría conocida**: `GET /expenses/{id}` devuelve un `ExpenseDTO`
  (mismos campos, sin exponer la entidad JPA), mientras que
  `GET /incomes/{id}` todavía devuelve la entidad `Incomes` directamente.
  Pendiente de alinear.
- Documentación interactiva siempre disponible en Swagger:
  http://localhost:9090/swagger-ui.html.

Detalle de implementación en [[Backend-Arquitectura]]; consumo desde la
UI en [[Frontend-Arquitectura]].
