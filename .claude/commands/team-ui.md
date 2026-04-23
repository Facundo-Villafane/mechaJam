Convoca al equipo virtual de UI/UX para disenar interfaces y experiencia de usuario.

Coordina los agentes: `game-designer` (flow), `ux-designer` (cuando exista), `ui-programmer` (cuando exista).

Sigue este flujo:

1. **Objetivo de la sesion**:
   - ¿Disenar una pantalla especifica? (menu principal, HUD, inventario)
   - ¿Definir el sistema de UI del juego?
   - ¿Revisar el flujo de navegacion?

2. **Principios de UI para juegos**:
   - **Diegetic vs non-diegetic**: ¿la UI existe en el mundo del juego o es overlay?
   - **Claridad**: el jugador siempre sabe que puede hacer y cual es su estado
   - **Feedback**: cada accion tiene respuesta visual/auditiva inmediata
   - **Consistencia**: mismas acciones → mismos controles en todo el juego

3. **Para cada pantalla, documentar**:
   - Proposito: que decision o informacion maneja el jugador aqui
   - Elementos: lista de todos los elementos visuales e interactivos
   - Flujo: de donde se llega y a donde se puede ir
   - Estados: normal, hover, selected, disabled, loading, error

4. **Accessibility basico**:
   - Contraste de color (WCAG AA minimo)
   - Tamano de texto legible
   - Targets de click/tap suficientemente grandes

5. **Outputs**:
   - Flujo de UI: `design/gdd/ui-flow.md`
   - Pantalla especifica: `design/gdd/ui-[pantalla].md`

Describe las pantallas en texto — los wireframes y mockups son trabajo del artista.
