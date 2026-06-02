# Pruebas con Mockito

## Qué se prueba

El comportamiento del caso de uso `Registry` de forma **aislada**, simulando el repositorio con un doble de prueba (mock). No se usa ninguna base de datos.

## Configuración del mock

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);
    registry = new Registry(repo);
}
```

`mock(RegistryRepositoryPort.class)` crea un objeto falso que implementa la interfaz. Sus métodos no hacen nada por defecto — el comportamiento se configura con `when(...)`.

## Técnicas usadas

### `when(...).thenReturn(...)` — configurar respuesta

```java
when(repo.existsById(99)).thenReturn(false);
// Cuando se llame existsById(99), devuelve false
```

### `verify(...)` — verificar que se llamó

```java
verify(repo).save(99, "Luis", 30, true);
// Verifica que save() fue llamado exactamente con estos argumentos
```

### `verify(..., never())` — verificar que NO se llamó

```java
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
// Verifica que save() no fue llamado en ningún momento
```

### `verifyNoInteractions(...)` — sin ninguna interacción

```java
verifyNoInteractions(repo);
// Verifica que el mock no recibió ninguna llamada
```

### `doThrow(...)` — simular excepción

```java
doThrow(new RuntimeException("Error SQL"))
    .when(repo).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

## Casos cubiertos

| Test | Configuración mock | Resultado esperado | Interacción verificada |
|------|-------------------|-------------------|----------------------|
| `shouldReturnValidAndSaveWhenAllConditionsMet` | `existsById=false` | `VALID` | `save()` llamado 1 vez |
| `shouldReturnDuplicatedWhenRepoSaysExists` | `existsById=true` | `DUPLICATED` | `save()` nunca llamado |
| `shouldReturnInvalidWhenPersonIsNull` | — | `INVALID` | sin interacciones |
| `shouldReturnDeadWhenPersonIsNotAlive` | — | `DEAD` | sin interacciones |
| `shouldReturnUnderageWhenAgeLessThan18` | — | `UNDERAGE` | sin interacciones |

## Ventaja frente a H2

Las pruebas con mocks son **instantáneas** (< 10 ms) porque no abren conexiones JDBC. Permiten verificar **comportamiento exacto**: qué métodos se llaman, con qué argumentos y cuántas veces. Esto no es posible con H2.
