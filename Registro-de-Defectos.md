# Registro de Defectos

## Resumen

| ID | Descripción corta | Tipo | Severidad | Estado |
|----|------------------|------|-----------|--------|
| DEF-001 | Constructor vacío causa NullPointerException | Integración | Alta | Resuelto |
| DEF-002 | Gender inválido devuelve HTTP 500 en lugar de 400 | Sistema REST | Media | Abierto |
| DEF-003 | Contaminación de datos entre tests por URL H2 compartida | Integración | Media | Resuelto |

---

## DEF-001 — Constructor vacío causa NullPointerException

- **Capa:** Aplicación (`Registry.registerVoter`)
- **Caso de prueba:** Instanciar `new Registry()` y llamar `registerVoter(person)`.
- **Resultado esperado:** El sistema registra la persona correctamente.
- **Resultado obtenido:** `NullPointerException` en `repo.existsById(...)` porque `repo = null`.
- **Causa:** El constructor vacío `Registry()` asignaba `repo = null`.
- **Solución:** Se eliminó el constructor vacío. Solo existe el constructor `Registry(RegistryRepositoryPort repo)` que obliga a inyectar la dependencia.
- **Estado:** ✅ Resuelto

---

## DEF-002 — Gender inválido devuelve HTTP 500 en lugar de 400

- **Capa:** Delivery (`RegistryController`)
- **Caso de prueba:** `POST /register` con `"gender": "INVALIDO"`.
- **Entrada:**
```json
{ "name": "Test", "id": 999, "age": 25, "gender": "INVALIDO", "alive": true }
```
- **Resultado esperado:** `HTTP 400 Bad Request` con mensaje descriptivo.
- **Resultado obtenido:** `HTTP 500 Internal Server Error` — `IllegalArgumentException: No enum constant Gender.INVALIDO`.
- **Evidencia en log:**
```
java.lang.IllegalArgumentException: No enum constant 
  edu.unisabana.tyvs.registry.domain.model.Gender.INVALIDO
```
- **Causa:** El controlador no tiene `@ExceptionHandler` para `IllegalArgumentException`.
- **Solución pendiente:** Agregar `@ControllerAdvice` con manejo de `IllegalArgumentException` → devolver `ResponseEntity` con status 400.
- **Estado:** 🔴 Abierto

---

## DEF-003 — Contaminación de datos entre tests por URL H2 compartida

- **Capa:** Infraestructura (tests)
- **Caso de prueba:** Ejecutar `RegistryIntegrationTest` y `RegistrySystemIT` con la misma URL `jdbc:h2:mem:regdb`.
- **Resultado esperado:** Cada clase de test inicia con BD vacía.
- **Resultado obtenido:** Tests fallaban por `PRIMARY KEY violation` — datos de una clase contaminaban a otra.
- **Causa:** H2 con `DB_CLOSE_DELAY=-1` mantiene la BD en memoria durante toda la JVM; si dos clases usan el mismo nombre, comparten la tabla.
- **Solución:** Cada clase de test usa un nombre de BD único (`integtest`, `mockintegtest`, `systemtest`) y llama `deleteAll()` en `@Before`.
- **Estado:** ✅ Resuelto
