# Atletismo Cent · App del entrenador

App web (un solo `index.html`, sin compilación) para el grupo de atletismo Sub-18. Pensada para móvil.

- **Inicio:** entreno de hoy, avisos, próximas competiciones, próximos entrenos y últimas mejores marcas.
- **Entrenamiento:** calendario de martes y jueves con el calendario escolar de la Comunidad de Madrid
  (festivos y vacaciones tachados) y marcas por modalidad: velocidad, resistencia, peso, longitud, altura y relevos.
- **Progresos:** quién más ha mejorado (antes → ahora) y mejores marcas del grupo.
- **Alumnos:** pasar lista y ficha de cada alumno (asistencia, progreso y notas).

Notas:
- Datos del club, días de entreno, temporada, festivos, modalidades, alumnos y competiciones: al principio del `<script>` de `index.html`.
- Los datos se guardan en el móvil (`localStorage`). Copia de seguridad en Ajustes ⚙︎.
- Subir `APP_VERSION` en cada cambio (el icono de la pantalla de inicio se autoactualiza con ella).
- Se publica con GitHub Pages: *Settings → Pages → Branch: main / (root)*.
