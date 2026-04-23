Checklist tecnico para preparar y ejecutar un release (build, deploy, publicacion).

*Mas tecnico que /launch-checklist, que es mas orientado al producto completo.*

Sigue este flujo:

1. **Tipo de release**:
   - Patch / Minor / Major / Hotfix
   - Version number segun SemVer: MAJOR.MINOR.PATCH

2. **Pre-release checklist**:
   - [ ] Todos los tests pasan
   - [ ] No hay warnings criticos en la build
   - [ ] Changelog actualizado (`/changelog`)
   - [ ] Version number actualizado en el proyecto
   - [ ] Build generada en modo Release (no Debug)
   - [ ] Build probada en plataforma objetivo limpia

3. **Release checklist**:
   - [ ] Tag de git creado con la version
   - [ ] Build subida a la plataforma de distribucion
   - [ ] Store page actualizada (si hay cambios visibles)
   - [ ] Patch notes publicadas (`/patch-notes`)

4. **Post-release**:
   - [ ] Verificar que el build es descargable/jugable
   - [ ] Monitorear crash reports las primeras 24h
   - [ ] Retrospectiva del release (`/retrospective`)

5. Documenta el release en `design/sprints/release-[version].md`:
   ```
   # Release [version] — [fecha]
   Tipo: [patch/minor/major]
   Estado: [completado/en proceso]

   ## Cambios incluidos
   [referencia al changelog]

   ## Issues post-release
   [bugs encontrados despues del release]
   ```
