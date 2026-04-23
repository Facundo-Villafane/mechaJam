Analiza y optimiza el rendimiento del juego.

*Este comando es para la fase de prototipo y produccion.*

Sigue este flujo:

1. **Identificar el problema de rendimiento**:
   - ¿Que metrica esta mal? (FPS, tiempo de carga, memoria, input lag)
   - ¿En que escenario ocurre? (escena especifica, cantidad de entidades, etc)
   - ¿Cual es el target de rendimiento? (60fps en que hardware)

2. **Antes de optimizar — medir**:
   - ¿Tienes datos del profiler? Pide al usuario que comparta los resultados
   - Identifica el bottleneck real antes de proponer soluciones
   - "Premature optimization is the root of all evil" — solo optimizar lo que esta medido

3. **Clasificar el problema**:
   - **CPU**: logica de juego, fisica, AI, scripting
   - **GPU**: draw calls, shaders, fill rate, overdraw
   - **Memoria**: allocations, leaks, assets no descargados
   - **I/O**: carga de assets, serializacion

4. **Proponer optimizaciones** ordenadas por impacto/esfuerzo:
   - Alta ganancia, bajo esfuerzo (hacer primero)
   - Alta ganancia, alto esfuerzo (evaluar)
   - Baja ganancia (evitar por ahora)

5. **Plan de optimizacion**:
   - Cambio especifico a realizar
   - Metrica esperada despues del cambio
   - Como verificar que mejoro sin introducir bugs

No optimices sin datos del profiler. Primero mide, luego optimiza.
