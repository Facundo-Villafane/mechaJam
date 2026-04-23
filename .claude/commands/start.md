Detecta el estado actual del proyecto y guia al usuario al siguiente paso correcto.

Sigue este flujo:

1. Lee CLAUDE.md para entender el portal
2. Revisa que archivos existen en design/ para entender el estado actual
3. Determina en cual de estas etapas esta el proyecto:
   - **A) Sin concepto**: No hay nada en design/concept/
   - **B) Concepto inicial**: Hay algo en design/concept/ pero no hay GDD
   - **C) GDD en progreso**: Hay secciones del GDD pero faltan sistemas
   - **D) Listo para sprint**: El diseno esta suficientemente definido para planificar trabajo

4. Segun la etapa, guia al usuario:
   - **A** → Sugiere empezar con `/brainstorm` para explorar el concepto
   - **B** → Sugiere usar el agente `game-designer` para estructurar el GDD
   - **C** → Sugiere usar `systems-designer` para los sistemas pendientes o `/map-systems` para ver el panorama
   - **D** → Sugiere usar `/sprint-plan` con el `producer`

5. Pregunta al usuario si quiere proceder con la sugerencia o tiene otro objetivo en mente.

Mantente conciso. No hagas mas de 3 preguntas en el primer turno.
