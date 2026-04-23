Disenha un sistema de juego nuevo desde cero con el agente `game-designer`.

Diferencia con /brainstorm: este comando va directo a especificacion, asume que ya hay una vision definida.

Sigue este flujo:

1. **Contexto obligatorio**:
   - Lee `design/concept/vision.md` para entender los pilares
   - Pregunta: ¿que sistema se quiere disenar? ¿ya hay ideas previas?

2. **Definir el rol del sistema**:
   - ¿En que parte del loop encaja? (micro / meso / macro)
   - ¿Que necesidad del jugador satisface? (autonomia, competencia, relacion)
   - ¿Como refuerza los pilares del juego?

3. **Explorar opciones de diseno** — Presenta 2-3 enfoques:
   - Para cada uno: descripcion, player fantasy, complejidad, riesgos
   - Referencia a juegos que usan un enfoque similar

4. **Especificar el sistema elegido** — Secciones:
   ```
   # Sistema: [nombre]

   ## Overview
   [descripcion en 2-3 oraciones]

   ## Player Fantasy
   [que se supone que debe sentir el jugador]

   ## Reglas detalladas
   [como funciona paso a paso]

   ## Formulas (si aplica)
   [expresiones matematicas con variables definidas]

   ## Edge Cases
   [casos limite y como se manejan]

   ## Dependencias
   [que otros sistemas requiere o afecta]

   ## Knobs de tuning
   [parametros ajustables y sus rangos seguros]

   ## Criterios de aceptacion
   [como saber que el sistema funciona]
   ```

5. Cada seccion requiere aprobacion del usuario antes de continuar.
6. Guarda en `design/gdd/system-[nombre].md`
