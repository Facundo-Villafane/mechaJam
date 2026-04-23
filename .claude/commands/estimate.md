Estima el esfuerzo de una tarea o conjunto de tareas de diseno o desarrollo.

Sigue este flujo:

1. **Clarificar que se quiere estimar**:
   - Si el usuario no especifica, pide que liste las tareas
   - Pregunta: ¿es para diseno, implementacion, o ambos?

2. **Para cada tarea**, estima en base a:
   - Complejidad del diseno (¿hay incertidumbre?)
   - Dependencias (¿requiere que otra cosa este lista primero?)
   - Familiaridad (¿es territorio conocido o nuevo?)

3. **Formato de estimacion**:
   ```
   | Tarea                  | Optimista | Probable | Pesimista | Notas                        |
   |------------------------|-----------|----------|-----------|------------------------------|
   | [tarea 1]              | 1d        | 2d       | 4d        | [supuesto o riesgo clave]    |
   ```

4. **Suma total** con rango optimista/pesimista

5. **Flags de riesgo**:
   - Tareas con alta varianza (pesimista > 2x optimista): marcar con ⚠️
   - Dependencias criticas no resueltas
   - Decisiones de diseno pendientes que bloquean la estimacion

6. **Recomendacion**: si hay alta incertidumbre, sugiere hacer un spike de investigacion antes de comprometer la estimacion.

Sé conservador. Es mejor entregar antes de lo estimado que tarde.
