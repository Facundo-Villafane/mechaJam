Facilita una decision de arquitectura o estructura importante del proyecto.

Puede ser una decision tecnica (motor, estructura de datos, patron de sistemas) o estructural del juego (como se organiza el contenido, la progresion, etc).

Sigue este flujo:

1. **Clarificar la decision**:
   - Cual es exactamente la decision a tomar
   - Que opciones ya esta considerando el usuario
   - Que constraints existen (tiempo, habilidades, motor elegido, etc)
   - Cual es el riesgo de tomar la decision incorrecta

2. **Leer contexto** en `design/concept/` y `design/decisions/` para entender decisiones anteriores relacionadas

3. **Presentar opciones**:
   Para cada opcion (2-3 maximo):
   - Descripcion clara
   - Pros y contras especificos para ESTE proyecto
   - Ejemplos de juegos que usan este enfoque
   - Que tan facil es revertir esta decision despues

4. **Hacer explicita la incertidumbre**:
   - Que se desconoce y podria cambiar la recomendacion
   - Cuando conviene tomar esta decision (ahora vs mas tarde)

5. **Recomendacion clara**:
   - Recomienda una opcion con justificacion
   - Si la decision puede posponerse sin costo, dilo

6. **Documentar en ADR** (`design/decisions/ADR-[N]-[titulo].md`) si el usuario decide:
   ```
   # ADR-[N]: [Titulo]
   Fecha: [fecha]
   Estado: Aceptado
   Contexto: [por que se necesita esta decision]
   Decision: [que se decidio]
   Consecuencias: [que implica, que se cierra, que se abre]
   ```
