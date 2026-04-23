Genera o actualiza el changelog del proyecto con los cambios recientes.

Sigue este flujo:

1. **Recopilar cambios**:
   - Si hay git, revisa los commits recientes
   - Pregunta al usuario que cambios importantes ocurrieron desde el ultimo changelog
   - Lee el sprint completado en `design/sprints/` para contexto

2. **Clasificar cambios por tipo**:
   - **Added**: nuevas features o sistemas
   - **Changed**: modificaciones a comportamiento existente
   - **Fixed**: bugs corregidos
   - **Removed**: features eliminadas
   - **Design**: decisiones de diseno actualizadas

3. **Formato del changelog** (sigue Keep a Changelog):
   ```markdown
   # Changelog

   ## [version o fecha] — [fecha]

   ### Added
   - [nueva feature o sistema]

   ### Changed
   - [cambio a comportamiento existente]

   ### Fixed
   - [bug corregido]

   ### Design
   - [decision de diseno actualizada]

   ---

   ## [version anterior]
   ...
   ```

4. **Versionado**:
   - En planificacion: usa fechas (2026-04-04)
   - En prototipo: usa v0.x.x
   - En produccion: usa SemVer (MAJOR.MINOR.PATCH)

5. Guarda o actualiza `CHANGELOG.md` en la raiz del proyecto.
