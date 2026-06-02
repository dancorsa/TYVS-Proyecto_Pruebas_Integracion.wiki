# Pruebas de Integración con H2

## Qué se prueba

La interacción real entre el caso de uso `Registry` y el repositorio `RegistryRepository`, usando una base de datos **H2 en memoria** que simula el comportamiento de una BD relacional sin necesidad de instalación externa.

## Configuración de H2

```java
@Before
public void setUp() throws Exception {
    repo = new RegistryRepository("jdbc:h2:mem:integtest;DB_CLOSE_DELAY=-1");
    repo.initSchema();  // crea la tabla registry
    repo.deleteAll();   // limpia datos entre pruebas
    registry = new Registry(repo);
}
```

- `DB_CLOSE_DELAY=-1`: la BD persiste mientras dure la JVM.
- Cada clase de test usa un nombre de BD diferente para evitar contaminación entre pruebas.
- `deleteAll()` en `@Before` garantiza aislamiento dentro de la misma clase.

## Casos cubiertos

| Test | Entrada | Resultado esperado | Verifica en BD |
|------|---------|-------------------|----------------|
| `shouldRegisterValidPersonAndPersistInDB` | id=100, edad=30, vivo | `VALID` | `existsById(100)` = true |
| `shouldRejectDuplicateRegistration` | mismo id dos veces | segunda = `DUPLICATED` | solo 1 registro |
| `shouldNotPersistDeadPerson` | alive=false | `DEAD` | `existsById(200)` = false |
| `shouldNotPersistUnderagePerson` | edad=16 | `UNDERAGE` | `existsById(300)` = false |
| `shouldRegisterMultipleValidPersons` | 3 personas distintas | 3 × `VALID` | ids 400, 401, 402 existen |

## Ejemplo de prueba (formato AAA)

```java
@Test
public void shouldRegisterValidPersonAndPersistInDB() throws Exception {
    // Arrange
    Person p = new Person("Ana", 100, 30, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert — resultado del caso de uso
    assertEquals(RegisterResult.VALID, result);

    // Assert — verificación real en base de datos H2
    assertTrue(repo.existsById(100));
    Optional<RegistryRecord> record = repo.findById(100);
    assertTrue(record.isPresent());
    assertEquals("Ana", record.get().getName());
}
```

## Por qué H2 y no un mock aquí

Con H2 se valida que:
- El SQL de `INSERT` en `RegistryRepository.save()` es correcto.
- El SQL de `SELECT` en `existsById()` funciona correctamente.
- La transacción de `save()` hace commit correctamente.
- El esquema DDL en `initSchema()` crea la tabla con los tipos correctos.

Un mock no puede verificar nada de esto.
