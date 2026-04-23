Evalua el balance de un sistema de juego: economia, combate, progresion, u otro.

Sigue este flujo:

1. **Identificar el sistema a revisar**:
   - Lee la especificacion en `design/systems/` o `design/gdd/`
   - Pregunta si no esta documentado: describe el sistema brevemente

2. **Seleccionar tipo de analisis**:
   - **Economia**: recursos, ingresos, egresos, inflacion
   - **Combate**: DPS, TTK, counters, dominancia
   - **Progresion**: curva de XP, ritmo de desbloqueos, power spikes
   - **Mecanicas**: opciones dominantes, estrategias degeneradas

3. **Analisis segun tipo**:

   ### Economia
   - Mapear todos los sources y sinks de cada recurso
   - Identificar loops que generan inflacion o deflacion
   - Detectar si algun recurso nunca se gasta (acumulacion infinita)

   ### Combate/Balance de unidades
   - Tabla de counters: ¿hay opciones dominantes sin counter?
   - Costo vs efectividad de cada opcion
   - TTK (time to kill) en distintos escenarios

   ### Progresion
   - Graficar la curva de poder en el tiempo
   - Identificar power spikes abruptos
   - Comparar ritmo de desafio vs ritmo de poder del jugador

4. **Reporte de balance**:
   ```
   # Balance Check: [sistema]
   Fecha: [fecha]

   ## Issues criticos (rompen el juego)
   - [issue con datos]

   ## Issues moderados (reducen la diversidad de opciones)
   - [issue]

   ## Esta bien (no requiere cambios)
   - [elemento]

   ## Cambios recomendados
   - [cambio especifico con justificacion]
   ```

5. Guarda en `design/systems/balance-[sistema].md` si el usuario aprueba.
