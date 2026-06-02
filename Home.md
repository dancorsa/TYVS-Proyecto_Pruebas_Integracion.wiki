# Proyecto Pruebas de Integración — Registraduría

## Descripción del sistema

El sistema **Registraduría** es una API REST que gestiona el registro de votantes en Colombia. Recibe datos de una persona y determina si puede ser registrada, aplicando las siguientes reglas de negocio:

| Regla | Resultado |
|-------|-----------|
| Persona null o ID ≤ 0 | `INVALID` |
| Persona fallecida (`alive=false`) | `DEAD` |
| Persona menor de 18 años | `UNDERAGE` |
| ID ya registrado en BD | `DUPLICATED` |
| Todos los criterios cumplidos | `VALID` |

## Equipo

- Danilo Cortes Saavedra
- Edisson Steven Bustos Galeano
- David Ricardo Grandas Cárdenas

**Curso:** Testing y Validación de Software  
**Programa:** Maestría en Ingeniería de Software — Universidad de La Sabana  
**Año:** 2025

## Repositorio

- Compilar y ejecutar todas las pruebas: `mvn clean verify`
- Reporte de cobertura: `target/site/jacoco-merged/index.html`

## Resultados generales

| Métrica | Valor |
|---------|-------|
| Total de pruebas | 19 |
| Pruebas fallidas | 0 |
| Cobertura de instrucciones | 87% |
| Cobertura de ramas | 78% |
| Pipeline CI/CD | ✅ GitHub Actions |

## Índice del Wiki

- [[Tipos de Pruebas]]
- [[Arquitectura Limpia]]
- [[Pruebas de Integración H2]]
- [[Pruebas con Mockito]]
- [[Pruebas de Sistema HTTP]]
- [[Cobertura y Resultados]]
- [[Matriz de Pruebas]]
- [[Registro de Defectos]]
- [[Conclusiones y Reflexión]]
