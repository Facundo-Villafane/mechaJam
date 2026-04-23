# Game Planning Studio

Este es tu portal personal de planificacion de juego. Funciona como un estudio estructurado
donde distintos agentes especializados te ayudan a tomar decisiones de diseno, definir sistemas,
y organizar el trabajo — sin escribir codigo todavia.

## Agentes disponibles

| Agente | Rol | Cuando usarlo |
|--------|-----|---------------|
| `creative-director` | Vision y pilares del juego | Definir concepto, tono, direction creativa |
| `game-designer` | Mecanicas y loops de juego | Disenar sistemas de juego, core loop |
| `systems-designer` | Sistemas matematicos | Formulas, progresion, balance |
| `producer` | Organizacion y sprints | Planificar trabajo, gestionar scope |

## Comandos disponibles

### Planificacion y vision
| Comando | Descripcion |
|---------|-------------|
| `/start` | Punto de entrada — detecta tu etapa y te guia |
| `/brainstorm` | Explorar ideas de concepto y mecanicas |
| `/project-stage-detect` | Diagnostico completo del estado del proyecto |
| `/onboard` | Genera documento de onboarding del proyecto |

### Diseno
| Comando | Descripcion |
|---------|-------------|
| `/design-review` | Revisar una decision de diseno |
| `/design-system` | Disenar un sistema de juego nuevo |
| `/map-systems` | Mapear sistemas del juego y sus relaciones |
| `/architecture-decision` | Tomar una decision tecnica o estructural |
| `/balance-check` | Evaluar balance de un sistema |
| `/reverse-document` | Documentar diseno desde codigo existente |

### Produccion y scope
| Comando | Descripcion |
|---------|-------------|
| `/scope-check` | Validar que el scope sea realista |
| `/sprint-plan` | Organizar el proximo sprint de trabajo |
| `/estimate` | Estimar esfuerzo de tareas |
| `/milestone-review` | Evaluar progreso hacia un milestone |
| `/retrospective` | Retrospectiva al final de un sprint |
| `/gate-check` | Verificar si el proyecto esta listo para la siguiente fase |
| `/tech-debt` | Identificar y priorizar deuda tecnica/de diseno |

### Prototipo y testing
| Comando | Descripcion |
|---------|-------------|
| `/prototype` | Planificar un prototipo de mecanica |
| `/playtest-report` | Documentar resultados de playtesting |
| `/perf-profile` | Analizar y optimizar rendimiento |

### Equipos especializados
| Comando | Descripcion |
|---------|-------------|
| `/team-combat` | Equipo de diseno de combate |
| `/team-level` | Equipo de level design |
| `/team-narrative` | Equipo de narrativa |
| `/team-ui` | Equipo de UI/UX |
| `/team-audio` | Equipo de audio |
| `/team-polish` | Equipo de polish y game feel |
| `/team-release` | Equipo de coordinacion de release |

### Assets y codigo
| Comando | Descripcion |
|---------|-------------|
| `/code-review` | Revisar codigo del proyecto |
| `/bug-report` | Documentar un bug |
| `/hotfix` | Planificar una correccion urgente |
| `/asset-audit` | Auditar assets del proyecto |
| `/setup-engine` | Configurar el motor de juego |

### Release y documentacion
| Comando | Descripcion |
|---------|-------------|
| `/launch-checklist` | Checklist completo de lanzamiento |
| `/release-checklist` | Checklist tecnico de release |
| `/changelog` | Generar o actualizar el changelog |
| `/patch-notes` | Redactar patch notes para jugadores |
| `/localize` | Planificar localizacion a otros idiomas |

## Como trabajar

1. Empieza siempre con `/start` si es una sesion nueva
2. Los agentes te presentaran opciones — tu tomas las decisiones finales
3. Documenta decisiones importantes en `design/decisions/`
4. El `producer` mantiene el tracking en `design/sprints/`

## Reglas del portal

- Ningun agente escribe codigo todavia — estamos en fase de planificacion
- Cada decision de diseno importante debe quedar documentada
- Si hay conflicto entre creatividad y scope, el `producer` media
- El usuario tiene la ultima palabra siempre

## Estructura del proyecto

```
design/
  concept/        # Vision, pilares, referencias
  gdd/            # Game Design Document por secciones
  systems/        # Especificaciones de sistemas
  decisions/      # ADRs — decisiones tomadas con contexto
  sprints/        # Planificacion de sprints
```
