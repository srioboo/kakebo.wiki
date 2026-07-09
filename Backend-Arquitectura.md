# Backend · Arquitectura Hexagonal y Patrones

`kakebo-backend` sigue el patrón hexagonal (puertos y adaptadores),
organizado **por dominio** en vez de por capa técnica global.

## Estructura de capas

```
src/main/java/org/sirantar/kakebo/
├── expenses/
│   ├── domain/model/Expenses.java          entidad JPA
│   ├── domain/repository/ExpensesRepository.java   puerto (CrudRepository)
│   ├── application/service/ExpensesService.java     lógica de negocio
│   └── infrastructure/rest/ExpensesController.java  adaptador REST
├── income/                                  misma estructura, dominio Incomes
└── KakeboApplication.java
```

| Capa | Responsabilidad |
|---|---|
| `domain/model` | Entidades JPA del negocio |
| `domain/repository` | Interfaces de acceso a datos |
| `application/service` | Lógica de negocio (`@Service`) |
| `infrastructure/rest` | Controladores REST (`@RestController`) |

## Entidades

`Expenses`: `id`, `amount` (BigDecimal), `expenseName`, `expenseDate`
(LocalDateTime).
`Incomes`: `id`, `amount`, `incomeName`, `expenseDate` (mismo nombre de
campo que `Expenses`, reutilizado por herencia histórica del modelo).

### ⚠️ `equals()` y `hashCode()` son obligatorios

`Expenses` e `Incomes` **deben** implementar ambos métodos comparando
todos los campos; si no, comparaciones como
`assertThat(obj1).isEqualTo(obj2)` fallan en los tests aunque los valores
sean idénticos, porque Java compara por referencia por defecto. Ver
también [[Backend-Testing]].

## Reglas de negocio a tener en cuenta

- Los métodos `update*()` hacen **parche parcial**: solo sobrescriben los
  campos que llegan no-nulos en el payload.
- `GET /{id}` devuelve una **entidad vacía** (no un 404) cuando el
  registro no existe; quien consuma la API debe manejar ambos casos.

## Patrones aplicados

- **Constructor injection** en servicios y controladores, en vez de
  `@Autowired` sobre campos: dependencias explícitas y mockeables en
  tests.
- **Service layer**: la lógica de negocio (validación, merge parcial)
  vive en `application/service`, no en el controlador.
- `@CrossOrigin(origins = "https://localhost:5173")` debe estar presente
  en cada controlador para que el frontend local pueda llamar a la API.

## Ver también

- [[Backend-Entornos-Configuracion]] — perfiles `dev`/`prod`
- [[Backend-Testing]] — cómo testear estos controladores
- [[Contrato-API]] — forma pública de `Expense`/`Income`
