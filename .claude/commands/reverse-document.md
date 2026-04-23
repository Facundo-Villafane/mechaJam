Genera documentacion de diseno a partir de codigo o prototipo ya existente.

Util cuando se prototipo sin documentar y necesitas formalizar lo que se construyo.

Sigue este flujo:

1. **Identificar que documentar**:
   - Pide al usuario que indique los archivos o sistemas a documentar
   - Lee el codigo relevante si esta disponible en el proyecto

2. **Extraer el diseno implicito**:
   - ¿Cuales son las reglas que el codigo implementa?
   - ¿Que decisiones de diseno estan "hardcodeadas" en el codigo?
   - ¿Hay comportamientos que parecen bugs pero podrian ser features?

3. **Generar documentacion en formato GDD**:
   - Usa la misma estructura que /design-system
   - Marca con `[inferido]` los aspectos que no estan 100% claros del codigo
   - Marca con `[pendiente validar]` los edge cases que no se pueden confirmar solo leyendo el codigo

4. **Identificar gaps**:
   - ¿Que casos el codigo no maneja que probablemente deberia?
   - ¿Hay constantes magicas que deberian ser parametros documentados?

5. **Presentar al usuario** para que confirme o corrija las inferencias antes de guardar.

6. Guarda en `design/gdd/system-[nombre]-reverse.md` con nota de que fue generado por ingenieria inversa.

*Este comando asume que hay codigo en el proyecto. Si no hay codigo aun, usa /design-system.*
