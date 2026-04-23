Convoca al equipo virtual de release para coordinar el lanzamiento del juego.

Coordina: `producer` (coordinacion), `release-manager` (proceso), `qa-lead` (calidad).

*Este comando orquesta el proceso completo de release. Para checklists especificos, usa /launch-checklist y /release-checklist.*

Sigue este flujo:

1. **Definir el release**:
   - Tipo: Early Access / Demo / Full Release / Update
   - Fecha objetivo
   - Plataformas

2. **Estado actual** — Lee:
   - `design/sprints/` para ver el estado del desarrollo
   - `design/decisions/launch-checklist.md` si existe
   - Pregunta al usuario: ¿hay blockers conocidos?

3. **Plan de release en 3 fases**:

   ### Fase 1: Preparacion (semanas antes)
   - Feature freeze: no mas features, solo fixes
   - QA intensivo
   - Build candidates
   - Materiales de marketing listos

   ### Fase 2: Launch day
   - Build final aprobada
   - Assets de store/plataforma subidos
   - Comunicacion lista (redes, comunidad)
   - Equipo disponible para monitorear

   ### Fase 3: Post-launch (primera semana)
   - Monitoreo de crash reports
   - Respuesta rapida a bugs criticos
   - Engagement con la comunidad
   - Hotfixes si son necesarios

4. **Generar timeline del release**:
   ```
   # Plan de Release: [version/nombre]
   Fecha objetivo: [fecha]

   ## Timeline
   - [fecha -14d]: Feature freeze
   - [fecha -7d]: Build candidate 1
   - [fecha -3d]: Build final aprobada
   - [fecha -1d]: Assets de store actualizados
   - [fecha]: LAUNCH
   - [fecha +1d]: Review de metricas y bugs
   - [fecha +7d]: Retrospectiva del launch

   ## Go/No-Go criteria
   - [ ] [criterio que debe cumplirse para lanzar]

   ## Contactos de emergencia
   - Bug critico: [proceso a seguir]
   ```

5. Guarda en `design/sprints/release-plan-[version].md`
