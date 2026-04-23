Genera un mapa visual y estructurado de todos los sistemas del juego y sus relaciones.

Sigue este flujo:

1. **Recopilar sistemas** — Lee todo lo que existe en `design/gdd/` y `design/systems/`

2. **Si no hay suficiente documentacion**, pregunta al usuario:
   - Cuales son los sistemas principales del juego que tiene en mente
   - Como imagina que interactuan

3. **Generar el mapa** en formato texto/markdown con:

   **Sistemas identificados:**
   Para cada sistema:
   - Nombre y descripcion en una linea
   - Inputs: que recibe de otros sistemas
   - Outputs: que produce para otros sistemas
   - Estado: [ ] Sin definir / [~] Parcial / [x] Especificado

   **Diagrama de dependencias** (en texto):
   ```
   [Sistema A] ──feed──► [Sistema B]
   [Sistema B] ──modifica──► [Sistema C]
   [Sistema C] ──bloquea──► [Sistema A]
   ```

   **Loops identificados:**
   - Loop de refuerzo: [descripcion]
   - Loop de balanceo: [descripcion]

4. **Identificar gaps**:
   - Sistemas mencionados pero no definidos
   - Dependencias sin resolver
   - Posibles conflictos entre sistemas

5. **Sugerir proximos pasos**: que sistemas conviene definir primero (por dependencias criticas)

6. Ofrece guardar el mapa en `design/gdd/systems-map.md`
