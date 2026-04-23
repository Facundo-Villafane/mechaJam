Convoca al equipo virtual de level design para disenar niveles, mundos o espacios de juego.

Coordina los agentes: `game-designer` (lead), `creative-director` (vision), `world-builder` (cuando exista).

Sigue este flujo:

1. **Objetivo de la sesion**:
   - ¿Disenar un nivel especifico?
   - ¿Definir el sistema de level design del juego?
   - ¿Revisar un nivel existente?

2. **Contexto del nivel**:
   - ¿En que parte del juego aparece? (tutorial, mid-game, final)
   - ¿Que mecanicas se quieren ensenar o poner a prueba?
   - ¿Cual es la emocion que debe evocar el espacio?

3. **Estructura de diseno de nivel**:
   - **Objetivo del jugador**: que debe hacer para completarlo
   - **Flujo**: camino principal y opcionales
   - **Pacing**: ritmo de tension y relajacion
   - **Puntos de interes**: momentos memorables
   - **Introduccion de mecanicas**: que enseña este nivel

4. **Documento de nivel**:
   ```
   # Nivel: [nombre]

   ## Posicion en el juego
   [numero, acto, contexto narrativo]

   ## Objetivo del jugador
   [que debe lograr]

   ## Mecanicas protagonistas
   [que sistemas del juego se usan/ensenan]

   ## Flujo del nivel (beatmap)
   [secuencia de momentos: encuentro → exploracion → climax → resolucion]

   ## Notas de arte/atmosfera
   [palette, iluminacion, referencias visuales]
   ```

5. Guarda en `design/gdd/level-[nombre].md`
