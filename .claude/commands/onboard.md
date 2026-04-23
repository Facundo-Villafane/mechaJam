Genera un documento de onboarding para que cualquier persona (o una sesion nueva de Claude) pueda entender rapidamente el proyecto.

Sigue este flujo:

1. **Recopilar estado del proyecto**:
   - Lee todo lo que exista en `design/`
   - Lee `CLAUDE.md` para entender el portal

2. **Generar el documento de onboarding** con estas secciones:

   ```
   # Onboarding: [Nombre del Juego]
   Actualizado: [fecha]

   ## En una oracion
   [que es el juego]

   ## La vision
   [player fantasy y pilares de diseno en formato resumido]

   ## El core loop
   [micro/meso/macro loop en bullets]

   ## Sistemas principales
   [lista de sistemas con estado: definido/en progreso/pendiente]

   ## Decisiones clave tomadas
   [las 3-5 decisiones mas importantes con razon]

   ## Estado actual del proyecto
   [etapa + que se esta trabajando ahora]

   ## Donde esta todo
   - Vision: design/concept/vision.md
   - GDD: design/gdd/
   - Sprint actual: design/sprints/sprint-[N].md

   ## Para empezar a trabajar
   [los 2-3 primeros pasos para alguien nuevo]

   ## Preguntas abiertas importantes
   [decisiones pendientes que afectan el desarrollo]
   ```

3. Guarda en `design/ONBOARDING.md`

4. Recomienda actualizar este documento al final de cada sprint o milestone.
