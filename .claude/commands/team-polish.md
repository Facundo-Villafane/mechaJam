Convoca al equipo virtual de polish para refinar la experiencia de juego antes del lanzamiento.

El polish no es agregar features — es hacer que lo que existe se sienta bien. Coordina: `game-designer` (feel), `ux-designer` (flujo), `sound-designer` (feedback sonoro).

Sigue este flujo:

1. **Objetivo de la sesion**:
   - ¿Polish general del juego?
   - ¿Una mecanica o sistema especifico?
   - ¿Una secuencia o momento especifico?

2. **Que es polish en un juego**:
   - **Game feel**: el juego responde con precision y satisfaccion a cada input
   - **Juice**: efectos visuales y sonoros que amplifican cada accion (screen shake, particulas, sonido de impacto)
   - **Feedforward**: el jugador sabe que va a pasar antes de actuar
   - **Feedback**: el jugador sabe inmediatamente el resultado de su accion
   - **Consistencia**: nada se siente fuera de lugar o incompleto

3. **Checklist de polish por area**:

   ### Controls y movimiento
   - [ ] Input lag minimo o inexistente
   - [ ] Animaciones de transicion fluidas
   - [ ] Coyote time / input buffering (si aplica)
   - [ ] Camera no causa mareo

   ### Feedback visual
   - [ ] Cada accion tiene respuesta visual
   - [ ] Hits tienen impacto visible (screen shake, freeze frame)
   - [ ] UI tiene animaciones de entrada/salida
   - [ ] Estados de personaje son legibles (salud baja, estados alterados)

   ### Feedback sonoro
   - [ ] Cada accion importante tiene SFX
   - [ ] SFX varian (sin loops exactos que cansen)
   - [ ] Musica transiciona apropiadamente
   - [ ] Silencio usado intencionalmente en momentos clave

   ### Flujo y UX
   - [ ] El jugador nunca esta confundido sobre que hacer
   - [ ] Loading screens tienen contenido o son muy rapidos
   - [ ] No hay dead ends en la navegacion

4. **Priorizar el polish**:
   - Enfocarse en los momentos que el jugador experimenta mas (el core loop)
   - El primer minuto del juego es el mas importante
   - Un momento excelente > muchos momentos mediocres

5. **Generar lista de tareas de polish** ordenadas por impacto.
   Guarda en `design/decisions/polish-list.md`
