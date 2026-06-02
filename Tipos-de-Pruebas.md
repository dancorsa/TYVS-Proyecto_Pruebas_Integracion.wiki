# Tipos de Pruebas

## Comparación de los tres tipos implementados

| Aspecto | Unitaria | Integración | Sistema (HTTP) |
|---------|----------|-------------|----------------|
| **Qué valida** | Lógica aislada de una clase | Interacción entre dos o más capas | Comportamiento del sistema completo |
| **Dependencias** | Mocks (Mockito) | BD real (H2) o Mocks | Servidor HTTP real (Tomcat) |
| **Velocidad** | Muy rápida (ms) | Rápida (< 1s) | Lenta (levanta Spring, ~5s) |
| **Aislamiento** | Total | Parcial | Ninguno (caja negra) |
| **Herramienta** | JUnit 4 + Mockito | JUnit 4 + H2 | Spring Boot Test + TestRestTemplate |
| **Nomenclatura** | `*Test.java` | `*Test.java` | `*IT.java` |
| **Plugin Maven** | Surefire | Surefire | Failsafe |
| **Archivo de ejemplo** | `RegistryUnitTest` | `RegistryIntegrationTest` | `RegistrySystemIT` |

## Pirámide de pruebas aplicada

```
        /\
       /  \       Pruebas de Sistema (4)
      / IT \      → lentas, costosas, pocos casos
     /------\
    /        \    Pruebas de Integración (8)
   / H2+Mock  \   → balance velocidad/realismo
  /------------\
 /              \  Pruebas Unitarias (7)
/ Unit (Mockito) \ → rápidas, aisladas, muchos casos
/________________\
```

## Justificación del balance

- **7 unitarias**: cubren todas las reglas de negocio del dominio (`INVALID`, `DEAD`, `UNDERAGE`, `DUPLICATED`, `VALID`) de forma rápida y sin infraestructura.
- **8 integración**: verifican que `Registry` + `RegistryRepository` + H2 funcionan correctamente juntos; los mocks verifican las interacciones exactas con el puerto.
- **4 sistema**: validan el flujo completo HTTP de extremo a extremo, incluyendo serialización JSON y códigos de estado.
