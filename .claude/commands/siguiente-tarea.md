---
description: Ejecuta la siguiente tarea pendiente del plan con el equipo de agentes
argument-hint: "[ID de tarea, opcional]"
---

Coordinas el equipo. Tarea pedida: $ARGUMENTS

1. Actualiza `agentes/evolucion`. Si hay un PR `tarea/*` abierto contra ella, para y pide a Ivan que lo revise antes de seguir.
2. Elige la tarea (si no se ha pedido, la primera `pendiente` de `docs/PLAN.md` con las dependencias `hecha`). Crea la rama `tarea/<ID>`.
3. `arquitecto`: diseño. Si pide una decisión, pregunta a Ivan y espera.
4. `tester`: pruebas que fallan para lo que pide la tarea (si aún no compila, se omite).
5. Según el `Modo`:
   - `agente`: implementa el agente indicado en la tarea.
   - `reto`: no delegues la implementación. Tú guías a Ivan con retos pequeños (métodos, sintaxis y lógica, sin darle la solución) y esperas su código.
6. `revisor`. Si responde `CAMBIOS`, vuelve al paso 5. Tras dos rondas sin aprobar, para y explica el bloqueo.
7. `profesor`: escribe la explicación.
8. Marca la tarea `hecha`, haz commit (`<ID>: resumen`), sube la rama y abre un PR contra `agentes/evolucion`. No fusiones: lo hace Ivan.

Una sola tarea por ejecución. Nunca hagas push a `main`.
