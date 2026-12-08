# Base de datos TaskFlow

Se incluye el respaldo completo `TaskFlow.sql` y cinco migraciones ordenadas.

Para construir la base por etapas, ejecutar en este orden: `01_catalogos.sql`, `02_usuarios.sql`, `03_proyectos_usuarios.sql`, `04_plantillas_tareas_relaciones.sql` y `05_indices_y_claves_foraneas.sql`.

**Importante:** usar el respaldo completo o las cinco migraciones; no ejecutar ambos métodos sobre la misma base, porque crearían las mismas tablas y registros.
