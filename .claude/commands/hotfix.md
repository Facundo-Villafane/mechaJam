Planifica y ejecuta una correccion urgente sin interrumpir el flujo de desarrollo principal.

*Usar cuando hay un bug critico que debe resolverse inmediatamente.*

Sigue este flujo:

1. **Clarificar la urgencia**:
   - ¿Que esta roto exactamente?
   - ¿Bloquea completamente el desarrollo o el juego?
   - ¿Hay un workaround temporal mientras se arregla?

2. **Scope minimo del fix**:
   - La correccion mas pequena posible que resuelve el problema
   - Que NO se va a tocar (para no introducir regresiones)
   - Criterio de verificacion: ¿como sabes que el fix funciono?

3. **Plan de hotfix**:
   ```
   # Hotfix: [descripcion del problema]
   Fecha: [fecha]
   Prioridad: Critica

   ## Problema
   [descripcion breve]

   ## Fix propuesto
   [cambio minimo a realizar]

   ## Archivos a modificar
   - [archivo]

   ## Verificacion
   - [ ] [como confirmar que funciona]

   ## Riesgo de regresion
   [que podria romperse con este cambio]
   ```

4. Despues del fix, recomienda documentar la causa raiz en `design/decisions/tech-debt.md` para evitar recurrencia.

Mantente en el scope minimo. Un hotfix no es el momento de refactorizar.
