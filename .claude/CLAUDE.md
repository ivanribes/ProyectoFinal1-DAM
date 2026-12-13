# MorososNo

App para repartir gastos de eventos y controlar quién debe qué. Proyecto de 1º de DAM de Ivan Ribés que se está terminando con lo aprendido en 2º.

- Java 25, Maven, consola. Entrada: `App.MorososNo`. Persistencia a medias: JDBC contra PostgreSQL (Supabase), ver `SCHEMA.md`.
- Planteamiento original: `documentos/Planteamiento MorososNo.odt`.
- Comprobar: `mvn -B verify`.
- Plan: `docs/PLAN.md`. Estado de partida: `docs/DIAGNOSTICO.md`.

## Reglas
- Se trabaja con `/siguiente-tarea`. Rama base `agentes/evolucion`; `main` no se toca.
- Los agentes no se conectan a Supabase ni ejecutan `Bd.Test*`: las pruebas van contra una base de datos local o en memoria. Nunca se sube `.env`.
- Explicaciones en español y sin repasar lo básico de programación.
- Ivan quiere aprender: en las tareas de modo `reto` no se escribe la solución.
- El uso de IA se documenta: cada tarea deja su nota en `docs/aprendido/`.
