Guia la configuracion inicial del motor de juego elegido para el proyecto.

Sigue este flujo:

1. **Identificar el motor**:
   - ¿Godot 4 / Unity / Unreal Engine 5 / otro?
   - Si no esta decidido, usa `/architecture-decision` primero

2. **Configuracion inicial segun motor**:

   ### Godot 4
   - Estructura de carpetas recomendada: `scenes/`, `scripts/`, `assets/`, `addons/`
   - Configuraciones de proyecto recomendadas (rendering, physics layers)
   - Plugins utiles para el tipo de juego
   - Configuracion de version control (.gitignore para Godot)

   ### Unity
   - Estructura: `Assets/Scripts/`, `Assets/Scenes/`, `Assets/Art/`, `Assets/Audio/`
   - .gitignore para Unity
   - Package Manager: paquetes esenciales segun el tipo de juego
   - Configuracion de Player Settings basica

   ### Unreal Engine 5
   - Estructura de carpetas en Content Browser
   - .gitignore para UE5
   - Plugins a habilitar/deshabilitar
   - Configuracion de DefaultEngine.ini basica

3. **Documentar la decision de motor** en `design/decisions/ADR-001-motor.md` si no esta documentada

4. **Generar checklist de setup**:
   ```
   # Setup: [Motor] [Version]

   ## Completado
   - [x] Proyecto creado
   - [x] Estructura de carpetas

   ## Pendiente
   - [ ] Version control configurado
   - [ ] Build settings configurados
   - [ ] Primer escena/level creado
   ```

Guarda la checklist en `design/decisions/setup-engine.md`
