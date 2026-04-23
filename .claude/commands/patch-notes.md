Redacta las patch notes para una version del juego orientadas al jugador.

*Diferencia con /changelog: el changelog es para el equipo de desarrollo (tecnico), las patch notes son para los jugadores (amigables y en lenguaje de juego).*

Sigue este flujo:

1. **Contexto de la version**:
   - ¿Que version es? ¿Que tipo de update? (content, balance, bugfix, major)
   - Lee el changelog tecnico si existe

2. **Traducir cambios tecnicos a lenguaje de jugador**:
   - "Refactorizado el sistema de inventario" → "El inventario ahora responde mas rapido"
   - "Balanceado el DPS del jefe 3" → "El Jefe de la Mazmorra perdio un poco de poder de ataque"
   - Usa el vocabulario del mundo del juego, no terminos tecnicos

3. **Estructura de las patch notes**:
   ```
   # [Nombre del Juego] — Version [X.Y.Z]
   [Fecha]

   ## [Titular llamativo del update]
   [1-2 oraciones describiendo el tema principal del patch]

   ## Novedades
   - [feature nueva explicada desde perspectiva del jugador]

   ## Cambios de balance
   - [que cambio y como afecta al juego]

   ## Correcciones
   - [bug corregido en lenguaje de jugador]

   ## Conocido
   - [bugs conocidos que aun no estan corregidos]
   ```

4. **Tono**: usa el tono del juego. Un juego oscuro tiene patch notes serias; uno caricaturesco puede tener humor.

5. Guarda en `design/decisions/patch-notes-[version].md`
