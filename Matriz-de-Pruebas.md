# Matriz de Pruebas de Integración

## Tabla completa de casos probados

| # | Caso | Entrada | Resultado esperado | Tipo | Test que lo valida |
|---|------|---------|-------------------|------|--------------------|
| 1 | Persona válida persiste en BD | id=100, edad=30, vivo | `VALID` + registro en H2 | H2 | `shouldRegisterValidPersonAndPersistInDB` |
| 2 | Segundo registro con mismo ID rechazado | id=100 dos veces | `DUPLICATED` | H2 | `shouldRejectDuplicateRegistration` |
| 3 | Persona fallecida no persiste | alive=false | `DEAD` + no en H2 | H2 | `shouldNotPersistDeadPerson` |
| 4 | Menor de edad no persiste | edad=16 | `UNDERAGE` + no en H2 | H2 | `shouldNotPersistUnderagePerson` |
| 5 | Múltiples personas válidas | 3 IDs distintos | 3 × `VALID` | H2 | `shouldRegisterMultipleValidPersons` |
| 6 | Persona nula | null | `INVALID` | Mock | `shouldReturnInvalidWhenPersonIsNull` |
| 7 | ID cero | id=0 | `INVALID` | Mock | `shouldReturnInvalidWhenIdIsZero` |
| 8 | ID negativo | id=-5 | `INVALID` | Mock | `shouldReturnInvalidWhenIdIsNegative` |
| 9 | save() llamado una vez para persona nueva | existsById=false | `VALID` + verify save×1 | Mock | `shouldCallSaveOnceWhenValidVoter` |
| 10 | save() nunca llamado para duplicado | existsById=true | `DUPLICATED` + verify never | Mock | `shouldNotCallSaveWhenPersonIsDuplicated` |
| 11 | Sin interacción repo para entradas inválidas | null/id=0/menor/muerto | INVALID/UNDERAGE/DEAD | Mock | `shouldNeverInteractWithRepoForInvalidInputs` |
| 12 | Registro válido vía HTTP | POST JSON válido | HTTP 200, body=`VALID` | HTTP | `shouldReturn200AndValidForCorrectPerson` |
| 13 | Persona muerta vía HTTP | alive=false | HTTP 200, body=`DEAD` | HTTP | `shouldReturn200AndDeadForDeceasedPerson` |
| 14 | Menor vía HTTP | edad=15 | HTTP 200, body=`UNDERAGE` | HTTP | `shouldReturn200AndUnderageForMinor` |
| 15 | Duplicado vía HTTP | mismo id dos POSTs | HTTP 200, body=`DUPLICATED` | HTTP | `shouldReturn200AndDuplicatedOnSecondRegistration` |

## Leyenda de tipos

| Tipo | Herramienta | Fase Maven |
|------|-------------|-----------|
| **H2** | JUnit 4 + RegistryRepository + H2 in-memory | Surefire |
| **Mock** | JUnit 4 + Mockito | Surefire |
| **HTTP** | Spring Boot Test + TestRestTemplate | Failsafe |

## Cobertura de casos de negocio

| Resultado de negocio | Cubierto por H2 | Cubierto por Mock | Cubierto por HTTP |
|---------------------|:---:|:---:|:---:|
| `VALID` | ✅ | ✅ | ✅ |
| `INVALID` | ✅ | ✅ | — |
| `DEAD` | ✅ | ✅ | ✅ |
| `UNDERAGE` | ✅ | ✅ | ✅ |
| `DUPLICATED` | ✅ | ✅ | ✅ |
