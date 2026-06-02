# Arquitectura Limpia

## Diagrama de capas

```
┌─────────────────────────────────────────────────────┐
│                   delivery/rest                      │
│           RegistryController  ←  PersonDTO           │
│         (HTTP, JSON, Spring MVC)                     │
└─────────────────────┬───────────────────────────────┘
                      │ llama
┌─────────────────────▼───────────────────────────────┐
│                  application                         │
│              Registry (caso de uso)                  │
│         usa  RegistryRepositoryPort  (interfaz)      │
└──────────────┬──────────────────────────────────────┘
               │ implementa
┌──────────────▼──────────────────────────────────────┐
│              infrastructure/persistence              │
│       RegistryRepository  (JDBC / H2)                │
│               RegistryRecord                         │
└─────────────────────────────────────────────────────┘
               │ usa
┌──────────────▼──────────────────────────────────────┐
│                   domain/model                       │
│        Person   Gender   RegisterResult   PersonDTO  │
│            (entidades y reglas puras)                │
└─────────────────────────────────────────────────────┘
```

## Responsabilidad de cada capa

| Capa | Paquete | Responsabilidad |
|------|---------|-----------------|
| **domain** | `domain/model` | Entidades y enumeraciones del negocio. No depende de nada externo. |
| **application** | `application/usecase` | Caso de uso `Registry`: aplica las reglas de negocio. Solo conoce el puerto de salida (interfaz). |
| **infrastructure** | `infrastructure/persistence` | Implementación concreta del repositorio con JDBC y H2. |
| **delivery** | `delivery/rest` | Expone la API REST. Traduce HTTP ↔ dominio. |

## Beneficio para las pruebas

La arquitectura limpia permite **sustituir capas** en los tests:

- En pruebas **unitarias**: se reemplaza `RegistryRepository` por un **Mock de Mockito**.
- En pruebas de **integración**: se usa `RegistryRepository` real con **H2 en memoria**.
- En pruebas de **sistema**: se levanta el contexto completo de Spring Boot con **Tomcat** y H2.

Esto es posible porque `Registry` depende de la **interfaz** `RegistryRepositoryPort`, no de la implementación concreta.
