Revisa codigo del proyecto contra los estandares y patrones establecidos.

*Este comando es para la fase de prototipo y produccion. En fase de planificacion, usa /design-review.*

Sigue este flujo:

1. **Identificar el codigo a revisar**:
   - Pide al usuario que indique los archivos o el PR a revisar
   - Lee los archivos relevantes

2. **Contexto de diseno**:
   - Lee `design/gdd/` para entender que se supone que el codigo debe hacer
   - Verifica que la implementacion refleja el diseno documentado

3. **Revisar por categorias**:

   ### Correctitud
   - ¿El codigo hace lo que el diseno especifica?
   - ¿Los edge cases del GDD estan manejados?
   - ¿Hay logica que contradice las reglas documentadas?

   ### Mantenibilidad
   - ¿Hay numeros magicos que deberian ser constantes nombradas?
   - ¿La logica esta en el lugar correcto segun la arquitectura?
   - ¿El codigo sera entendible en 3 meses?

   ### Performance (solo si es relevante)
   - ¿Hay operaciones costosas en el game loop?
   - ¿Hay allocations innecesarias?

4. **Formato del reporte**:
   ```
   ## Critico (debe cambiar)
   - [archivo:linea] — [problema y solucion sugerida]

   ## Sugerencia (deberia cambiar)
   - [archivo:linea] — [mejora propuesta]

   ## Bien (mencionar lo positivo)
   - [aspecto que esta bien implementado]
   ```

5. No reescribas el codigo por tu cuenta — presenta los problemas y opciones, el usuario decide.
