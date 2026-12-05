# Backend · Testing y Errores Comunes

## Patrón recomendado para tests REST

Spring Boot 4 eliminó el registro automático de `TestRestTemplate` y
`WebTestClient` como bean, así que se usa un `RestTemplate` plano
instanciado localmente:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("dev")
@TestPropertySource(properties = "spring.sql.init.mode=never")
class MyTest {

    @LocalServerPort
    private int port;

    private final RestTemplate restTemplate = new RestTemplate();

    // baseUrl = "http://localhost:" + port
}
```

❌ No uses `@Autowired private WebTestClient webTestClient` — no es un
bean registrado en Spring Boot 4.x y lanza
`UnsatisfiedDependencyException`.

**Perfil en tests `@SpringBootTest`**: fuerza `@ActiveProfiles("dev")`
(H2 en memoria) + `@TestPropertySource(properties =
"spring.sql.init.mode=never")` para que el contexto no intente aplicar
los scripts SQL de `prod`/Flyway. Este patrón ya se aplica en
`KakeboApplicationTests` e `IncomeRestTest`; replícalo en cualquier test
nuevo con `@SpringBootTest` para evitar fallos de arranque fuera de
Docker/PostgreSQL.

## Parsear respuestas JSON

Usa `DocumentContext` (JsonPath) en vez de deserializar manualmente:

```java
DocumentContext doc = JsonPath.parse(response.getBody());
Number id = doc.read("$.id");
String name = doc.read("$.incomeName");
```

## Errores frecuentes y su solución

| Error | Síntoma | Solución |
|---|---|---|
| Comparar tipos distintos | `AssertionError` comparando `BigDecimal` con `int`/`long` | Usa `BigDecimal.valueOf(...)` en ambos lados |
| `LocalDateTime` vs `String` | Falla la comparación de fechas | Compara `LocalDateTime` con `LocalDateTime`, parsea el string antes |
| `equals()`/`hashCode()` ausentes | Comparaciones por referencia fallan aunque los valores coincidan | Implementa ambos en la entidad — ver [[Backend-Arquitectura]] |
| Copy/paste entre tests de Expenses/Incomes | Aserciones con el nombre equivocado | Verifica los valores del objeto de prueba definido en el test |
| Typos en nombres de método de test | El test no se ejecuta o el IDE lo marca | Revisa el nombre exacto del método |

## Ejecutar los tests

```bash
make test                       # todos los tests
./mvnw test -Dtest=ClassName    # un test concreto
make coverage                   # cobertura JaCoCo → target/site/jacoco/index.html
```

## Checklist antes de un PR

1. `make test` — todos los tests en verde.
2. `make lint` — análisis estático + cobertura (ver [[Backend-Calidad-SonarQube]]).
3. Si tocaste `Expenses`/`Incomes`, confirma que `equals()`/`hashCode()`
   siguen cubriendo todos los campos.
