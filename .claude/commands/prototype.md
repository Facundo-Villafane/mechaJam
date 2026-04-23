Planifica y guia el proceso de prototipado de una mecanica o sistema.

*Nota: Este comando es para la fase de prototipado. Si aun estas en planificacion, usa /brainstorm o /design-review primero.*

Sigue este flujo:

1. **Clarificar que se va a prototipar**:
   - ¿Que mecanica o hipotesis se quiere validar?
   - ¿Cual es la pregunta de diseno que el prototipo debe responder?
   - ¿Que motor/tecnologia se usara?

2. **Definir el prototipo minimo**:
   - La version mas simple que responde la pregunta de diseno
   - Lo que NO entra en el prototipo (igualmente importante)
   - Criterios de exito: ¿como sabes si la mecanica funciona?

3. **Generar plan de prototipado**:
   ```
   # Plan de Prototipo: [nombre]

   ## Hipotesis a validar
   "Si [mecanica], entonces [resultado esperado en el jugador]"

   ## Scope del prototipo
   ### Incluye
   - [elemento minimo necesario]

   ### Excluye explicitamente
   - [arte final, menus, sonido, etc]

   ## Criterios de exito
   - [ ] [criterio verificable y especifico]

   ## Tareas
   - [ ] [tarea] — [estimacion]

   ## Fecha de evaluacion
   [cuando se va a testear]
   ```

4. **Despues del prototipo** — usar `/playtest-report` para documentar resultados

Guarda el plan en `design/gdd/prototype-[nombre].md` si el usuario aprueba.
