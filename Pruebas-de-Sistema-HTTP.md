# Pruebas de Sistema (HTTP)

## Qué se prueba

El sistema completo como **caja negra**: se envía una petición HTTP real al endpoint `POST /register` y se valida la respuesta sin conocer la implementación interna.

## Configuración

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class RegistrySystemIT {
    @Autowired
    private TestRestTemplate rest;
    ...
}
```

Spring Boot levanta un servidor Tomcat en un puerto aleatorio. `TestRestTemplate` actúa como cliente HTTP real.

## Endpoint probado

```
POST /register
Content-Type: application/json

{
  "name": "string",
  "id": number,
  "age": number,
  "gender": "MALE" | "FEMALE" | "UNIDENTIFIED",
  "alive": boolean
}
```

**Respuesta:** `HTTP 200` con cuerpo de texto: `VALID`, `DEAD`, `UNDERAGE`, `DUPLICATED` o `INVALID`.

## Casos cubiertos

| Test | JSON enviado | HTTP Status | Body esperado |
|------|-------------|-------------|---------------|
| `shouldReturn200AndValidForCorrectPerson` | id=1001, edad=30, vivo | 200 | `VALID` |
| `shouldReturn200AndDeadForDeceasedPerson` | id=1002, alive=false | 200 | `DEAD` |
| `shouldReturn200AndUnderageForMinor` | id=1003, edad=15 | 200 | `UNDERAGE` |
| `shouldReturn200AndDuplicatedOnSecondRegistration` | id=1004 dos veces | 200 | `DUPLICATED` |

## Ejemplo de prueba

```java
@Test
public void shouldReturn200AndValidForCorrectPerson() {
    String json = "{\"name\":\"Ana\",\"id\":1001,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}";
    HttpHeaders headers = new HttpHeaders();
    headers.setContentType(MediaType.APPLICATION_JSON);

    ResponseEntity<String> resp = rest.postForEntity(
        "/register",
        new HttpEntity<>(json, headers),
        String.class
    );

    assertEquals(HttpStatus.OK, resp.getStatusCode());
    assertEquals("VALID", resp.getBody());
}
```

## Defecto documentado (DEF-002)

Al enviar un `gender` con valor inválido (`"UNKNOWN"`), el sistema devuelve **HTTP 500** en lugar de **HTTP 400**. Esto se debe a que el controlador no tiene `@ExceptionHandler` para `IllegalArgumentException`.

```json
// Entrada que reproduce el defecto:
{ "name": "Test", "id": 999, "age": 25, "gender": "UNKNOWN", "alive": true }
// Resultado actual: HTTP 500
// Resultado esperado: HTTP 400
```

**Estado:** Abierto. Solución pendiente: agregar `@ControllerAdvice` con manejo de `IllegalArgumentException`.
