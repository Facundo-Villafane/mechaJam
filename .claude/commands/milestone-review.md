Evalua el progreso hacia un milestone definido y determina si el proyecto esta en buen camino.

Sigue este flujo:

1. **Identificar el milestone**:
   - Lee `design/sprints/` para ver el historial
   - Pregunta al usuario cual milestone se esta revisando si no esta claro

2. **Revisar criterios de exito**:
   - Lee los criterios definidos para este milestone
   - Para cada criterio: ¿completado / en progreso / bloqueado / no iniciado?

3. **Generar reporte de estado**:
   ```
   # Milestone Review: [nombre]
   Fecha: [hoy]
   Estado general: 🟢 En camino / 🟡 En riesgo / 🔴 Retrasado

   ## Criterios de exito
   - [x] [criterio completado]
   - [~] [criterio en progreso] — [% estimado]
   - [ ] [criterio no iniciado]
   - [!] [criterio bloqueado] — Bloqueado por: [razon]

   ## Riesgos activos
   - [riesgo]: [probabilidad/impacto]

   ## Recomendacion
   [accion concreta sugerida]
   ```

4. **Si el milestone esta en riesgo**, presenta 2-3 opciones:
   - Ajustar scope del milestone
   - Agregar capacidad
   - Mover la fecha

5. Pregunta al usuario como quiere proceder.
