Facilita una revision estructurada de una decision o elemento de diseno.

Requiere que el usuario especifique que quiere revisar. Si no lo especifica, pregunta.

Sigue este flujo:

1. **Entender el sujeto de revision**:
   - Que elemento de diseno se esta revisando
   - En que estado esta (idea, borrador, especificado)
   - Que duda o decision especifica se necesita resolver

2. **Leer contexto relevante** en `design/`:
   - `design/concept/vision.md` para pilares
   - El documento GDD o sistema relevante

3. **Evaluacion contra pilares**:
   - Para cada pilar del juego: ¿este elemento lo refuerza, es neutral, o lo contradice?
   - Identifica tensiones o inconsistencias

4. **Identificar preguntas abiertas**:
   - Que no esta definido aun que afecta esta decision
   - Que edge cases no estan cubiertos

5. **Propuesta**:
   - Si el elemento esta bien: confirmar y sugerir documentacion
   - Si tiene problemas: presentar 2-3 alternativas con trade-offs
   - Si falta contexto: listar preguntas especificas a responder primero

6. **Documentar** la decision en `design/decisions/` si el usuario lo aprueba.

Se directo sobre los problemas. No suavices feedback importante.
