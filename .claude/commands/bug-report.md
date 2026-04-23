Documenta un bug de forma estructurada para facilitar su diagnostico y resolucion.

Sigue este flujo:

1. **Recopilar informacion del bug**:
   - ¿Que comportamiento esperabas?
   - ¿Que comportamiento ocurrio en su lugar?
   - ¿Como se reproduce? (pasos exactos)
   - ¿Con que frecuencia ocurre? (siempre / a veces / una vez)
   - ¿En que contexto? (motor, plataforma, version del juego)

2. **Clasificar el bug**:
   - **Severidad**: critico (crashea/bloquea) / mayor (rompe mecanica) / menor (cosmético/molestia)
   - **Tipo**: logica de juego / UI / performance / datos / integracion

3. **Generar el reporte**:
   ```
   # Bug: [titulo descriptivo]
   Fecha: [fecha]
   Severidad: [critico/mayor/menor]
   Estado: Abierto

   ## Comportamiento esperado
   [descripcion]

   ## Comportamiento actual
   [descripcion]

   ## Pasos para reproducir
   1. [paso]
   2. [paso]

   ## Contexto
   Motor: [version] | Plataforma: [OS] | Build: [version]

   ## Posible causa
   [hipotesis si la hay]

   ## Archivos sospechosos
   - [archivo relevante]
   ```

4. Guarda en `design/decisions/bugs/bug-[fecha]-[titulo-corto].md`

5. Si el bug es critico, recomienda usar `/hotfix` para planificar la correccion urgente.
