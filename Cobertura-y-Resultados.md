# Cobertura y Resultados

## Resultado de ejecución

```
mvn clean verify
```

| Suite | Pruebas | Fallos | Errores | Omitidas |
|-------|---------|--------|---------|----------|
| Surefire (unitarias + integración) | 15 | 0 | 0 | 0 |
| Failsafe (sistema IT) | 4 | 0 | 0 | 0 |
| **Total** | **19** | **0** | **0** | **0** |

## Reporte JaCoCo combinado

El reporte se genera en `target/site/jacoco-merged/index.html` combinando la cobertura de pruebas unitarias (Surefire) y de integración/sistema (Failsafe).

### Cobertura global

| Métrica | Cubierto | Total | % |
|---------|---------|-------|---|
| Instrucciones | 437 | 502 | **87%** ✅ |
| Ramas | 11 | 14 | **78%** ✅ |
| Líneas | 106 | 127 | **83%** ✅ |
| Métodos | 36 | 42 | **86%** ✅ |
| Clases | 10 | 10 | **100%** ✅ |

> Umbral mínimo requerido: 80% instrucciones — **CUMPLIDO**

### Cobertura por paquete

| Paquete | Cobertura instrucciones |
|---------|------------------------|
| `application/usecase` (Registry) | ~95% |
| `infrastructure/persistence` (RegistryRepository) | ~90% |
| `delivery/rest` (RegistryController) | ~85% |
| `domain/model` | ~80% |
| `config` (RegistryConfig) | ~60%* |

*`RegistryConfig` tiene cobertura menor porque sus beans solo se instancian cuando Spring carga el contexto real, no en todos los tests.

## Clases no cubiertas al 100% y justificación

| Clase | Líneas no cubiertas | Razón |
|-------|---------------------|-------|
| `RegistryApplication.main()` | método `main` | El método `main` de Spring Boot no se ejecuta en tests (se usa `SpringBootTest`) |
| `RegistryConfig` | constructores de beans | Los beans de producción son sobrescritos por `@TestConfiguration` en los tests |
| `PersonDTO` setters | setters no usados en tests | Los setters se usan internamente por Jackson al deserializar el JSON; no se invocan directamente |

## Generación del reporte

Para ver el reporte en el navegador, ejecutar:

```bash
mvn clean verify
# Abrir en navegador:
# target/site/jacoco-merged/index.html
```
