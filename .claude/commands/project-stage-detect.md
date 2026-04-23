Analiza el estado actual del proyecto y genera un reporte de situacion completo.

Mas detallado que /start — este comando hace un diagnostico profundo.

Sigue este flujo:

1. **Escanear todo el contenido de `design/`**:
   - Que documentos existen y en que estado estan
   - Que secciones del GDD estan completas, borradores, o vacias
   - Que decisiones estan documentadas vs pendientes

2. **Clasificar el proyecto en una etapa**:
   - **Concepto**: Solo hay ideas vagas, sin pilares definidos
   - **Vision definida**: Hay pilares y concepto claro, sin GDD
   - **GDD en progreso**: Core loop y sistemas principales definidos parcialmente
   - **GDD completo**: Todos los sistemas principales especificados
   - **Listo para prototipo**: GDD solido, decisiones tecnicas tomadas
   - **En prototipo**: Codigo existente, iterando sobre mecanicas
   - **En produccion**: Prototipo validado, construyendo el juego completo

3. **Generar reporte**:
   ```
   # Estado del Proyecto — [fecha]

   ## Etapa actual: [etapa]

   ## Completitud del diseno
   - Vision/Concepto: [%] — [estado]
   - Core Loop: [%] — [estado]
   - Sistemas principales: [%] — [estado]
   - Sistemas secundarios: [%] — [estado]
   - Decisiones tecnicas: [%] — [estado]

   ## Gaps criticos (bloquean avanzar)
   - [gap 1]

   ## Proximos pasos recomendados
   1. [paso concreto]
   2. [paso concreto]
   ```

4. Pregunta al usuario si quiere abordar alguno de los gaps identificados ahora.
