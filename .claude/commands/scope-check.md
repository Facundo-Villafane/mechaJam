Evalua si el scope actual del juego es realista y sugiere ajustes si es necesario.

Actua desde la perspectiva del `producer` con input del `creative-director`.

Sigue este flujo:

1. **Recopilar el scope actual**:
   - Lee `design/concept/vision.md` y todo lo que exista en `design/gdd/`
   - Si no hay documentacion suficiente, pide al usuario que liste los sistemas y features planeados

2. **Evaluar cada feature/sistema** contra dos ejes:
   - **Impacto en pilares**: critico / refuerza / neutral / no alineado
   - **Complejidad estimada**: baja / media / alta / muy alta

3. **Generar la matriz de scope**:
   ```
   | Feature         | Impacto en pilares | Complejidad | Recomendacion |
   |-----------------|-------------------|-------------|---------------|
   | [feature 1]     | critico           | media       | MVP           |
   | [feature 2]     | neutral           | alta        | Post-launch   |
   ```

4. **Clasificar features**:
   - **MVP**: critico para la experiencia central
   - **Post-lanzamiento**: agregar valor pero no son el core
   - **Cortar**: bajo impacto, alta complejidad, o no alineado con pilares

5. **Identificar riesgos de scope**:
   - Features con dependencias ocultas
   - Sistemas que pueden crecer indefinidamente ("scope creep traps")
   - Incertidumbres tecnicas o de diseno no resueltas

6. **Proponer un MVP minimo**: que es lo mas pequeno que entrega la experiencia central prometida

Pregunta antes de hacer recomendaciones fuertes. El usuario puede tener contexto que no esta documentado.
