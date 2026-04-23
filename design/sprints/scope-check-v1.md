# Scope Check — mECHAS Game Jam
**Fecha:** 2026-04-23
**Engine:** Godot 4 — enfoque 2.5D (entorno 3D + Sprite3D para mechas/pilotos)
**Equipo:** 2 devs, 1 artista, 1 game designer
**Horizonte:** 8 semanas

---

## Decisión técnica clave
Entorno 3D con Sprite3D (billboard) para personajes. Resuelve z-ordering y profundidad automáticamente. Baja la complejidad del grid táctico de "Muy Alta" a "Media". Libera ~4-6 días de dev.

---

## Matriz de scope

| Sistema | Complejidad | Clasificación |
|---|---|---|
| Grid táctico + renderizado 2.5D | Media | MVP |
| Economía de contrato (balance cerrado) | Alta | MVP |
| Pilotos: stats + estado unificado (daño físico/psicológico) | Alta | MVP |
| Mechas: desgaste persistente por misión | Alta | MVP |
| IA de enemigos básica (acercarse + atacar) | Media | MVP |
| UI de balance sheet por misión | Media | MVP |
| Selección/asignación de contratos | Media | MVP |
| Sistema de turno en combate | Media | MVP |
| Tiempo/calendario mensual básico | Media | **MVP** (entró con el tiempo liberado) |
| Visual novel: escenas con pilotos | Alta | Post-jam |
| Mechas modulares con árbol de modificaciones | Alta | Post-jam |
| Reputación por facción | Alta | **Cortar** |
| Pilotos renunciando/traicionando | Alta | **Cortar** |
| Campaña completa con bancarrota definitiva | Alta | Post-jam |

---

## MVP mínimo

El jugador puede:
1. Ver un pool de 2-3 contratos con condiciones visibles (ingreso esperado, riesgo)
2. Asignar piloto + mecha disponibles en el hangar
3. Ejecutar combate táctico en grid (mover, atacar, recibir daño)
4. Ver balance cerrado post-misión (ingresos − costos desglosados = resultado neto)
5. Ver estado actualizado del piloto (daño persistente) y mecha (desgaste)
6. Avanzar al siguiente mes, pagar costos fijos, recibir nuevo pool de contratos
7. Alcanzar condición de fracaso (bancarrota) o completar N ciclos

**Números concretos:**
- 5-7 contratos fijos
- 3 pilotos con nombre, 1 eje de estado (0-100), 1-2 líneas de personalidad
- 3 tipos de mecha con 3 estados de daño
- 1 tipo de objetivo de misión
- 1 tipo de daño colateral con impacto en balance
- 1 bioma/tipo de mapa
- 1 tipo de mecha enemigo

**No incluye:** narrativa VN, modularidad profunda de mechas, reputación por facción, audio (nice-to-have semana 8).

---

## Distribución de trabajo por rol

### Dev 1 — Sistemas de datos y economía
| Semanas | Tarea |
|---|---|
| 1-2 | Structs de pilotos: stats, daño persistente, modificadores |
| 2-3 | Structs de mechas: desgaste, costo de reparación |
| 3-4 | Economía de contrato: fórmulas de costos, balance cerrado |
| 4-5 | Sistema de contratos: pool, condiciones de acceso |
| 5-6 | Calendario mensual: avance de tiempo, costos fijos |
| 6-7 | Integración loop completo + debugging |
| 7-8 | Calibración de balance numérico |

### Dev 2 — Combate y presentación
| Semanas | Tarea |
|---|---|
| 1-2 | Setup Godot: GridMap, cámara isométrica, prueba Sprite3D |
| 2-3 | Movimiento táctico: selección de celda, pathfinding, ocupación |
| 3-4 | Combate por turno: ataque, daño, fin de combate |
| 4-5 | IA de enemigos básica |
| 5-6 | Integración con Dev 1 (structs de piloto/mecha en combate) |
| 6-7 | UI de combate: HP, panel de acciones, feedback |
| 7-8 | UI de gestión: hangar, selección de contrato, balance sheet |

### Artista — Assets en orden de urgencia
| Semanas | Asset | Necesario para |
|---|---|---|
| 1-2 | Tileset base GridMap (4 tipos de tile) | Dev 2 semana 2 |
| 2-3 | Sprite mecha jugador (idle + damage state) | Dev 2 semana 3 |
| 3-4 | Sprite mecha enemigo (idle) | Dev 2 semana 4 |
| 4-5 | VFX de ataque básico (disparo + impacto) | Dev 2 semana 6 |
| 5-6 | Retratos de piloto x3 (placeholder ok) | Dev 2 semana 7 |
| 6-7 | UI chrome: marcos, iconos de stats y recursos | Dev 2 semana 7-8 |
| 7-8 | Polish y correcciones post-playtest | — |

### Game Designer — Entregas desbloqueadoras
| Entrega | Deadline | Qué desbloquea |
|---|---|---|
| Contrato técnico de datos (structs) | Fin semana 1 | Dev 1 puede arrancar implementación |
| Reglas de combate core | Inicio semana 2 | Dev 2 puede implementar el sistema de turno |
| Fórmulas de economía | Inicio semana 3 | Dev 1 puede implementar el balance |
| Definición del ciclo mensual | Inicio semana 4 | Dev 1 puede implementar el calendario |
| Primer contrato de prueba completo | Inicio semana 5 | Caso de prueba para el loop completo |
| Criterios de balance para testing | Inicio semana 7 | Dev 1 puede calibrar los números |

---

## Camino crítico

**GD + Dev 1 acuerdan structs (semana 1) → Structs estables (semana 3) → Integración combat-gestión (semana 5-6) → Loop completo jugable (semana 6-7) → Balance calibrado (semana 8)**

**Tarea más crítica:** Contrato técnico de datos — semana 1. Si se atrasa, Dev 1 implementa con supuestos y hay refactor en semana 3-4 en el momento de mayor carga.

**Señal de alerta temprana:** Si al final de semana 2 no existe un documento de structs firmado Y un sprite de mecha navegando por el grid, el proyecto está en riesgo.

---

## Riesgos residuales

| Riesgo | Prob. | Impacto | Mitigación |
|---|---|---|---|
| Structs no acordados en semana 1 | Media | Muy alto | Kickoff obligatorio GD + Dev 1 el día 1 |
| Artista retrasado en tileset/sprites semanas 1-3 | Media | Alto | Dev 2 usa primitivas de color como placeholder |
| Integración combat-gestión más compleja de lo esperado | Alta | Alto | Acordar interfaz de integración en semana 1 junto con structs |
| Fórmulas económicas no balancean en primer intento | Alta | Medio | GD entrega rangos target antes de implementar |
| Scope creep narrativo (agregar VN "porque es fácil") | Media | Medio | Bloquear cualquier tarea fuera del MVP antes de semana 6 |
