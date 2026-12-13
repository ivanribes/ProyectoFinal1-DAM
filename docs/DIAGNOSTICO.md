# Diagnóstico (13-12-2026)

Base: `bd-supabase`, que incluye `main` y `refactor1`. Se estaba migrando de listas en memoria a PostgreSQL con JDBC.

## Comprobado
1. **No compila.** El código llama a `Evento` con las firmas antiguas y nuevas a la vez (p. ej. `getListParticipantes()` frente a `getListParticipantes(gestorMorosos)`), y faltan métodos como `recalcularImporte`.

## Visto leyendo el código (confirmar al compilar)
2. Se compara con `==` (`p.getUsuario() == usuario`). Los DAO crean un objeto nuevo en cada consulta, así que fallará en "mis eventos", pagos, rankings y exportación.
3. Saldar, confirmar, rechazar y penalizar solo cambian el objeto en memoria: ningún DAO guarda el estado del pago.
4. `ParticipantesEventoDAO.insertar` escribe la columna `dias_retraso`, que no está en `SCHEMA.md`.
5. Desactivar usuario cambia el objeto, pero no llama a `UsuarioDAO.desactivarUsuario`.
6. La carga de datos de prueba está comentada en `Aplicacion`.

## Ya resuelto en `refactor1`
Creador y duplicados como participantes, alta con pagos iniciados (se bloquea), permisos del creador y entradas no numéricas. Allí hay pruebas en `src/test/java/Pruebas/ReglasNegocioIntensivasTest.java`, aprovechables.

## Pendiente del planteamiento
Rankings con SQL e interfaz gráfica.
