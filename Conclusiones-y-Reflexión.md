# Conclusiones y Reflexión Técnica

## 1. ¿Qué capas fueron más difíciles de probar y por qué?

**`infrastructure/persistence` (RegistryRepository)** fue la capa más difícil de probar unitariamente porque encapsula lógica SQL y manejo de transacciones que dependen de una BD real. No tiene sentido probarla con mocks, ya que el valor de sus pruebas está precisamente en verificar que el SQL es correcto. Requirió pruebas de integración con H2.

**`delivery/rest` (RegistryController)** fue difícil porque para probarla correctamente hay que levantar el contexto completo de Spring Boot (Tomcat, DispatcherServlet, Jackson), lo que hace los tests más lentos y complejos de configurar (`@SpringBootTest`, `@TestConfiguration`).

---

## 2. ¿Qué beneficios observas en usar mocks frente a H2?

| Criterio | Mock (Mockito) | H2 (integración real) |
|----------|---------------|----------------------|
| **Velocidad** | < 10 ms | 50–200 ms |
| **Aislamiento** | Total (solo prueba el caso de uso) | Parcial (prueba también el repositorio) |
| **Verificación de interacción** | ✅ `verify()`, `never()` | ❌ No aplica |
| **Validación de SQL** | ❌ No valida | ✅ Valida INSERT, SELECT, transacciones |
| **Reproducción de errores DB** | ✅ `thenThrow()` fácil | ❌ Difícil de forzar |

**Conclusión:** los mocks son ideales para probar la lógica del dominio de forma rápida y exhaustiva. H2 es necesario para garantizar que la capa de persistencia funciona correctamente. Ambos se complementan.

---

## 3. ¿Cómo mejorarías el diseño para facilitar las pruebas?

**`RegistryController`:** agregar `@ControllerAdvice` para manejar `IllegalArgumentException` y devolver HTTP 400 con un mensaje claro. Esto eliminaría el DEF-002 y permitiría escribir pruebas de sistema para casos negativos.

**`RegistryRepository`:** extraer la creación de `Connection` a un método protegido `getConnection()` para permitir subclases en tests que sobrescriban el comportamiento de conexión (facilita probar fallos de BD sin URLs inválidas).

**`Registry`:** el mensaje de la excepción `"Persistencia: ..."` es demasiado técnico para un sistema en producción. Debería devolver un código de error específico en lugar de propagar detalles internos.

---

## 4. ¿Qué aprendiste sobre integración continua (CI) al ejecutar pruebas con Maven y JaCoCo?

- El pipeline de **GitHub Actions** ejecuta automáticamente `mvn clean verify` en cada push o pull request, garantizando que ningún cambio rompa las pruebas antes de integrarse.
- La separación **Surefire / Failsafe** permite que las pruebas lentas (IT) no bloqueen las rápidas, y que Maven pueda reportarlas por separado.
- **JaCoCo** requiere configuración adicional para combinar la cobertura de pruebas unitarias y de integración: el `merge` goal combina los archivos `.exec` generados por ambos plugins antes de generar el reporte final.
- La regla de cobertura mínima (`<minimum>0.80</minimum>`) convierte la cobertura en un **requisito de calidad**: el build falla si no se alcanza, forzando a los desarrolladores a mantener un nivel mínimo de pruebas.
- La restricción de integración (el pipeline bloquea merges si las pruebas fallan) implementa la práctica de **"no romper el build"**, fundamental en equipos ágiles con integración continua.
