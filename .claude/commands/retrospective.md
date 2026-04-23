Facilita una retrospectiva al final de un sprint o milestone.

Sigue el formato clasico Start/Stop/Continue adaptado al contexto de diseno de juego.

Sigue este flujo:

1. **Contexto**: Lee `design/sprints/` para ver el sprint recien terminado

2. **Preguntas de retrospectiva** — Pregunta al usuario:
   - ¿Que salio bien en este sprint? (Continue)
   - ¿Que no funciono o fue una perdida de tiempo? (Stop)
   - ¿Que deberiamos hacer diferente o empezar a hacer? (Start)
   - ¿Que decision de diseno resultó mejor o peor de lo esperado?

3. **Analisis de velocidad**:
   - Tareas planificadas vs completadas
   - Tareas que se expandieron mas de lo esperado (scope creep)
   - Tareas que tomaron mucho menos de lo estimado

4. **Identificar patrones**:
   - ¿Hay un tipo de tarea que sistematicamente se subestima?
   - ¿Hay decisiones de diseno que quedaron pendientes y bloquearon trabajo?

5. **Generar 2-3 action items concretos** para el proximo sprint

6. **Guardar** en `design/sprints/retro-sprint-[N].md`:
   ```
   # Retro Sprint [N] — [fecha]

   ## Continue
   - [item]

   ## Stop
   - [item]

   ## Start
   - [item]

   ## Velocidad
   Planificado: [X tareas] | Completado: [Y tareas]

   ## Action items para Sprint [N+1]
   - [ ] [accion concreta]
   ```
