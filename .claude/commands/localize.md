Planifica y gestiona la localizacion del juego a otros idiomas.

Sigue este flujo:

1. **Planificacion de localizacion** (fase temprana):
   - ¿A que idiomas se quiere localizar?
   - ¿Cual es el idioma fuente?
   - ¿Hay texto con humor, wordplay o referencias culturales que seran dificiles de traducir?

2. **Auditoria de texto localizable**:
   - UI strings
   - Dialogos y narrativa
   - Nombres de items, habilidades, lugares
   - Texto en texturas o assets (requiere trabajo de arte)
   - Voiceover (si aplica)

3. **Recomendaciones de arquitectura para localizacion**:
   - Nunca hardcodear strings en codigo
   - Usar un sistema de keys (ej: `ui.menu.start` = "Iniciar")
   - Considerar expansion de texto (el aleman puede ser 40% mas largo que el ingles)
   - Fonts que soporten caracteres especiales de los idiomas objetivo

4. **Generar estructura de archivos de localizacion**:
   ```
   localization/
     en/strings.json
     es/strings.json
     [idioma]/strings.json
   ```

5. **Reporte de estado de localizacion**:
   ```
   # Estado de Localizacion
   Idioma fuente: [idioma]
   Idiomas objetivo: [lista]

   | Idioma | UI | Dialogos | Items | Estado |
   |--------|----|----|-------|--------|
   | ES     | 0% | 0% | 0%    | Pendiente |
   ```

Guarda el plan en `design/decisions/localization-plan.md`
