# ADR 001 — Visión inicial de mECHAS

## Fecha
2026-04-23

## Estado
Aceptado

## Contexto
mECHAS arrancaba como una idea amplia de "juego de mechas" sin dirección creativa consolidada. Durante la sesión de brainstorm inicial se exploraron tres direcciones tonales/mecánicas (Rust & Requiem, Iron Arrears, Bleed Ledger) para identificar qué combinación de fantasía de jugador y ejes mecánicos diferenciaría al proyecto frente a los referentes del género (Battletech, Front Mission, Armored Core).

Al final del brainstorm se confirmaron dos puntos de ancla:

1. El drama humano de los pilotos (estado emocional, salud, reputación, percepción externa) no es decorativo: debe traducirse en modificadores mecánicos concretos — stats de combate, acceso a contratos, respuesta bajo presión.
2. La métrica de éxito del jugador es el **margen de beneficio**, no el conteo de bajas ni las misiones completadas. Ganar a pérdida no es ganar.

Con esos dos puntos fijos, la visión necesitaba cerrarse en un set de pilares específicos y verificables antes de pasar a diseño de sistemas.

## Decisión
Se adopta una visión híbrida centrada en la fantasía del **operador lúcido de una compañía de mechas**, donde la gestión económica, el desgaste humano de los pilotos y la preservación del capital son los ejes rectores del juego. El combate es consecuencia táctica de decisiones previas, no un test de reflejos.

Se aprueban los siguientes **seis pilares** como criterios de verificación para cualquier decisión futura de diseño:

1. Pilotar es caro y cada salida deja una factura.
2. Los pilotos son personas antes que stats, y sus heridas no desaparecen al volver al hangar.
3. El mecha es una inversión con historial, no un inventario reemplazable.
4. El combate se resuelve con decisiones tácticas antes del disparo, no con reflejos.
5. El drama humano es peso mecánico: el estado emocional, la salud y la reputación de cada piloto modifican sus stats disponibles, los contratos a los que puede acceder, y cómo responde bajo presión.
6. La habilidad del jugador se mide en margen de beneficio, no en kill count ni en misiones completadas.

La mecánica diferenciadora es un **sistema de balance cerrado por contrato** donde todas las variables (económicas, humanas, reputacionales) entran en la misma hoja de cálculo visible al jugador.

## Consecuencias

**Positivas**
- Los pilares son accionables: cualquier propuesta mecánica puede validarse preguntando "¿refuerza al menos un pilar sin contradecir otro?".
- El drama humano queda integrado al sistema económico, no como capa narrativa aparte — esto evita el problema común de "lore decorativo" en juegos de mechas.
- El pilar 6 (margen como métrica) da un criterio claro para diseño de misiones, economía y feedback al jugador.
- La fantasía del operador lúcido diferencia al juego de los power fantasies tradicionales del género (ser el as, ser el elegido).

**Negativas / riesgos**
- El pilar 5 (drama humano como stat) exige un sistema de pilotos con profundidad suficiente para que las variaciones sean legibles y justas — subsistema no trivial de diseñar ni balancear.
- El pilar 4 (decisiones antes del disparo) cierra la puerta a un combate action tipo Armored Core; si más adelante el prototipo demuestra que el combate abstracto/táctico no es satisfactorio, habrá que renegociar el pilar en un ADR posterior, no silenciosamente.
- El pilar 6 requiere una UI económica clara desde temprano — no es algo que se pueda "dejar para polish".
- El scope implicado es alto (gestión + combate táctico + narrativa de pilotos + economía). El producer deberá validar viabilidad en `/scope-check` antes de avanzar a sistemas.

**Compromisos asumidos**
- Todo nuevo sistema pasará por `/design-review` contra estos seis pilares.
- Las preguntas abiertas registradas en `design/concept/vision.md` se resolverán en ADRs sucesivos antes de entrar a `/design-system`.

## Alternativas descartadas

- **Rust & Requiem** — tono elegíaco/post-guerra, foco en la decadencia estética y el luto de los pilotos veteranos. Descartada como dirección principal porque priorizaba atmósfera sobre mecánica y dejaba el pilar económico (margen de beneficio) como subsistema secundario en vez de central.

- **Iron Arrears** — foco puro en deuda y economía brutal, campaña definida por la supervivencia financiera de la compañía. Descartada como dirección principal porque reducía a los pilotos a variables de coste sin el peso humano que el usuario confirmó como esencial; el pilar 5 no habría existido.

- **Bleed Ledger** — horror corporal y trauma de los pilotos como eje central, combate como exposición visceral al daño humano. Descartada como dirección principal porque el registro tonal era demasiado oscuro/específico y sacrificaba la legibilidad del sistema económico (pilar 6), además de estrechar la audiencia potencial.

La visión final toma elementos de las tres (peso emocional de Rust & Requiem, rigor económico de Iron Arrears, persistencia del daño humano de Bleed Ledger) pero los integra bajo la fantasía unificadora del operador lúcido.
