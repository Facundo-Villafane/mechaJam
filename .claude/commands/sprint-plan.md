Planifica el proximo sprint de trabajo con el agente `producer`.

Sigue este flujo:

1. **Estado actual** — Lee:
   - `design/sprints/` para ver sprints anteriores
   - `design/` completo para entender que esta definido y que falta
   - Pregunta al usuario: que quiere lograr en el proximo sprint

2. **Definir el objetivo del sprint**:
   - Una oracion que describe el resultado principal
   - Criterio de exito: como sabes que el sprint fue exitoso

3. **Generar lista de tareas candidatas**:
   - Basado en lo que falta en el diseno
   - Pregunta al usuario si hay tareas especificas que quiere incluir
   - Estima cada tarea en dias (1-3 dias max por tarea)

4. **Priorizar y filtrar**:
   - Aplica el 20% de buffer: si el sprint es de 10 dias, planifica 8 dias de tareas
   - Prioriza por: dependencias criticas > impacto en pilares > completitud del diseno
   - Mueve el resto al backlog

5. **Identificar riesgos del sprint**:
   - Dependencias externas
   - Decisiones de diseno aun no tomadas que bloquean tareas
   - Incertidumbres que podrian expandir el scope

6. **Presentar el plan al usuario** para aprobacion o ajuste

7. **Guardar en** `design/sprints/sprint-[N].md` con el formato:
   ```markdown
   # Sprint [N] — [fecha inicio] a [fecha fin]

   ## Objetivo
   [Una oracion]

   ## Tareas
   - [ ] [Tarea] — [X dias] — [area: concept/gdd/systems/decisions]

   ## Backlog (proximos sprints)
   - [Tarea postergada]

   ## Riesgos
   - [Riesgo]: Mitigacion: [accion]

   ## Criterios de exito
   - [ ] [Criterio verificable]
   ```

Mantente realista con los tiempos. Es mejor un sprint pequeno completado que uno ambicioso a medias.
