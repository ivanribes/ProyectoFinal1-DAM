# Plan

Estados: `pendiente`, `en curso`, `hecha`. Las fases 2 a 4 son una propuesta: Ivan las aprueba antes de empezarlas.

## Fase 1: terminar la migración a base de datos
| ID | Tarea y criterio de hecho | Agente | Modo | Depende | Estado |
|----|---------------------------|--------|------|---------|--------|
| T01 | El proyecto compila: unificar `Evento` y sus llamadas (1) | dev-java | agente | - | pendiente |
| T02 | JUnit 5 y base de datos de pruebas local; recuperar las pruebas de `refactor1` | tester | agente | T01 | pendiente |
| T03 | Script SQL del esquema, coherente con los DAO (4) | dev-java | agente | T02 | pendiente |
| T04 | Comparar usuarios por ID en todo el código (2) | dev-java | agente | T02 | pendiente |
| T05 | Guardar estado, fecha y penalización de los pagos (3) | dev-java | agente | T03, T04 | pendiente |
| T06 | Baja lógica persistida; no se da de baja con deudas (5) | dev-java | reto | T05 | pendiente |
| T07 | Datos de prueba cargables en la base de datos (6) | dev-java | agente | T05 | pendiente |

## Fase 2: backend con Spring Boot
| ID | Tarea y criterio de hecho | Agente | Modo | Depende | Estado |
|----|---------------------------|--------|------|---------|--------|
| T08 | Proyecto Spring Boot que reutiliza el dominio, con importes en `BigDecimal` | dev-java | agente | T07 | pendiente |
| T09 | Sustituir los DAO JDBC por JPA sobre el mismo esquema | dev-java | agente | T08 | pendiente |
| T10 | API REST de usuarios, eventos y pagos, con errores HTTP correctos | dev-java | agente | T06, T09 | pendiente |
| T11 | Los tres rankings como consultas, sin código repetido | dev-java | reto | T09 | pendiente |

## Fase 3: app móvil (Compose; decidir si KMP)
| ID | Tarea y criterio de hecho | Agente | Modo | Depende | Estado |
|----|---------------------------|--------|------|---------|--------|
| T12 | Pantalla de lista de eventos con datos de prueba | dev-movil | reto | T10 | pendiente |
| T13 | Detalle del evento y estado de cada pago | dev-movil | reto | T12 | pendiente |
| T14 | Conectar la app con la API | dev-movil | reto | T13 | pendiente |

## Fase 4: despliegue (opcional)
| ID | Tarea y criterio de hecho | Agente | Modo | Depende | Estado |
|----|---------------------------|--------|------|---------|--------|
| T15 | Terraform para API y base de datos, validado en modo simulado | dev-cloud | reto | T10 | pendiente |
