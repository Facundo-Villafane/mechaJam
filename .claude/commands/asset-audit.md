Audita los assets del proyecto para identificar problemas de calidad, consistencia, o rendimiento.

*Este comando es para cuando ya tienes assets en el proyecto (fase de prototipo/produccion).*

Sigue este flujo:

1. **Definir el alcance de la auditoria**:
   - ¿Todos los assets o una categoria especifica? (texturas, audio, modelos, sprites)
   - ¿Que problema se quiere resolver? (tamano del build, inconsistencia visual, archivos huerfanos)

2. **Criterios de auditoria segun tipo**:

   ### Texturas/Sprites
   - Resolucion consistente con el art style definido
   - Formato correcto (compresion, mipmap)
   - Nomenclatura consistente
   - Sin assets duplicados

   ### Audio
   - Formato y bitrate adecuados
   - Volumen normalizado
   - Sin archivos de prueba o temporales

   ### Modelos/Animaciones
   - Poligonos dentro del budget
   - Nombres de huesos consistentes
   - Animaciones sin frames de basura

3. **Reporte de auditoria**:
   ```
   # Asset Audit — [fecha]
   Categoria: [tipo]
   Assets revisados: [N]

   ## Problemas criticos
   - [asset/carpeta] — [problema]

   ## Oportunidades de optimizacion
   - [asset] — tamano actual vs recomendado

   ## Assets huerfanos (no referenciados)
   - [asset]

   ## Recomendaciones
   - [accion concreta]
   ```

4. Guarda el reporte en `design/decisions/asset-audit-[fecha].md`
