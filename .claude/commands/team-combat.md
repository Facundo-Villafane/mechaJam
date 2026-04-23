Convoca al equipo virtual de combate para disenar o iterar sobre sistemas de combate.

Coordina los agentes: `game-designer` (lead), `systems-designer` (balance), `gameplay-programmer` (cuando exista).

Sigue este flujo:

1. **Definir el objetivo de la sesion**:
   - ¿Disenar el sistema de combate desde cero?
   - ¿Iterar sobre un sistema existente?
   - ¿Resolver un problema de balance especifico?

2. **Contexto necesario**:
   - Lee la vision del juego en `design/concept/vision.md`
   - Lee cualquier diseno de combate existente en `design/gdd/`
   - Pregunta: ¿cual es la player fantasy del combate?

3. **Estructura del sistema de combate** — cubre estos aspectos:
   - **Feel**: como se siente golpear, moverse, esquivar
   - **Legibilidad**: el jugador entiende que esta pasando
   - **Profundidad**: opciones interesantes sin abrumar
   - **Feedback**: hits, daño, estados, muerte

4. **Iteracion de diseno**:
   - Para cada elemento: presenta 2-3 opciones con referencias de juegos
   - Documenta la decision y la razon

5. **Outputs esperados**:
   - Documento de diseno de combate en `design/gdd/combat-system.md`
   - Especificaciones numericas en `design/systems/combat-specs.md` (via `systems-designer`)

Mantente en diseno — no implementes codigo en esta sesion.
