# Instalación
Extrae este ZIP en la raíz del repositorio Wildbound (donde está .git). Si ya existen AGENTS.md o CLAUDE.md, conserva su contenido y fusiona manualmente las reglas de este paquete. No sobrescribas configuraciones existentes sin revisarlas.

Los siete roles se definen en .codex/agents (TOML) y .claude/agents (Markdown). Abre una sesión nueva de Codex o Claude Code en la raíz del proyecto. Pide explícitamente usar `game-director` o `qa-tester` para comprobar la delegación. Estos archivos no instalan MCP ni cambian permisos de ejecución; los agentes usan el entorno y permisos disponibles.

Fuentes: https://developers.openai.com/codex/subagents y https://code.claude.com/docs/en/sub-agents
