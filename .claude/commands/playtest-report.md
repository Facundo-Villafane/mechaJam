Documenta y analiza los resultados de una sesion de playtesting.

Sigue este flujo:

1. **Contexto de la sesion**:
   - ¿Que se estaba probando? (mecanica, nivel, sistema)
   - ¿Quien jugo? (el desarrollador solo, amigos, desconocidos)
   - ¿Cuanto tiempo duro la sesion?

2. **Recopilar observaciones** — Pregunta al usuario:
   - ¿Que momentos fueron mas divertidos?
   - ¿Donde se atasco o confundio el jugador?
   - ¿Que comportamientos inesperados surgieron?
   - ¿Llego el jugador al estado emocional deseado?

3. **Analizar contra la hipotesis original**:
   - Lee el prototipo o diseno que se estaba probando
   - ¿La hipotesis se confirmo, se rechazo, o los resultados son mixtos?

4. **Generar reporte**:
   ```
   # Playtest Report — [fecha]
   Sistema/mecanica probada: [nombre]
   Sesiones: [N] | Duracion promedio: [X min]

   ## Hipotesis original
   [hipotesis del prototipo]

   ## Resultado: Confirmada / Rechazada / Mixta

   ## Observaciones clave
   ### Lo que funciono
   - [observacion]

   ### Lo que no funciono
   - [observacion]

   ### Comportamientos inesperados
   - [observacion]

   ## Cambios recomendados
   - [cambio concreto con razon]

   ## Proximos pasos
   - [ ] [accion]
   ```

5. Guarda en `design/gdd/playtest-[fecha].md`
