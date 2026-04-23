Identifica, documenta y prioriza deuda tecnica o de diseno en el proyecto.

*Este comando aplica tanto a deuda de codigo (fase de prototipo/produccion) como a deuda de diseno (decisiones tomadas a la rapida que necesitan revisarse).*

Sigue este flujo:

1. **Escanear deuda existente**:
   - Lee `design/decisions/` para decisiones marcadas como temporales
   - Lee `design/gdd/` para secciones con `[pendiente]` o `[revisar]`
   - Si hay codigo, busca TODOs, HACKs, FIXMEs

2. **Clasificar cada item de deuda**:
   - **Tipo**: diseno / arquitectura / implementacion / documentacion
   - **Impacto**: critico (bloquea features) / moderado (reduce calidad) / bajo (cosmético)
   - **Urgencia**: debe resolverse antes del prototipo / antes de produccion / puede esperar

3. **Generar registro de deuda**:
   ```
   # Registro de Deuda Tecnica — [fecha]

   ## Critica
   - [ ] [item] — Impacto: [descripcion] — Resolver antes de: [milestone]

   ## Moderada
   - [ ] [item] — Impacto: [descripcion]

   ## Baja
   - [ ] [item]
   ```

4. **Recomendacion de priorizacion**:
   - Que deuda resolver en el proximo sprint
   - Que puede convivir con el proyecto por ahora
   - Que probablemente nunca vale la pena resolver (y se puede eliminar)

5. Guarda en `design/decisions/tech-debt.md` (actualiza si ya existe).
