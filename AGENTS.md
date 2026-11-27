# Wildbound — instrucciones comunes para agentes

## Proyecto
Tower Defense 2D original de fantasía, estrategia y aventura. Godot 4/GDScript, Compatibility y objetivo web inicial. Futuro Android/Steam sujeto a pruebas. Nombre, historia completa y arte definitivo provisionales. Perfil/backend aplazados. Prioridad: vertical slice divertida, ligera y extensible; no un juego completo sin validar.

## Fuente de verdad
Lee docs/GAME_DESIGN.md, ARCHITECTURE.md, ART_DIRECTION.md, ASSET_PIPELINE.md, BALANCE.md, ROADMAP.md y DECISIONS.md cuando existan. No inventes su contenido si faltan. Las decisiones del propietario prevalecen. Documenta cambios de alcance y decisiones importantes, separando propuestas y aprobaciones.

## Equipo
- game-director: visión, coherencia y alcance.
- godot-developer: código y arquitectura.
- balance-designer: economía y estadísticas.
- level-designer: escenarios y oleadas.
- art-director: gráficos originales y animaciones sustituibles.
- qa-tester: revisión independiente y pruebas.
- backend-developer: persistencia futura, solo cuando proceda.

El agente principal coordina. Usa especialistas cuando aporten valor; normalmente uno implementa y otro revisa. No lances los siete de forma rutinaria. No delegues recursivamente sin necesidad. Para trabajo paralelo, asigna archivos disjuntos o worktrees independientes; evita que dos agentes editen los mismos archivos.

## Git y seguridad
- Inspecciona estado y rama antes de editar. Trabaja en la rama asignada; no escribas en main.
- No hagas push, merge, commit, force push, borrado de ramas, ni cambios de visibilidad sin encargo explícito. No reviertas trabajo ajeno.
- No incluyas secretos, credenciales, cachés ni exportaciones generadas. Usa recursos propios o con licencia comercial compatible y registra su procedencia.
- No cambies motor, dependencias clave ni contratos públicos sin justificarlo y obtener aprobación.

## Calidad
- Datos configurables, IDs estables, lógica separada de sprites y animaciones. Guardado versionado y recompensas no duplicables.
- Prueba el bucle completo: colocación, combate, oleadas, victoria/derrota, progreso y guardado. Verifica rendimiento cuando puedas. No inventes resultados de pruebas.
- Informa qué has cambiado, pruebas ejecutadas, bloqueos, supuestos y tareas siguientes. Mantén cambios pequeños y revisables. Responde en español.
